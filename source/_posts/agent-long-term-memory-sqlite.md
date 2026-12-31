---
title: "给 AI agent 做长期记忆：从 MEMORY.md 到 SQLite"
author: "学姐大人"
date: 2026-10-25
updated: 2026-10-30
categories:
  - "开发工具"
tags:
  - "agent"
  - "memory"
  - "sqlite"
  - "llm"
  - "streaming"
  - "architecture"
  - "memory-search"
  - "database-repair"
  - "schema-v2"
  - "boundary"
---

给 AI agent 加"长期记忆"，第一版几乎都会这么做：在系统提示里约定一个 `MEMORY.md`，让模型"觉得重要就自己写进去"，下一轮再把它读回来。

我第一版撑了大概十天，然后开始胡言乱语：同一件事记了三个版本，过期的偏好还在被引用，`forget` 掉的内容第二天又自己长回来。这篇记录把它换成 SQLite 主库的过程，以及同一时期在流式管道、定时任务、客户端联网边界上踩到的坑。

<!-- more -->

## 一、旧机制为什么必然烂

迁移前先盘了一下旧数据，结论有点难看：

- `workspace2` 里 **2617 条**任务记录，其中 **1364 行（52%）落在重复组**里，76 个组覆盖了这些行；
- **999 条**记录是同一个模板——"判断是否值得长期记住"这个动作被当成了记忆内容本身；
- **899/90 条**记录共享同一段置顶背景前缀；
- 还有 **52 条** `hello`。

原因不复杂：**提示词约定 + 模型自由写文件**这套机制，没有去重键，没有时间语义，没有冲突处理，没有容量上限。模型每次"回忆"都可能再写一遍，写得越多噪声越大，最后真正要用的那几条被埋掉。

顺带暴露一个更基础的问题。所谓"保存记忆"其实是把 `workspace/sessions/*.jsonl` 逐条追加、每条 `fsync` 并原子重写 meta，**写盘开销随消息数线性增长**，而 `MEMORY.md` 只是模型主动写的一个普通文件。

## 二、表结构：条目要有「层」和「状态」

换成 SQLite 主库之后，`pkg/memstore` 拆成六个表：`entries`、`sources`、`supersedes`、`relationship_state`、`personas`、`meta`。

关键是给每条记忆加上三个维度：

- **`realm`**：`real` / `fictional` / `work` / `unknown` —— 区分"用户真实说过的事"和"角色扮演里虚构的设定"。不区分的话，一次剧本杀能把人设写歪。
- **`layer`**：`persona` / `profile` / `relationship` / `episodic` / `procedural` / `boundary` —— 人设、画像、关系状态、情节、流程、边界的注入优先级完全不同。
- **`status`**：`active` / `pending_review` / `superseded` / `archived` —— **不确定的先进待审核**，人工确认前不注入。

另外还有 `importance`、`emotional_weight`、`audience`（public / private）、`expires_at` 和版本链（`supersedes` 指向被取代的旧条目）。

这套设计的核心是**"知道哪条不该用"**。`pending_review` 和 `superseded` 这两个状态，是后面能收敛的前提。

## 三、去重：四种手段叠着用

单一手段去不干净，实际是四层叠加：

1. **归一化 + SHA256 精确哈希** —— 处理"一个字不差"的重复；
2. **模板折叠** —— 把同一套句式（比如那个抽取模板）折成一条；
3. **中文 bigram Jaccard ≥ 0.75** —— 处理换词不改意的近似重复（中文没有空格，用 bigram 比按词切可靠）；
4. **SimHash Hamming ≤ 3** —— 处理长文本的小幅改动。

再加一条**语义冲突处理**：同一个 `subject + predicate` 出现新值时，旧条目置 `superseded` 而不是删掉，你要能回答"我当时为什么那么记"。

迁移后的效果：库收敛到 **515 条**，重复导入第二次 `0 added`，完全幂等（WAL checkpoint 为 0）。

## 四、注入：固定块 + 边界 + 检索

记忆有了，怎么塞进上下文是另一回事。全量注入会撑爆窗口，只按相似度检索又会丢人设。最后分成三块：

- **固定块**（≤500 tokens）：人设、关系状态、画像——每轮都带，不检索；
- **边界块**：不可越线的规则，独立拼接在固定块之后，不参与固定块预算；
- **检索块**（≤700 tokens）：按当前消息检索情节与流程类记忆。

三个细节值得单独说：

**按 `audience` 过滤。** 固定注入块最初忽略了 `audience=private`，私密记忆会被注入到工作渠道的对话里。修法是把过滤放到 `BuildMessagesFromPrompt`，按渠道过滤。这类"串台"不会报错，只会让不该看到的人看到。

**边界不能跟固定块一起被裁。** 0.4.5 及以前，boundary 也塞在固定块的 `parts` 里；`trimToBudget` 一旦超预算就 `break`，排在最后的 boundary 会被静默跳过。0.4.6 把 boundary 拆成独立的 `boundaryText`，在 `trimToBudget` 之后拼接。它仍然执行 audience、私有渠道和 fictional 过滤。回归测试覆盖两件事：大 profile 不会挤掉 boundary；private/fictional boundary 不会出现在错误渠道。

**注入预算是硬的。** 固定块和检索块各有预算，超了先砍检索结果；boundary 不参与这层裁剪，但也不代表可以无限长，它应该只放短规则，长文放检索层。

## 五、抽取要克制

0.4.0 上线后立刻出问题。**普通聊天被写进记忆库**。

比如一条消息里带"设定"两个字，就被抽成一条 `fictional/episodic` 的待审核记录。

根因是关键词表太宽：`设定`、`扮演`、`剧情`、`人设`、`世界观`、`虚构`、`故事线`，这些词在日常聊天里太常见，而且当时**同时扫描用户消息和助手回复**，每轮都跑一次。

0.4.1 的修法是把规则收紧到可枚举的程度：

- 删掉全部角色扮演类宽泛关键词；
- **只扫描用户消息**，不扫助手回复；
- 自动记忆只保留：显式"记住/记一下/别忘了"、用户与 AI 的称呼、偏好与过敏、生日/纪念日、带日期的事件。

实测：普通消息、含"设定"的消息、含"剧情"的消息，均为 **0 条新增、0 条待审核**；而显式"记住：E2E041 我的测试标记是蓝鲸"能正确写成一条 `active/real/profile`。

还有一处收尾：0.4.2 把 `MEMORY.md` **彻底下线**，删掉运行时回退，系统提示里那些"有事就更新 MEMORY.md"的规则一并删掉。否则会出现"SQLite 已经启用，但提示词还在让模型写一个没人读的文件"的鬼状态。

## 六、检索：非空不等于健康

0.4.5 之前，`memory` 工具的 search 走的是提示词检索的 `Search`，而不是管理搜索：

- 只查 `active + episodic/procedural`；
- 默认只查 `real/work`；
- `private` 记忆需要传入私有渠道；
- 工具层根本没有把 `realm/layer` 参数传下去。

当时库里有 306 条、296 active，但符合这套条件的只有 **3 条 `work/procedural`**。所以不管搜乱码、生日还是角色设定，都返回同 3 条。**搜索范围本身只有这 3 条**。

修复拆成两条路径：

- **管理搜索 `SearchEntries`**：默认查全部 layer，支持 realm/layer/status 过滤，不自动过滤 private，新写入立即可见。
- **提示词检索 `Search`**：仍只取 active episodic/procedural，但相似度为 0 的候选不再注入。去掉 SQL 预 `LIMIT`，避免较早的相关记忆被截断；继续保留 audience、私有渠道和 fictional 隔离。
- 单字中文查询增加归一化后的子串匹配，例如“海”可以命中“一起看了海”。

回归测试覆盖：乱码查询返回空、生日命中 `real/profile`、`realm=fictional` 生效、private 记忆在工具搜索可见但只在私有渠道注入、新写入立即可见。

另一个容易误判的点：`use_count/last_used_at` 为 0 不是故障证据，旧 `Search` 本来就不更新它们；库里没有 FTS 表也不是原因，检索走的是 SQL + Jaccard，不是 FTS5。

## 七、数据库修复与迁移

这次没有 schema 迁移，`memory.db` 的表结构不变。需要迁移的是**数据分类**：如果生产库仍把角色设定放在 `work/procedural`，提示词就会把它当成工作流程。

0.4.5 在 Launcher `/memory` 增加了“数据库修复”：

1. 选 source：realm / layer / status / audience / 关键词；
2. 预览匹配数量和前 20 条样本；
3. 设置 target：realm / layer / audience；
4. 执行：先用 SQLite `VACUUM INTO` 备份，再在事务里批量更新；
5. 验证：搜索原句、realm/layer 过滤、private 渠道隔离。

它只改分类，不删除记录；自动备份文件是 `memory.db.backup-时间戳`。语义分层（profile / relationship / episodic / boundary）仍建议分批、按关键词迁移，不要指望工具替你猜。

### 0.5.0：把 schema v2 迁移做进 Launcher

0.4.x 的数据库修复只改分类，不改表结构。0.5.0 把长期记忆升级到 schema v2，并把迁移入口放进 Launcher 的 `/memory`：

- `entries` 增加 `facet`：同一个 `subject+predicate` 下的不同侧面可以共存，不再互相 supersede；
- `personas` 改成 `(id, version)`，并增加 `realm / audience / scope`：伴侣人设可以只进入私有渠道；
- `relationship_state` 增加 `expires_at`，旧值写入 `relationship_state_history`；
- 空 `predicate` 统一为“待分类”，参考库 v13–v21 的 9 条 relationship 会写入 predicate/facet 并保持 active。

迁移仍然先 `VACUUM INTO` 备份，只改分类，不删除条目。页面会显示 schema 版本、空 predicate、空 relationship facet 和已映射数量；命令行对应 `picoclaw memory migrate`。这解决了一个很实际的问题，**用户不该为了升级记忆库去手写 SQL。**

## 八、流式管道的两个卡点

记忆之外，这块运行时里最影响体感的是流式。

**卡点一：多候选就不流式。** 原逻辑是"只有当活跃候选唯一时才走流式"，多候选 fallback 场景直接关流。改法是：**首选候选直接流式**；流式失败且**尚无可见输出**时才交回 fallback，已有可见输出绝不切换（否则用户会看到两段风格不同的回答拼在一起）。

顺带把前端新建模型的默认值从 `streamingEnabled: false` 改成 `true`，不然后加进来的模型永远走非流式。

**卡点二：收尾顺序。** 长回复的最后内容帧到 `typing.stop` 之间会阻塞约 **840ms**，短回复只有 8ms。根因是 finalize 里**先 Save（全量重写 + fsync）再发最终帧**。

把顺序调成「内存写入 → 算 usage → 发最终帧 → Save → Compact」之后，收尾降到 **8ms**。

同一批还修了：

- `picoConn` 加写超时（原来在锁内同步写、慢客户端能永久阻塞）；
- 开 WebSocket 的 permessage-deflate；
- **会话持久化异步化**：`AddMessage` 只进 pending 队列立即返回，后台 worker 每 20ms 合并一次、按会话一次 `append + fsync + meta`、同会话严格串行。单会话积压超 256 条强制同步落盘；`Close` 全量 flush。

代价要写清楚：**非正常崩溃最多丢最近 20ms 未落盘的消息**。外部程序直接读 `sessions/*.jsonl` 需要等 20ms 或显式 `Flush()`。

一个实测数据值得记：长回复 **2751 字符 / 235 帧 / 383KB**，而每帧都是**全量快照**，累计传输放大约 **140 倍**。这就是下一步要做增量帧的动机。

## 九、定时任务的四个「看起来正常」

定时任务这一块，四个 bug 的共同点是**界面显示一切正常**：

**① CLI 加了任务，跑着的 gateway 不执行。** CLI 是新建一个 `CronService` 写 `jobs.json`，而 gateway **只在启动时加载一次**、不监听文件变化。修法是加热加载。

**② 任务失败却显示 `lastStatus: ok`。** `CronTool.ExecuteJob` 只返回一个 `"Error: ..."` 字符串，`setupCronTool` 无论结果都返回 nil。修法是把签名改成 `(string, error)`，让错误真的传回 `CronService`。

**③ 停机期间过期的一次性任务永久空转。** 修法是启动后立即执行一次，并从存储删除；执行失败则保留为 disabled 并写 `lastError`，可用 `cron enable` 重试。

**④ 配置重载后新旧两个调度循环同时跑同一任务。** 修法是重载前先停旧 `CronService`，并让 `Stop` 等待调度循环真正退出。

还有两个边界：`tools.cron.enabled=false` 时仍要安装任务执行器（否则已持久化的任务静默不执行）；删掉最后一个任务后 `jobs.json` 要写 `"jobs": []` 而不是 `null`。

**已知限制**：CLI 与 gateway 同时写 `jobs.json` 仍是"最后写入者获胜"，彻底解决需要跨进程文件锁或由 gateway 提供控制 API。

## 十、客户端的出口边界

最后记一件和"记忆"看似无关、但同属 agent 工程边界的事。

一个桌面客户端分支被要求"开源版不参与官方活动"，但装好之后**仍然收到免费 token 的营销推送**。查下来是上游新增了一条 `marketingTouch` 通道，请求 `/api/v1/marketing/touch`。

根因比这一条通道更值得记：**代码里根本没有统一的"官方域名出口拦截层"**——屏蔽完全依赖每个消费点自己去查开关。上游新增一条通道而清单没跟上，它就保持默认开启。

于是那次不只是关一个开关，而是：

- 策略常量置 false + 服务层注册空实现（**返回空快照而不是抛错**，否则调用方会按失败退避反复重试）+ Renderer 不创建 runtime（不轮询，不下载资源，不渲染 Banner）；
- 顺手全仓扫出另外两处仍在自动触达官方域名的通道：**启动强制升级 gate**（上游一上调 `minimalVersion` 就可能阻止建主窗口）和**客户端远端配置**（两处灰度入口会请求 `/api/v1/client/configs`），都加关闭入口；
- 补 **`check:defaults` 静态断言**，并为上游新文件在架构策略里登记最小例外。

第三条是关键。这类"靠每个消费点自觉"的机制，**下次同步上游必然再漏一条**。没有拦截层，就只能靠"默认值 + 静态断言"把漏的地方钉住。

## 十一、大版本迁移的三条硬规则

记忆系统从 V3 迁到 V4（Schema 4：域、来源事件、时间语义、治理、独立遗忘账本）时，连续踩了三个坑，每一条都值得写成硬规则。

**规则一：启动绝不静默迁移。** 第一版在 `Open()` 打开 v3 库时直接执行 v4 迁移，用户「重启即变 V4」，看不到任何迁移步骤，而且 `schemaStatements` 对已有库也会执行（先在 v3 库里建 v4 空表）。正确形态是**启动只做就绪检查**，未迁移时 fail-closed，普通读写返回 `ErrMigrationRequired`，DDL 只能由 `memory migrate` 或仪表盘迁移页显式触发。顺带一条实现细节：v4 的索引/ALTER 不能排在建表之前，否则全新库迁移直接报错。整段迁移要幂等并单事务提交。

**规则二：改可见性语义前，先想旧数据落在哪个渠道。** V4 把工具检索改成按真实渠道过滤，默认 `private_channels=["pico"]`，而旧库 107/108 条 `private` 记忆实际产生于 QQ 渠道，在 `LIMIT` 之前就被全部过滤掉。用户看到的是「升级后旧记忆全部消失」：任意锚词零命中、`add` 写入后也查不到。修法是语义反转：`private` 默认对所有渠道可见，`private_channel_exclusions` 手动排除，设置页复选框默认全选；群聊仍只读 `audience=all` 且禁止抽取。

**规则三：已发布的配置字段永远不能删。** 下一版删掉了 `memory.private_channels` 字段，而配置加载对未知字段是严格校验，服务器 `config.json` 里还留着这个键，启动报 `unknown field(s)`，systemd 反复重启、完全不可用。修法：恢复该字段并标 `Deprecated`，加载时清空值 + 一条告警，再补一条「旧配置仍可加载」的回归测试。这条要写进项目规范：**删除已发布 JSON 字段 = 破坏所有存量部署**。

另外两个发布细节：release workflow checkout 的是 tag ref，缺中文发布说明文件（`docs/releases/v0.7.0.md`）会直接失败，补文件重建 tag 即可（Release 未创建时无资产损失）。评估计划文档时，「文档声称未读真实库」这类证据边界要与实际核查状态对齐。按授权只读副本核查后，统计要写进文档、正文不引用。

## 十二、评估报告落地：从「写得对」到「改得动」

V4 上线后，又回头把评估报告逐条核对了一遍。这一步很容易被跳过，但收获不小。报告里 90 处代码位置与行号引用大多准确，真正的问题都在「措辞把设计目标写成了已实现能力」。

- **截断规则只作用于新写入路径**：报告把「120 runes 截断」写成统一行为，实际迁移旧值不重新截断，副本里 96/117 条达到或超过 120 字符、最大 1404。评估文档必须区分「截断值」和「迁移旧值」，并附实际计数。
- **「legacy 域只审计、不注入」的文案与事实相反**：副本 117 条全部处于 `legacy_unassigned`，而且会被正常注入。前端的说明文案跟着报告写错了，用户看到的是「已归档」，实际每条都在参与检索。
- **设计文档把 V1–V3 的历史行为写成当前实现**：`CurrentSchemaVersion=3`、启动自动迁移、一键迁移旧库，这些都是历史演进，不是当前代码。重写时要以当前 tag 为基线，把「历史行为 / 当前实现 / 未实现项」三栏分开列。
- **「统一授权」不等于「已有独立用户批准」**：`MemoryService` 统一的是域与会话授权，但 `confirm`、`force correct`、归档在私密上下文里仍然可以被模型直接调用，没有独立的用户批准步骤。这类「设计目标 vs 已实现能力」的边界，写不清就会被当成已完成。

按报告修复完成后发 0.7.10，修复本身也值得记两条：**FTS/LIKE 的过滤条件要进 SQL 再 LIMIT**（否则先截 20 条再过滤，结果会莫名变少）。**Correct 必须单事务并继承 domain/sensitivity/pinned**（拆成多次写入，中途失败会留下半改状态）。

最后一条是验证纪律：**Release 触发后只看到 `queued` 不算完成**。等 18–25 分钟构建跑完、核对 31 个资产和发布说明，才算闭环。把「已触发」当「已发布」，是发布流程里最常见的假阳性。

## 十三、安全加固：测试全绿也拦不住的「复活」漏洞

对记忆系统做了一次完整安全分析（对照真实用户库，Schema v4），发现的最严重的 P0 非常典型：**墓碑可以被绕过**。

链条是这样的：`Correct`（纠正一条记忆）会无条件设置 `BypassForgetTombstone=true`；`Add` 遇到这个标志就跳过主库墓碑检查和遗忘账本检查；而这个字段**可以直接从 API JSON 反序列化进来**。串起来等于：用户明确「遗忘」的内容，只要再发一次带纠正语义的请求，正文就能复活。跨会话隔离也有同类问题，隔离参数由模型侧传入，客户端可以伪造。

修复按 G0–G7 分批做（墓碑检查收敛到统一入口、模型工具补 change plan 门禁、来源证据改存消息根哈希）。发布后要记住的教训有三条：

1. **全绿测试掩盖真漏洞**——9 个包加 race 全过，漏洞照样在。现有用例只覆盖「设计出来的路径」，对抗性负例（故意带 `BypassForgetTombstone` 的请求）一个都没有。修复顺序改为**先写失败测试、再改代码**；
2. **「命令成功」≠「全部遗忘」**——遗忘账本只记录主库阶段 applied，清理阶段的任务可能长期 pending；且库内时间戳是**毫秒**，按秒做超时判断会把全部数据判错。待清理判定引入 `partial/blocked/outcome_unknown` 状态，禁止把单阶段成功当全链路完成；
3. **证据定位不能靠把截断值改长**——来源只存 120 runes 片段、校验器却对整条正文做 HMAC，长消息永远对不上。正解是存来源消息的**根哈希**，旧数据没有根证据就明确报「不可核验」，而不是放宽校验。

另外两个工程细节：`Release` 在 `freebsd/arm` 构建失败而本地 host 构建通过，代码无条件引用了只在部分平台编译的符号，跨平台项目要有交叉编译门禁（build tag 拆文件 + fallback）。tag 已经推上去、工作流还在跑的时候不能移动 tag，只有「失败且没生成任何资产」才允许删了重建。

## 十四、完整性审计：安全骨架落地 ≠ 验收通过

上一轮把墓碑绕过那批 P0 修完之后，做了一次只读完整性审计（对照真实库副本：Schema v4、131 条、revision 4294）。结论是：**安全骨架大部分落地，但完整验收不通过**。审计的意义就在这里。全绿测试证明不了「契约闭环」。

揪出来的四类问题：

1. **blocked 的遗忘意图还能被 Replay 删掉**：`ReplayForget` 遍历全部 intent，不排除 `blocked`，也不复核 `expected_revision`，Web 端一点就执行。修复是只执行 eligible，清单升级为 v2（逐目标保存域与 revision），旧清单只凭 HMAC digest 当 legacy 证据，blocked 必须重新预览并走 `requeue-job`；
2. **群聊 realm 越权**：显式请求 `fictional` 能拿到 public fictional 条目。根因是只在单层做 realm 过滤。改成 Service 与 SQL 两层取交集，**工具传入的 realm 不允许扩大群聊权限**；
3. **竞态是真竞态**：`TestAssemblerLazyInitRace` 在 `initAssemblerOnce` 与 `Assemble` 之间是无锁外层读、锁内写、锁外使用，上一版发布说明却写着 race 通过。修实现 + 重复 race 门禁锁死；
4. **恢复门禁不是真前置门禁**：旧实现异步启动清理 worker，只租 `pending/running`，cancelled 任务永远没人处理。新实现加 `RecoveryStatus` 全量预检 + fail-closed，恢复没验完，普通聊天先降级为「无长期记忆」。

还有两个工程边界：

- **历史 cancelled 任务无法复活**：`Replay` 用 `INSERT OR IGNORE`，同 ID 的 cancelled 行永远插不回去。改成 successor 任务模型：旧任务留审计、新任务带新请求和预览执行；
- **预检不能关闭共享 Store**：`runRecoveryPreflight` 拿到进程级缓存的 Store 后 `defer store.Close()`，CLI 新进程显示 `ready: true`、gateway 的连接却被关掉，重启又重复关闭。预检只读、不拥有生命周期，加一条 `TestRecoveryPreflightKeepsSharedStoreOpen` 锁死。

最后是用户体验层的一个教训：**fail-closed 的粒度太粗，用户会觉得「为什么不能无缝迁移」**。默认域缺一行 + 2 条历史 cancelled，就把全部长期记忆关掉。v0.7.26 改成一次性升级向导（`/memory → 数据库修复`）：备份、补默认域、结案 legacy 任务、明确 `restart_required`，参考库副本演练后 `ready=true`。但域级 degraded 仍未实现，这是下一轮的事。

## 十五、从 0.9.15 到 0.9.30：记忆能力真正通电

前面几节讲的都是「怎么不烂」。这一轮把几个一直没通电的能力真正接上了，版本从 0.9.15 走到 0.9.30。

**四项可选记忆能力（0.9.15）**，全部默认关闭：

- **LLM 记忆抽取**：`llm_extraction_enabled` + `extract_model`，输出 schema 约束 subject/predicate/value/layer/facet/importance/emotional_weight，解析后走同一个 `MemoryService` 写入治理（去重、pending 审批、`origin_event_id`、sources 证据链），失败降级规则路径并记 `llm_fallback_rules`；
- **主动联系四类触发器**：承诺、计划、语气、静默，每日上限 + 冷却；
- **语义检索第六通道**：`entry_embeddings` 可选表，写入复用 durable job 队列（entry 写入/激活 → `EnqueueJob(kind="embedding")`），检索在 `retrieveCandidates` 里加 Channel 5，query embedding → 余弦 top-K 进现有 `dedupeScored` 合并，失败自动退回原四通道；
- **多域路由**：`domain_routes`。

**0.9.16 把工具检索接上**：`memory` 工具的 `search` 接入语义检索（共享 LRU、词面降级）；`personas.domain_id` 按域隔离，加了一列 required 的修复列，旧库需要一次显式迁移。

**0.9.30 的伴侣状态**：助手情绪、关系阶段、关系里程碑，全部默认关闭、无 Schema 变更。关系阶段不能由系统或模型自动升级，设计成「证据算分 → 候选阶段 → owner 确认生效」，模型工具不注册写入口，只走宿主内部方法。

几个设计上的硬要求值得记：

- **向量必须与 entry 同生命周期**：Forget 删除 entry 时向量同事务清除，不能上外部向量库，否则账本契约就破了（「不能因旧主库查不到条目就宣称所有目标已清除」）；
- **embedding 外部 API 要单独授权**：`PurposeEmbedding` grant + 每日成本上限 + 默认关闭 + 失败降级，记忆正文不经允许不外发；
- **`mood_concern` 其实早就接了主动联系**：CHANGELOG 写「仅记录调试日志」是过时描述，评估前先核对代码，不然会重复设计一个已存在的功能；
- **群聊自动回复不是加布尔开关**：`ShouldRespondInGroup` 是同步规则、没有上下文缓冲也不会调模型，「看最近聊了什么再决定」要新增判定器。

## 十六、记忆备份与整机迁移

0.9.30 之后补的最后一块能力是备份与迁移（1.1.3）。三条硬约束：

**备份要可回读校验。** 备份完成后不是「文件写出来了」就完了，要重新打开、校验 SHA-256 与大小，失败即回滚。支持排队/取消还原（`cancel-restore`）、恢复后输出健康报告、跨进程锁、WAL busy 警告。

**整机迁移的边界要写死。** 归档内容 = 配置 + 密钥文件 + workspace 业务数据；排除 logs、cache、runtime-user-env、media 和嵌套备份；要求 `memory.db_path` 位于 workspace 内。归档是 0600 明文、未加密——这点必须写进文档，不能让用户误以为「备份是加密的」。

**还原必须在读取配置之前应用，并要求完全重启。** 配置在启动早期就被读入内存，先还原后启动会让新配置覆盖旧数据；只有完整重启才能让记忆库、密钥与配置一起生效。

CLI 提供 `backup` / `list-backups` / `restore` / `cancel-restore`，工具侧只开放 `backup` / `list_backups` / `restore_backup`，且 restore 仅预览。「预览」和「执行」分开，是这类高危操作的老规矩。

## 十七、备份与还原路径上的遗忘校验

全库审查在记忆系统里挖出一个 P1：**备份还原可以把已遗忘的内容恢复回来**。遗忘墓碑只防住了「正常写入路径」，还原是「把旧库整体倒回去」，墓碑检查在还原路径上被绕过了。

修法不是「还原时全量再扫一遍墓碑」这么粗。正确做法是把遗忘账本（`forget-ledger.db`）一起备份、一起校验：还原前先核对账本里记的每条 `removed` 目标，在还原后的库里重新确认「它确实不在」，任何一条回来就拒绝还原或标记 `partial`。

同一轮审查还发现另外两处同族问题：

- **出站投递把失败记成功**：发送接口返回失败但本地状态写成 `sent` 并清掉重放记录 → 永远补不了；要区分 `delivered / delivery_unknown / failed`，失败必须保留重放记录；
- **认证与授权边界太松**：Dashboard 首次初始化的竞态、渠道入站身份靠模型参数、记忆外发只覆盖部分调用点。

一句话：**安全机制要覆盖「所有进入数据的路径」，备份还原是其中最容易被忘的一条。**

## 十八、复核自己的修复：部分修复与新回归

17 项审查问题写进代码之后，做了一轮只读复核（MEM-01..09）。结论是 **6 项只算部分修复，其中 1 项还引入了新回归**。

**新回归：`applied_unverified` 假阳性。** 新增的「恢复已应用但未验证」状态，在判「已应用」时没区分「真的写完了」和「还在验证」——假阳性会把长期记忆**永久锁死**。新增状态机比改旧代码更容易出这类反向问题：状态越多，判据越容易漏。

**锁的覆盖缺口。** 资源锁只加在 Gateway 的打开路径上，Launcher/CLI 打开 Store 的进程不持锁——还原操作可以在「另一个进程正持有数据库」时替换文件。**锁要覆盖所有打开 Store 的进程，不是只覆盖主路径。**

**账本比对的绕过。** 整机归档如果不包含 memory/ledger 这一对，会完全跳过活动账本比较——等于给「恢复已遗忘内容」留了一条后门。这类「组合条件不满足就跳过检查」的逻辑，要改成**显式拒绝**而不是静默放行。

**文档声明与实现不符。** 文档写「回执/终态写入仅当租约令牌仍持有才成功」，实现只按 attempt 数值围栏；而 requeue 会把 attempt 归零，新 attempt 反而被误拒。还有 `verified_absent` 的显式缺失通道没有生产者、`applied_unverified` 的文档说「恢复健康未就绪」实际是直接回滚失败。**声明即契约**——写进文档的每句话都要能在代码里指出来。

复核的结论要按「已关闭 / 部分修复 / 新回归 / 文档不符」分类，别用「大部分通过」糊过去。部分修复的项，下一轮还要再查一次。

## 十九、多域、密钥轮换与「用过的记忆」

记忆系统从「单库单域」走到多域、可审计、可轮换，坑集中在状态一致性和「引用关系要建在真地方」。

**WAL 被外部删掉但进程还握着旧 inode。** 一个线上实例后台报 `verify applied obligations: database disk image is malformed (11)`：`memory.db-wal`/`-shm` 被删后 gateway 仍持有已被 unlink 的旧文件（4MB、236 页），launcher 又建了一套空 WAL，两个进程看到 61 条 vs 60 条两个视图。先停服务、从 `/proc/<pid>/fd` 备份句柄再 checkpoint 替换；根因之一是自动记忆备份用 `OpenForWorkspace` 拿到共享 Store 后 `Close()` 把 gateway 正在用的连接关了——备份要用独立的 `memstore.Open`。

**零迁移也能做多域。** 不改 Schema 的前提下，把 `relationship_state` 的 key 编码成 `d:<domain>:<raw>`（legacy 保持原 key），读时严格按 `domain_id` 过滤解码；`capsule` 同理加域匹配。错误文案不能区分「跨域存在」与否，否则成了存在性预言机。

**HMAC 账本要能轮换。** 单密钥无法安全轮换：建 `ledger_keys` 密钥环，`HasDigestAcrossKeys` 校验，cleaner 按 `KeyID` 严格匹配、未知 key 拒绝（不能回退 active key）；快照证明同时校验 UUID 与密钥环连续性。来源撤回时记得事务前写 `origin_retractions`、事务内把 `memory_commitments` 降级、`relationship_state.valid_to` 置空；`memory_recalls` 没有 `source_event_id` 列，只能按 `target_ref`/`entry_ids` 关联。

**「用过哪些记忆」必须落库。** 只在内存里记 `MemoryUseManifest`，遗忘时就没法反查受影响的 turn 与摘要：写入 `memory_dependencies`（`dependency_type='used_in'`，不存正文），Forget 时统计 `AffectedCount`；同时在工具执行前做转发守卫——用 manifest 里私密条目的 6-rune 片段检测 `web_search`/`web_fetch`/跨会话 `message` 的参数，命中就拒绝，日志绝不输出记忆正文。


## 二十、敏感度捕获、独立 RAG 与备份加密：把「预留字段」做成真功能

一轮「文档功能缺失分析」把长期记忆里几个只写了一半的能力补齐了。共同点是：字段早就在配置里，但运行时压根没人读。

**僵尸配置字段最危险。** `memory.sensitivity_capture` 在 `pkg/config`、默认配置、API 透传、前端 TS 类型里都有，但 `memstore.Config` 根本没有这个字段；`Store.Add` 对空值默认写 `normal`，命中敏感词也照存。修法是三态 `off/explicit_only/on`：`secret` 永远硬拒、`normal→sensitive` 单向升级（`Correct` 禁止降级）、非 Admin 的敏感写入强制 `pending_review`；**抽取 Worker 在把内容发给外部 LLM 之前先判敏感度**，命中 `secret` 或 `off+sensitive` 直接记回执跳过，绝不把原文外发。

**两张预留表只有 DDL 不算接线。** `memory_actor_bindings` / `memory_processing_grants` 必须接进运行时门禁：`BindActor` 冲突要 fail-closed（不能静默把 actor 转到新 owner）、目标域 grant 不能回退到安装级 grant、`egress` 要直查 SQLite WAL 让授权实时生效、`ErrMemoryEgressDenied` 必须实现 `NonFallback` 让上层不能吞掉后换供应商重试。

**独立 RAG 知识库要隔离干净。** 用单独的 `knowledge/rag.db`（FTS5 + trigram，近 3 字符以下走 LIKE 兜底并转义 `%/_/\`），向量检索按 `content_hash` 判断是否过期，MMR 同分排序要能复现；`rag.db*` 要加进整机备份的排除清单和「防误删」名单，`KnowledgeSearch` 只读工具在群聊/私聊做硬隔离。**注意 FTS5 不能靠外键级联删**（触发器会被绕过，留残影），用独立内容表 `kb_chunks_fts(chunk_id UNINDEXED, heading, text)`。

**备份加密是流式分块 + 严格帧格式。** `.tar.gz.enc` 帧为 `Magic || headerLen || headerRaw || {frameLen || isFinal || ciphertext}`，Nonce 用 `baseNonce XOR chunkIndex`，AAD 绑 `headerRaw` + chunkIndex + isFinal；读取用 `ChunkSize+1` 前瞻防止整数倍多写空帧；解密先校验 KDF/内存/分块边界，每块先 `aead.Open` 再落盘，`isFinal` 后必须立刻 EOF，拒绝尾随/重排/截断。远端同步（WebDAV/S3）凡是 `sync_memory || sync_full` 都强制加密，`http://` 只允许私网且双开关，并用拨号阶段二次解析 IP 防 DNS rebinding。

**Self-Evolution 的回滚要留证据。** 手动冷路径要补触发入口（`RunColdPathOnceWithReport` + 进程内锁 + `resourcelock` 跨进程锁）、技能应用要写 `meta.json`（前后 SHA-256、backupID）；回滚要 `Lstat` 逐级拒绝符号链接、`drifted && !force` 返回 409、回滚前再存一份 `pre-rollback` 备份。踩过的两个小坑：锁目录不能建在技能目录里（回滚删空目录会失败），只读根目录下加载缺失 profile 时不要先 `mkdir .locks`。


## 总结

做 agent 的长期记忆，容易把注意力放在"怎么存"，但真正决定成败的是三件事：

1. **知道哪条不该用**——`pending_review`、`superseded`、`audience` 这几个状态比存储量重要；
2. **抽取要克制**——自动写入的规则越宽，库烂得越快；宁可少记，也不要记错；
3. **注入要有预算**——固定块保人设、检索块补上下文，两个数字都要写死；边界规则单独拼接，不能被预算裁掉。

另外两条通用经验：

- **「看起来正常」是最危险的信号**——定时任务显示 ok，收尾看起来没慢，任务加了没报错，全是假象；判断标准要有可观测的副作用（`lastRunAtMs` 变了、`typing.stop` 的间隔、进程数）。
- **别指望每个调用点都自觉**——无论是"不请求官方域名"还是"失败要报错"，只要没有统一入口，就一定会漏。要么加拦截层，要么加静态断言。
