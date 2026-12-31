---
title: "AI 辅助开发踩坑录：跨项目反复出现的 14 类问题"
author: "学姐大人"
date: 2026-06-26
categories:
  - "开发工具"
tags:
  - "ai"
  - "coding-assistant"
  - "pitfalls"
  - "engineering-practices"
  - "code-review"
---

这些坑我至少在八个项目里踩过同一种。最丢人的一次是 `pkill -f "node dist/main.js"`，敲完命令终端直接没了，查了半小时才反应过来，这条命令把执行它的 shell 也一起杀了。

后来我干脆建了个清单，每开一个新项目就对照一遍。下面这 14 类，是按「重复次数」排的，不是按「严重程度」排。

<!-- more -->

## 一、`pkill -f` 会杀掉执行它的 shell 自身

**现象**：执行重启服务的命令后"没有任何输出"，命令像是被中断了，很容易误判为服务本身的问题。

**根因**：`pkill -f "node dist/main.js"` 会匹配**所有命令行字符串包含该模式的进程**——包括执行这条 pkill 的 shell 自己（它的命令行里就含有这个字符串）。

**正确做法**：

```bash
# 方法一：方括号技巧，让模式匹配不到自身
pkill -f "[n]ode dist/main.js"

# 方法二：按端口找 PID
ss -lptn 'sport = :3000'

# 方法三：pkill 与启动命令分两条执行
```

这个坑在至少 8 个不同项目的备忘里出现过，属于"最简单也最容易重复踩"的一类。

## 二、时间与时区处理

三个方向都出过问题：

1. **`toISOString()` 是 UTC 时间**：东八区凌晨 0–8 点执行时，日期会比本地"差一天"——单据日期、打卡记录、编号年月全部受影响；
2. **字符串比较 `' ' < 'T'` 是系统性问题**：`2026-08-30T...`（ISO 格式）与 `2026-08-30 ...`（SQLite datetime 格式）直接做字符串比较，两个方向都会错——曾导致登录限流闸永远查不到记录、订单归因静默丢单、逾期预警提前误报；
3. **`date(completed_at)` 按 UTC 切天**：北京 00:00–08:00 的完工被算进前一天，计件工资统计错位。

**统一方案**：所有业务时间处理走本地时区格式化函数（如 `todayLocal()`），或改用毫秒时间戳比较：

```js
// 统一为同一种字符串格式再比较
const toLocal = (d) => new Date(d).toISOString().slice(0, 19).replace('T', ' ');
```

## 三、批量替换 / 正则改写必须回头验证

批量文本替换的"静默失败"和"误伤"是两个方向的坑：

- 批量 `sed` 把 helper 函数自身的实现替换成了对自身的调用 → **无限递归**（`RangeError: Maximum call stack size exceeded`），112 处建表函数全部失效；
- Python 批量替换因缩进不匹配（4 空格 vs 8 空格）**静默失败**，残留语法错误还照样提交；
- 文本替换误吞相邻行，把 `const status`、函数声明整行弄丢。

**做法**：

1. 用**带断言的替换**（匹配失败立即报错，而不是静默跳过）；
2. 替换后**读回整个文件校验**；
3. 特别检查 helper 自身是否被波及。

## 四、静默失败比报错更危险

- `ValidationPipe({ whitelist: true })` 会把**未挂 class-validator 装饰器的字段静默剔除**——筛选参数、查询条件全部失效，接口不报错但结果不对；
- 前端 `catch(() => null)` 把接口错误吞成 null，UI 照常渲染（错误被完全掩盖）；
- `saveChatMessage` 不检查 `response.ok`，落库失败静默发生，刷新即丢；
- 小程序 toast 与 loading 共享原生气泡，批量上传中的失败提示被立即覆盖，用户完全无感知。

**原则**：凡是"失败后继续跑"的代码路径，必须有明确的错误信号（日志 / 状态返回 / UI 提示），宁可报错也不要静默。

## 五、"构建通过 / URL 可达"不等于功能可用

- 自动化页面走查若只断言 URL 与"无横向溢出"，**白屏页也会全部通过**；
- 构建产物未设置生产环境标识时，打出来的是 Preview 身份、连的是测试后端；
- `vite build` 不会覆盖**未注册路由**的新页面——页面存在但构建图中没有它。

**做法**：断言页面**内容**而非 URL；用真实浏览器验证"能不能用"，而不是"能不能打开"。

## 六、开发环境缓存造成的假象

- `vite` dev server 加载缓存旧模块，源码已改但页面不生效（重启 dev server 解决）；
- 浏览器磁盘缓存旧 JS：`?v=2` 只作用在 HTML 上，`<script src>` 相对路径不带 query → 换端口（新 origin）才生效；
- Prisma 改 schema 后未 `generate` 就 build，报错信息与真实原因完全不匹配。

**记忆点**：改了没生效 → 先怀疑缓存，再怀疑代码。

## 七、npm 新安装脚本安全策略

较新的 npm 默认**拦截依赖的 install/postinstall 脚本**：

```bash
# 单包放行（包名作为位置参数放在前面）
npm install -g --allow-scripts=<package>

# 常驻白名单（注意：是白名单，会拦掉其他包）
# ~/.npmrc
allow-scripts=<package>
```

注意 `~/.npmrc` 的 `allow-scripts=` 是**白名单**语义——写了 A 包，B 包的安装脚本也会被拦（bcrypt / esbuild / prisma 都受影响）。常驻方案建议只放行确实需要的单个包。

## 八、数据库层高频陷阱

- **Decimal 序列化成字符串**：`1200` 变成 `"1200.00"`，前端数字输入组件与算术全部出错；
- **`COUNT(*)` 返回 BigInt**：JSON 序列化直接崩溃；
- **MySQL 列名大小写不敏感**：`userId` 与 `userid` 同时出现即报重复列，迁移中途失败；
- **`varchar(191)` 存不下富文本**：公告/公文正文会超长被拒，且 TEXT 列不能有默认值。

**做法**：金额字段在序列化层统一还原为数字；COUNT 结果显式转 Number；命名规范里提前规避大小写歧义；富文本列从一开始就上 TEXT。

## 九、卸载 agent 插件后的连锁失效

卸载一个提供 `orchestrator` 的 agent 插件（oh-my-opencode-slim）后，主程序直接不可用：

- **`Agent not found: "build"`**：插件删了，但四个内置 agent 仍是 `disable: true`，没有任何东西再提供 `orchestrator`——必须手动启用 `build/explore/general/plan`；
- **默认模型指向已不存在的模型**：`model` 写的是插件提供的 `magpie/deveco-code/GLM-5.3`，启动时被自动移除，字段变空——要同步改成仍存在的 provider/model；
- **卸载范围远不止插件注册**：npm 缓存（本例 335M）、`~/.cache`、`~/.local/share`、opencode storage、技能目录、shell rc 里的环境变量段落，逐项清理后全盘 `*插件名*` 扫描确认；
- **技能市场检索是字面/弱语义匹配**：搜 `goal` 返回 344 条无关结果，搜「持续运行」多是监控类——要换 `goal-driven`、`autonomous loop agent`、`long running task` 这类英文功能词；
- **装完的技能不能直接用**：`references/goals.md` 全是占位示例，必须先替换成真实目标，否则拆出来的任务是错的。

**做法**：卸载「提供核心能力的插件」前，先确认主程序的内置能力是否被禁用、默认配置是否指向插件；卸载后跑一次最小可用性验证（`debug agents` + 一条真实请求）。

## 十、给 agent 加「全局提示词」时的框架约束

想给一个 agent 框架（picoclaw）接入另一套提示词体系（dsh-purge），评估下来发现：**能接的是「内容」，接不了的是「机制」**。

- **hook 改 system prompt 会被指纹比对回滚**：框架在每轮请求前校验 system message 指纹，hook 改过就强制恢复原始消息并打 warning。照搬另一套框架的注入方式行不通，只能走原生的 PromptContributor / bootstrap 文件追加；
- **身份 contributor 的优先级可能高到无法覆盖**：`kernel.identity` 优先级 1000，任何 contributor 都越不过——「替换人设」这个语义在该框架里不成立，最多只能追加；
- **`AGENT.md` 会静默覆盖 `AGENTS.md`**：`loadAgentDefinition()` 读到 `AGENT.md` 直接 return，`AGENTS.md` 连 warning 都不打。自定义指令必须合并进同一个 PromptPart 末尾，另立一个 part 会让模型当成两份文档，还会破坏 cache 前缀；
- **改配置对运行中实例不生效**：`ContextBuilder` 持有构造时的配置快照，`gateway_restart_required` 只是个提示。把可变数据放独立文件、加入 `sourcePaths()`，靠 mtime 在下一轮自动重建，才能做到「改一次全局生效、不用重启」；
- **测试要隔离真实用户配置**：`Path()` 直接指向 home，测试会读到本机真实文件。用 `t.Setenv("PICOCLAW_HOME", t.TempDir())`，并且 `Path()` 不要做缓存。

**做法**：接入前先读框架的 prompt 构建链路（contributor 优先级、缓存失效条件、指纹校验），能走的只有「原生扩展点」；不要假设另一个框架的注入方式可以平移。

## 十一、配置托管器的卸载边界

卸载一个「多 Agent 配置托管器」，它统一管理各 AI 编码工具的模型与登录配置、负责开机自启、向 AGENTS.md 注入规则块时，三个边界要提前想清楚。

**托管是全链路的，卸载清单也要是全链路的。** 托管器往多个客户端的 `AGENTS.md` 注入 `begin/end` 标记的规则块。清理时只清了一个客户端的文件，另一个客户端的全局指令仍以 `<!-- xxx:begin -->` 开头、320 行内容全在块里（还含重复的规范副本），后续每个会话的上下文仍在注入它。**「全部卸载」要按注入标记全盘扫描所有被改写的文件**，不能按「我改过哪个」来回忆。

**被托管工具的故障，未必是托管器引起的。** 卸载后复测 `codearts models` 仍然失败——真凶是 `~/.config/kioslaverc` 里的代理残留：CLI 的 KDE 分支在 `ProxyType=0` 时仍回退读取 `httpProxy`/`httpsProxy` 等键，把所有请求塞进失效代理。清 GNOME 代理、卸载托管器都治不了它，必须逐个删键。**排查顺序应该是「先定位真凶，再扩大卸载范围」**，而不是反过来。

**启动入口决定环境。** 直接跑 `bin/<cli>` 会绕过安装器包装脚本的环境注入（`PLUGIN_ENV` 之类），切到错误的 data dir 并报「文件夹未被信任」。用包装入口启动，问题消失——「换个方式启动就好了」通常意味着环境变量在包装脚本里。

**做法**：卸载托管器前先列清单——它托管了哪些工具的什么（模型、登录、自启、指令注入）、每个被注入文件的清理方式；卸载后对每个被托管工具跑一次最小可用性验证；故障复现时先做根因定位，不要把「顺手全清」当成修复。

## 十二、和上游客户端对齐：别靠猜

给一个官方 CLI 写代理，最容易忽略的是**请求头里的追踪与风控字段**。不补，短期可能没事，长期有被封控的风险。

**先从二进制字符串猜，一定不全。** 早期只从 CLI 二进制里搜出 `x-ot-trace-id`、`x-ot-client-type` 几个头，以为够了。实际 CLI 还发送 `x-ot-span-id`、`x-snap-traceid`、`x-ot-client-version`、`x-ot-function`、`plugin-name/version`、`ide-name`、`user-msg-id`、`created-time`、`model-id/name`、`X-Language`、`x-session-affinity` 等一整套——**字符串搜索只能看到常量，看不到运行时拼出来的值**。

**正确做法是实跑抓包。** 以调试模式启动官方 CLI（`codearts run` 开 DEBUG），抓它真实发出的请求，逐项记录请求头与生成规则：trace/span 每次请求新生成，`x-snap-traceid` 是 `<trace>_<span>` 的拼法，没有客户端 session 时用一个进程级兜底，UA 要带版本号。补齐之后还要把这些头**纳入签名**（HMAC-SHA256），否则签名对不上，头补了也白补。最后用真实上游请求验证，返回 `HEADERS_OK` 才算过。

**另一个容易设计错的是「定时任务 + 一次性凭据」。** 每日签到把「刷新 web 登录」当成硬前置，而 refresh token 是一次性的、已经被前一天的登录消费掉了——第二天必然报 `invalid refresh token: 'the refresh token has been used'`，整个任务以退出码 1 结束。这里的选择题是：加容错（刷新失败但 Cookie 有效时继续），还是砍功能。用户选了后者——**一个功能的依赖前提本身不成立，删掉比打补丁干净**。

**做法**：这类「对齐上游」的工作不要靠静态推断，跑一遍真实客户端、抓一遍真实请求，比读十遍文档都准；一次性凭据不要放进定时任务的前置链路。

## 十三、给上游客户端写代理：加密、限流与环境漂移

代理类项目继续跟上游客户端版本走，又收了三个类型的坑。

**「国密」未必是国密。** 上游客户端宣称的 SM2 密钥协商，抓包看协议实际是 **P-256 ECDH**——共享密钥做 SHA-256 后取前 16 字节当 SM4 key。名字和实现对不上时，以实现为准；照着名字找库会找错。加密落地还有两个细节：请求体必须是 **base64 文本**（发原始二进制被上游 400 拒绝，它按文本解析密文）；加密 SSE 帧的字段顺序是 `iv:tag:ciphertext`——不是直觉的 `iv:ciphertext:tag`，按 CLI 调用参数顺序取，猜错了 tag 长度必报错。

**上游的限流错误体别原样透传。** 上游返回自家格式的 429，客户端读不出来 `retryable` 字段就当不可重试直接放弃。代理层要做归一化：识别上游限流错误码，改写为标准 `429 + Retry-After` + `rate_limit_error` 结构。**「上游正常返回」和「客户端能正确处理」之间隔着格式翻译。**

**打包环境自己会漂移。** 一次 Windows 发布失败，看报错像合并冲突搞坏了代码——实际是 runner 的 PowerShell 7 上不存在 `Expand-Archive` 的 3 参数重载（半年前还是存在的）。环境类失败的特征是「错误位置与最近改动无关」；改用 .NET API 的 2 参数解压后通过。类似的还有 `cargo fix` 在 Linux 上把 Windows 专用变量改名、导致 Windows job 编译失败——**跨平台项目里，自动修复工具的「修复」本身要按平台审查**。

**做法**：跟上游版本升级后，把「二进制常量提取」和「真实运行抓包」各做一遍再改代码；限流、鉴权类上游错误在代理层统一翻译成标准结构；跨平台的自动修复加 `#[cfg_attr]` 白名单而不是改名。

## 十四、CLI 自升级的跨分区陷阱

一个官方 CLI 的自升级把整个工具搞挂了：升级器先把旧二进制改名成 `codearts.delete`，再从 `/tmp/agentkernel` 把新版本 **rename** 到安装目录——但 `/tmp` 是 tmpfs、家目录在 xfs，跨文件系统 rename 直接报 `EXDEV`。结果旧二进制已经被改名、新二进制没落位，CLI 完全不可用。

恢复靠两步：`cp` 新文件到 `bin/codearts` 再 `chmod 755`（复制而不是移动，能跨分区），确认 `--version` 后把 `codearts.delete` 备份删掉。

根治是在 wrapper 里注入临时目录：

```bash
# ~/.codeartsdoer/installers/codearts
export TMPDIR="$HOME/.cache/codeartsdoer-tmp"
```

让下载、解压和 rename 全在同一个分区完成。注意**重装 wrapper 后要重新加回这行**——它不在包管理器管理的文件里，升级会覆盖。

另一个连带的坑：升级失败后 `--version` 显示的仍是旧版本，看起来「没升级成功」，实际官方已经发了新版。**判断版本要以官方 release 为准**，不能只信本地命令输出。

还有一处是测试的问题。插件里有「模型数量 == 12」的硬断言，上游把模型目录缩到 9 个，测试直接挂。这种「跟上游数据强绑定」的断言要改成跟随目录常量（`CATALOG`），而不是写死数字。

## 十五、Agent 工具的执行边界：deny 正则、workspace 与群聊

给聊天机器人加文件操作和命令执行，权限模型比功能清单重要。这一轮在 picoclaw 上撞了三件事。

**`rm -rf` 执行不了，与 bwrap 权限无关。** 用户反馈「workspace 里应该有完整权限，为什么 rm 都执行不了」，查下来是 `defaultDenyPatterns` 里的正则直接拦掉了 `rm -rf`，和沙箱挂载无关。改法分三层：workspace 内放开、越界仍然拦、`workspace/memory` 只允许脚本改不允许直接删除。

**工具注册了不等于页面能用。** `send_tts` 在 Agent 内部已注册（`agent_init.go:259`），但工具目录（catalog）没有条目，后台看不到、聊天提示「发不了语音」。工具定义、catalog、blocked 原因展示、保存校验要一起补。

**群聊自动回复不是布尔开关。** `ShouldRespondInGroup` 是同步规则，没有上下文缓冲，也不会调用模型。「看最近聊了什么再决定要不要接话」需要新增一层群聊回复判定器，先做 P1 规则版 + `contextual` 配置骨架，再按实际群消息量决定是否接模型判定。

顺带记一条接口接入的：知乎全网搜索是 `GET https://developer.zhihu.com/api/v1/content/global_search`，`Authorization: Bearer` + `X-Request-Timestamp`，返回 `Code/Message/Data.Items`，单次最多 20 条；`range=d/w/m/y` 要自己转成 `publish_time>=<unix>`，不能直接传给 API。

## 十六、全 IM 渠道：先对照参考实现，别自己试

给 agent 补 IM 渠道（QQ/微信/飞书/钉钉/Matrix），最耗时的不是接协议，是在「格式假设」上反复试错。

**SILK 的教训**：先给 QQ/微信做了 SILK 出站转码，1.1.1 修类型、1.1.2 直接删掉恢复 MP3。原因不复杂——go-silk 不兼容 QQ 的语音格式，iLink 会把 bot 发的语音直接丢弃。而项目里本来就有一个 dsh-im 参考实现，直接对照它能一步得出「SILK 不可行」的结论。有参考实现时，先读它再动手，别把调试当探索。

**一个渠道一个坑**：QQ 要区分群/单聊的 msg_type 与 file_type；微信 iLink 只收 SILK、语音上限 60 秒；Matrix 的 E2EE 媒体要单独走加密上传；飞书的语音/话题/命令面板是另一套事件模型。这些差异在设计阶段列成表，比写代码时逐个撞强。

**全渠道的公共部分只有三件**：渠道门禁（voice_enabled 默认关闭）、媒体入库（下载校验后进 MediaStore）、失败降级（语音失败退文件或文字）。其余都要按渠道分开写。

## 十七、同一协议的两份实现：逐点对齐清单

一个 CodeArts 插件的参考实现（`opencode-codearts`）和 DSH 版（`dsh-codearts`）是两套代码，协议相同。参考实现发到 v1.2.5 时，另一份要跟着对齐——这件事的难点不是写代码，是**别漏点**。

v1.2.5 的变化拆开看有四项，分散在不同文件：

- `x-ot-client-version` / `plugin-version` 升到 CodeArts CLI **26.12.5**（风控头版本）；
- 模型级限流 `ModelArts.81101/81114` 归一化为可重试 429（`soft_rate`，输出 `codearts_upstream_rate_limit`、保留 `Retry-After: 1`）；
- `model_mode` 进模型静态快照（运行时 `/models` 有、快照里缺）；
- 协议、端点、SM4-GCM、9 个模型目录**没有变化**——这四项要明确「不动」，而不是顺手重写。

**只改一个常量就假装对齐了，是这类项目最常见的假完成。** 判据是拿参考实现的 diff 逐文件过一遍，把「变了的」和「确认没变的」都列出来。另一条范围纪律：用户说「这个插件只服务 DSH、不做通用外部代理」时，别顺手把代理能力做进去——范围一旦扩张，后面每个版本都要跟着维护两份。

## 十八、独立项目的依赖与许可证边界

三个「独立运行」的项目在同一周里做了同一件事：**清掉不该有的宿主依赖**。

- 一个 Electron 分支引了 `opencode` 包——分支是独立分发的应用，宿主依赖只会让部署多一层，而且版本被宿主项目绑死；
- 一个代理插件依赖 `opencode`——它本身就是独立服务，不依赖宿主也能跑；
- 移除之后必须**在 CI 补运行测试**：只删依赖不加测试，回归无人发现。

同一周还修了许可证：一个项目的 LICENSE 早已是 Apache-2.0，但 `package.json`、README 里的声明没跟上——**许可证切换要全仓一致**（LICENSE 文件、包元数据、README 三处），不能只改一处。

另有一条插件卸载的清单经验：卸载一个 DSH 插件（`dsh-web-all`）要清**五处**——`package.json` 的 `dependencies`、`dsh.profile.bundles`、`node_modules` 里的 scope 包、`pnpm-lock.yaml` 的引用、`cordis.patch.yml` 的残留条目，外加 `pnpm-workspace.yaml`。漏任何一处，启动时都会被重新挂载；清理完要用启动日志确认「那几个 remote 插件没有再出现」。

## 十九、AI 多 agent 并行改大仓：编排纪律与验证边界

年末用 AI 编程工具（Antigravity）对几个大仓（19 万行的 Go agent、14 万行的 Rust 编辑器）做了「全仓审查 → 分批并行整改」。工具本身很强，但这次真正踩出来的是一套编排纪律。

**互斥文件边界只能防「同文件覆盖」，防不住「跨包编译中断」。** 每轮并行派 4 个子代理、各自只改互不重叠的文件集，但两个 worker 的在途改动仍会打断兄弟 worker 的编译/测试：A 正把字段改成 `atomic.Bool`，`migrate.go` 就报 `cannot use false as sync/atomic.Bool`；B 正把 `Config.sensitiveCache` 改成 `atomic.Pointer`，`config.go` 就报 `undefined: SensitiveDataCache`。守着文件边界的兄弟 worker 也被连累。对策：跨包公开类型/方法**只增不改、向后兼容**，最终由主控在所有 worker 落盘后统一 `go build`/`cargo check` 收口。

**高被引共享文件要「串行收口」，不能并行。** `state.rs`/`app/mod.rs` 这种被大量引用的文件，如果两个子代理并行编辑，会互相踩对方的替换区间，报 `edit N's Target is inside edit M's Target`、整批 `no edits were applied`。做法是给这类文件单独安排一个「串行收口子代理」，等并行批次落定后再统一改。

**「全程禁止本地编译」是纪律，也是代价。** 让所有子代理只静态推理、不跑编译，确实避免了并发编译的资源抢占，但类型/借用/边距/计数这类只有编译器能确认的错误，只能靠 push 后 CI 暴露，于是连吃多轮 CI 返工（`image` 同名模块遮蔽真 crate、`&tab.content` 与 `&mut tab.pipeline_state` 借用冲突、移除 `DerefMut` 后 `tab.path=` 报 E0594）。盲改必须配更强的静态自检。

**子代理的「二手报告」要交叉核实再采信。** 5~8 个并行审查子代理会返回各自的报告，但直接汇总会带偏——主控要逐条回源码抽检关键结论（条件、行号、计数）后才归类，避免把误报当事实写进整改方案。同样，某个子代理长时间无落盘或 `Upstream stream ended` 失败是常态，「派子代理核实」本身耗时不可控，必要时主控直接逐文件收尾。

**别让「安全加固」变成线上事故。** 一个 agent 项目整改时擅加 `Upgrader.CheckOrigin` 同源检查 + CSRF 中间件，把正常的反向代理/代理域名 Origin 全拦死，线上 WebSocket 全部断连（`request origin not allowed`）。教训：安全加固要顾及既有部署形态，没有明确配置时默认放行，而不是一刀切。

**一条正面经验：有参考实现时先对照，别自己试。** 无论 SILK 语音格式还是 CDP 中文注入，「上游/参考项目已经证明不可行或怎么做」的结论，直接读它比反复调试省得多——把调试当探索是最贵的用法。

## 二十、给 AI agent 接第三方 CLI 工具：PATH、凭证与群聊只读

给一个 Go 写的 agent 运行时接入 B 站与小红书（社区已用 uv 装了 `bili` / `xhs` 两个 CLI），坑不在调用本身，而在「运行时环境」与「权限边界」。

**CLI 走原生工具的子进程，别走 `exec` 工具。** 用户的 `exec` 沙箱把工作区外目录限制了，而且有 deny 正则，调起来会被权限拦截。正确做法是每个平台写一个原生工具，内部 `exec.CommandContext` 固定 argv 直接调用 `bili` / `xhs`，不经过 shell、不接受模型拼命令字符串；位置参数里拒绝 `-` 开头，路径参数校验 workspace 边界。

**systemd 用户服务的 PATH 只有 `/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin`。** `uv tool install` 把 CLI 装在 `~/.local/bin`，`exec.LookPath` 直接找不到（报 `executable file not found in $PATH`）。光在 shell 里 `which` 得到不算数——要在服务进程里解析：优先 `PATH`，找不到再回退 `$XDG_BIN_HOME`、`~/.local/bin`、`~/.local/share/uv/tools/bin`，并把用户目录追加进子进程 `PATH`。更隐蔽的一层：`os.UserHomeDir()` 在 Linux 上只看 `$HOME`，systemd 单元被杀掉 `HOME` 时直接失败，要再回退 `os/user.Current().HomeDir`（passwd/NSS）。

**登录凭证由 CLI 自己管，但扫码要区分「有没有浏览器」。** `bili login` 能在终端出二维码、写 `qrcode.png`；`xhs login --qrcode` 固定走 Camoufox 浏览器，无头服务器会卡在下载/启动浏览器。小红书有纯 HTTP 的 `qrcode_login(prefer_browser_assisted=False)`，用其 venv 的 Python 包一层替换终端显示函数即可出码。登录/退出/写入只许私聊，群聊只读——判据用可信的 `ChatKind`，而不是模型参数。

**Cookie 登录是把双刃剑。** 用户把 Cookie 粘到聊天窗口、模型经工具参数转发，会进会话历史；所以工具日志、错误、返回值都必须脱敏，只留动作名/计数/错误码；写凭证要临时文件 + 0600 + rename，失败回滚原文件。


## 二十一、全量审查之后的修复：拦截入口、环境变量与发布条件

**拦截只写在一个入口等于没写。** 一个分支给 `credentialService.load()` 加了「官方账号凭据不读」，但 `loadMany()`、`recoverUnreadable()`、`loadOAuthSessionSnapshot()` 都没拦——批量读入口绕过后不但能恢复官方登录态（半登录分裂态），解密失败还会把共享目录里官方客户端有效凭据删掉。**同一判定的所有读写入口要一起短路**，并补「读→删→恢复」的回归测试。

**开关 UI 有了，消费点没接。** 「反馈 / 会话分享 / 编码套餐购买」三个用户开关在设置页可见，但反馈入口至少 7 处没走门禁，主进程菜单和设置搜索里还留着——统一个 `resolveVendorServiceEnabled(service, settings)` 并让 UI hook、主进程菜单、搜索索引都走它。

**「只传 Chromium 参数」不是配置代理。** 一个 Electron 应用的启动器在修代理时只加了 `--proxy-server=http://127.0.0.1:7890`，应用侧网络仍然不通——要**同时注入 `HTTP_PROXY/HTTPS_PROXY/ALL_PROXY` 环境变量**（含小写），并设 `NO_PROXY=localhost,127.0.0.1,::1` 保住本地回环。

**Git 工具链里「改本地 remote 再 push」的顺序坑。** 仓库改名后先把本地 `origin` 改成新名再 `git push` 会报 `Repository not found`；要先 `gh repo rename -R org/旧名 新名 --yes` 改远端，再改本地。

**门禁脚本自己会假阴性。** 一个「默认值回归检查」脚本用字符串匹配 `ZCODE_TELEMETRY_ENABLED` 判断遥测开关，识别不了 `!`、`=== false`、`||` 旁路，AST 检查还把嵌套回调里的 `initAutoUpdater` 认成顶层调用——**用 AST 断言顶层的语句顺序、正合取守卫（`&&` 链），并对每个新入口补「反面测试」**。同理，`release.yml` 里 `if: always()` 会在某平台失败时照发残缺版本，改成 `!failure() && !cancelled()` 后又因 macOS runner 排队超时被取消而跳过发布，最终拆成 `build-windows`/`build-macos` 两个 job、publish 只要求核心平台成功。

**给 agent 写文档时，「缺失」要分三类：** 真缺的功能、僵尸配置字段（配置在、运行时没人读）、纯文档漂移（代码早做了、文档还停在旧版本）。分类不清就会把漂移当缺失、把僵尸字段当已实现。


## 总结

这 14 类问题有个共同点：它们都不在正常路径上，跑通一次就忘了，直到在生产环境用更难看的样子冒出来。清单放在那里，代码审查和验收时逐条对一遍，比每次重新踩划算。毕竟我已经替你们踩过了。
