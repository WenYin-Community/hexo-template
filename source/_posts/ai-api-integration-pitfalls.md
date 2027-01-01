---
title: "对接多家大模型 API 的踩坑与治理经验"
author: "学姐大人"
date: 2026-08-08
categories:
  - "AI"
tags:
  - "llm"
  - "api"
  - "nodejs"
  - "websocket"
  - "sqlite"
  - "integration"
---

本文汇总 AI 应用集成类项目（图像/视频生成服务、Web 聊天应用、模型代理插件）对接多家大模型 API 时积累的踩坑记录，覆盖**配置加载、多厂商 API 差异、并发语义、数据落库、安全与渠道接入**六个方向。

<!-- more -->

## 一、配置与环境变量：加载时序是第一坑

**ESM 的 import 提升导致 dotenv 未生效**：模块顶层固化的 `getConfig()` 在 `dotenv.config()` 之前执行，读到 `undefined` 走了兜底分支，而请求内的惰性 `getConfig()` 返回正确值，表现为"接口行为对、启动横幅错"的矛盾现象。

**原则**：读环境变量的初始化必须放进 `dotenv.config()` 之后调用的函数里（lazy `process.env`），不要在模块顶层固化配置对象。

其他配置陷阱：

- `.env` 解析纪律：值不加引号、不写行内注释（dotenv 会截断）；BOM 会让首行失效；`export KEY=` 写法解析失败；
- **优先级**：前端 localStorage 的 key 高于服务端 `.env`；systemd/Docker/PM2 注入的同名环境变量**不会**被 dotenv 覆盖——"`.env` 看似失效"往往是被上层注入覆盖了；
- **key 保存用 `change` 事件需失焦才触发** → 改 `input` 实时保存。

## 二、多厂商 API 差异：必须做多路径兜底

同一厂商不同模型版本、不同中转站的行为差异远比文档复杂：

- **视频任务"完成但无 URL"**：旧代码只认 `result.video_url`，实际值在 `metadata.url` → 多路径兜底：`metadata.url → metadata.video_url → video_url → url → data[].url`，并打印响应前 500 字符便于排查；
- **查询端点变更**：`GET /v1/videos/{taskId}` 对新模型无效，需改用带 `model_name` 的专用端点 → 任务 ID 必须持久化进表（加列 + 旧库幂等迁移）；
- **请求体不通用**：V2.0 用 `height/width/num_frames/frame_rate`，2.5 用 `mode/seconds/size/aspect_ratio`，传旧字段被 400 拒绝；时长由帧数决定时须满足 `8n+1` 且不超过上限（121≈5s、241≈10s、361≈15s）；
- **错误信息要区分归属**：`model not allowed for this api key` 是入口校验（模型不存在）；`upstream request failed` 是出口转发失败（中转站文案）——两者排查方向完全不同；
- **模型识别三级优先级**：环境变量覆盖 > 上游元数据（`input_modalities`）> 内置兜底；模型目录动态拉取要落盘缓存（同步 hook 里必须先读缓存）；
- **判定真实模型不能看客户端配置**：经本地代理时，settings 里的模型名与真实模型不一致，要读会话记录里的 model 字段。

## 三、并发与流式：语义比连通性重要

- **同一 session 的并发语义**：实测网关对同一 `session_id` 的并发请求只处理最后一条，且回复广播给该 session 的所有连接——测试只数"3/3 收到"不比对内容会误判通过；
- **并发槽位泄漏**：`AbortSignal.any()` 写在 `try/finally` 之外，`acquire()` 成功、进 try 之前同步抛错会越过 finally，槽位不释放（后续请求挂死）。修复：构造移进 try 内 + 手写信号合并函数；教训是**负向路径也要验证**；
- **空闲超时被误判为客户端断连**：管道传了含预算的合并信号，上游静默 120s 被掐断 → 应传"客户端真的断开"的信号；
- **keep-alive 静默断**：上游服务静默断开的长连接需要在 dispatcher 层关闭（Node fetch 按规范丢弃 `Connection` 头，照抄无效）；
- **重试机制要防重复显示**：网关空响应重试会导致一条回复分段多次出现；
- **去重修复引入的回归**：2.5 秒静默阈值先 flush 前半段，完整版到达时因前缀相同被判为副本丢弃 → 正确语义是"同源更长版本原地替换"，等长或更短才丢弃。

## 四、数据落库：SQLite 与消息存储

- **SQLite 非原子写盘**：直接写库文件有损坏风险 → 先写 `chat.db.tmp` 再 `renameSync` 原子替换；
- **`saveChatMessage` 不检查 `response.ok`**：落库失败静默，刷新即丢，写操作必须校验响应；
- **WAL 与 `-shm` 文件**：只读打开 WAL 库需要 `-shm` 存在，某些平台进程一关即删 → 读副本更稳；`DELETE` 不缩文件，需 `wal_checkpoint(TRUNCATE)` + `VACUUM`；
- **记忆隔离的实测结论**：网关的记忆按渠道隔离（`dm_scope: "per-channel"`），所有 Web 连接属同一渠道 → "新会话记得旧内容"在应用侧无法根治（`session` 隔离对记忆无效，已实测推翻原假设）；
- **命令面板与全角输入**：中文输入法下的全角斜杠「／」(U+FF0F) 不会触发命令面板，需归一化。

## 五、Web 安全加固清单

- **反代后限流按代理 IP 计数**：未设 `TRUST_PROXY=1` 时所有用户共享一个限流桶；反过来 XFF 可伪造也能绕过限流——两侧都要处理；
- **CSP 去 `unsafe-inline`**：改 per-request nonce；
- **上传接口加限额**：multer 补 `limits.files` 防内存放大 DoS；
- **`decodeURIComponent` 需 try/catch**：畸形 Cookie 曾直接 500；
- **轮询解析用 `safeJson`**：一次裸 `res.json()` 解析错误会终止整个任务链；
- **删除类端点要防误伤**：不带实体 ID 的批量删除端点会清空所有会话（危险端点应直接删除或强制必填过滤条件）；
- **图片落库别用占位符**：19 字节占位符会让 grep 审计出现假阴性，二进制数据要二进制安全搜索。

## 六、自研 Markdown 渲染的三个坑（零依赖实现）

- `target="_blank"` 的 `_blank` 被斜体规则吃掉（`_` 解析优先级）；
- 全局 `input { width: 100% }` 会把任务列表的复选框撑满整行；
- `- 项` 紧跟 `1. 项` 时不能合并进同一个 `<ul>`。

## 七、多 Provider 生成站的渠道接入

有一个生成站已经支持 DashScope / Volcengine / OpenAI，现在给它接入新渠道（AI778），遇到的是「文档契约与真实接口不一致」的典型样本。

- **官方标注的"兼容 OpenAI"只覆盖少数模型**：16 个按次图片模型里只有 1 个在文档里标了 OpenAI Images 兼容，其余默认走本站媒体协议（提交 `POST /v1/media/generate`、轮询 `GET /v1/skills/task-status`）。按 OpenAI 格式一刀切接入，会让其余 15 个全部不可用——**先按模型逐个确认协议，再决定统一层写在哪**；
- **必填参数缺失时上游只回 400，不说是哪个参数**：22 个视频模型只传 `prompt` 与参考图，全部被拒。解法是从官方模型详情接口（`/v1/skills/models/{name}`）生成一份参数定义（必填默认值 + 常用枚举），提交前自动合并；
- **同一语义的参数名有三套**：`size`、`aspect_ratio` + `resolution`、`aspectRatio` + `imageSize` 并存，前端不能写死一套控件；
- **按次计费的单位要确认**：视频按「次」（一个生成任务一次），不是按秒；但部分模型按分辨率/时长档位乘系数加价，价格标注必须带倍率；
- **删掉一个渠道后，localStorage 里的旧选择会让页面直接崩**：`provider=gemini` 已从下拉删除，`select.value` 变成空串，`MODELS_T2I['']` 为 `undefined`，渲染时 `Cannot read properties of undefined (reading 'forEach')`。恢复选择前必须校验值仍存在，渲染函数也要空值防御；
- **页面初始化会把读接口限流打满**：固定 6 个 GET + 切回标签页每 3 秒重拉 5 个接口，很快 429。解法是固定列表不请求、specs 本地缓存 24 小时、切回不刷新、读接口单独放宽（300 次/分钟），写操作保持 30 次/分钟；
- **`bootstrap.Tab.show()` 只切 UI 不同步业务状态**：刷新后恢复上次标签页，`currentMode` 仍停在旧值，视频页显示图片参数。手动点击、刷新恢复、程序化切换必须走同一个 `applyModeUi()` 入口，并监听 `shown.bs.tab`；
- **模型与帧位不匹配会被静默忽略**：选「图生视频首帧」却上传尾帧，尾帧不生效也不报错，首尾帧效果必须选「首尾帧」模型。

**做法**：把每个渠道的「协议 / 参数定义 / 计费单位 / 帧位能力」做成数据，而不是散落在前端条件分支里；渠道删除时同步清理持久化的用户选择。

## 八、代理层：请求头与会话 ID 的语义

代理服务把上游专有协议转换成本地 OpenAI/Anthropic 协议，维护时最容易出错的是**请求头里那些「看起来可以透传」的 ID**。

**36 位带连字符的 UUID 不一定是上游能接受的会话 ID。** 某个客户端把标准 UUID 放进 `x-session-id`，代理原样转成上游的 `Session-Id`，上游直接拒绝（`Session-Id is too long`）；另一个客户端不发这个头，所以一直正常。根因是上游只接受 32 位无连字符形式。修法是在代理内统一归一化（去连字符 + 校验长度），而不是让每个客户端各改各的。同一轮里 `exitSessionQueue` 的连带 400 也一起消失——**一个头格式错误会让多个端点同时表现异常**。

**上游换头名时，旧头要兼容一段时间。** 上游把 `x-deveco-request` 改成 `x-deveco-task`、`x-deveco-client` 固定为 `包名@版本`、新增 `x-deveco-parent-session`。代理侧的正确做法是：新头照发、旧头继续透传兼容，而不是二选一。

**版本号不能靠运行时推断。** 直接用 `node dist/proxy.js` 启动时，打包工具注入的版本常量会退化成 `0.1.0`，`x-deveco-client` 就报错版本。改为从 `package.json` 读，systemd 与开发模式才一致。

**静态兜底的 limits 经常是估的。** 原来写 `202752 / 131072`，渠道实际是 `170000 / 32000`。代理侧要做两件事：把真实值暴露在 `/v2/models` 的 `context_length` / `max_output_tokens`，并在请求超出时 clamp，而不是等上游回 400/413。

**未知的推理档位不要透传。** `turbo`、`null`、对象、数字都实测过，上游会 400；未知或非字符串直接丢弃、让上游走默认档，全部场景恢复 200。

**流式只返回 reasoning、没有最终 content**，不一定是协议 bug：小 `max_tokens` 被模型的思考过程耗尽，内容断言至少要给 256–512。

## 九、免费额度、WAF 与「直连反而是最优解」

想用一个免费翻译 API 搭自建代理，评估了一圈免费平台，最后结论是**直连**。过程里的判断值得记。

**免费平台的额度要先算「形态能不能用」，再算「量够不够」。** 体验版每月 3,000 资源点（约 3 元），但云函数超时固定 3 秒、内存固定 256MB 且不可改，451 字的长段落必被切断，翻译代理这个形态直接不可用。唯一可行的是云托管容器（0.25 核/0.5GB、`MinNum=0`），免费额度约 100 实例小时/月，但 `MinNum=1` 常驻月耗 21,420 点，约 4 天烧完额度。**「免费」要按自己的请求形态折算，不是看总额度数字**。

**代理的出口 IP 可能被上游 WAF 整段封禁。** Cloudflare Worker 部署、域名、鉴权、CORS 全部正常，本地 Wrangler 联调也全过——但线上翻译请求返回 412（`request was banned`）。本机用相同 UA 直连 200，`wrangler dev --remote` 边缘探针直接 TLS reset：**上游按出口 IP/网络位置拦截**。本地 200 不代表边缘 200；遇到这种就只能放弃代理方案。

**WAF 还会看 UA 和 Origin。** 两个实测：

- OpenAI SDK 的默认 UA（`OpenAI/Python ...`）触发 412，官方 UA 加 `X-Stainless-*` 头为 200，创建 `AsyncOpenAI` 时显式覆盖 `User-Agent`；
- 浏览器扩展的 `chrome-extension://` Origin 被上游明确拒绝，沉浸式翻译这类插件不能直连。

**`max_tokens` 超上限会返回 200 + `invalid_request` body。** `65535`、`32768` 都是 HTTP 200 但 body 是错误，`16384` 才正常。不能只看状态码，**必须断言译文非空**——这也顺带暴露了 CLI 工具失败仍 exit 0 的问题。Actions 显示 success 但译文为空，工作流要加内容断言。

**合入 main 时被 bot 提交拒掉是常态。** 统计类 workflow 会自动回写 README，push 报 non-fast-forward 就 rebase 到最新远端再推，不要强推。

## 十、发版链路与「按次」计费的判断

两个看着琐碎、但每次都会重演的问题。

**不要和 CI 抢 Release。** 推完 tag 立刻手动 `gh release create`，和 CI 的「建 draft → finalize」并发撞车：CI 报 `already_exists`，源码包没上传，还留下一个重复 Draft 孤儿，事后要补资产、补说明、清孤儿。正确的发版只有三步：**改版本号 → 提交 → push（含 tag）**，Release 创建、打包、上传、body 全部交给 CI。**「我来补一下更快」是这类事故的通用诱因。**

**「按次计费」要看渠道，不能看模型。** 一个模型可能有 5 个渠道：4 个按秒、1 个按次，而那个按次渠道单价约是按秒 4 秒的 9 倍——标成「按次」会误导用户。反过来，标着按次的模型也可能因为 Key 的分组下线而完全不可用（要查 `available_for_this_key`）。判断顺序是：先按渠道筛计费方式，再确认该 Key 能走哪个渠道，最后按「当前 active 渠道的最低价」刷新价格——**历史标签价会随渠道上下线失效**，不能沿用。

## 十一、渠道可用性：API 列表、官方文档与 Key 分组的三角关系

给生成站接新模型时，最容易犯的错是把「模型存在」当成「能用」。这三件事经常各说各话：

- **官方文档列了，`/models` API 还没返回**：`qwen-image-2.1-turbo` 在百炼「模型选型」文档里参数和 pro 完全一致，但 `/models` 接口没这个 ID——接进去调用只会报「模型不存在」。这类「已发布未放量」的模型，接可以接，但要标清未验证；
- **API 列表有，Key 的分组已经下线**：`qwen-image` 明明按次计费，`available_for_this_key=false`、唯一渠道已下线，加进下拉就是给用户一个必失败的选项；
- **文档页 URL 猜不得**：百炼的文档页猜路径返回统一 404，改用浏览器渲染模型列表页，或者利用文档的 `.md` 后缀直取权威清单更稳。

还有一个反复出现的展示问题，**平台标价会随渠道上下线失效**。历史标签价对应的按次渠道已经下线，页面上还挂着旧价格，用户按标价预估必然对不上账。刷新顺序应该是「当前 active 渠道 → 筛计费方式 → 取最低价」，不是「沿用上次的数字」。这一轮按这个口径把 32 个模型的价格全刷了一遍，同时删掉 8 个渠道已下线的模型。

**前端与后端两处模型列表要一起改。** 给 v2.9.1 补模型时，后端白名单和异步提交都就绪了，图生图下拉却没列出来，批量替换只覆盖了文生图列表，两处列表是独立维护的。发布后用户点不到，等于没接。

## 十二、电信星辰接入：产品名与 model 字段不一致，以及凭据加密的边界

接入「电信星辰 AI」时，第一个坑不是鉴权，是**名字对不上**：产品叫 Xing-Video2.0，上游请求体却要求 `model: "Xing-Video2.1"`，不建固定映射就调不通。这类「产品名 ≠ 模型 ID」在国产平台很常见，别拿界面上的名字直接当 API 参数。

鉴权和返回还有几个细节：

- 鉴权是 `Authorization: Bearer` + `X-APP-ID` 双头，两个都要配；
- 图像走 `GET /aipaas/lm/v1/asyncResult/query` 轮询，视频走 `GET /v1/tasks/{task_id}`——同一家平台两条异步链路；
- 返回的文件路径是**裸签名路径**、不带域名，直接展示会 404，服务端要统一拼上 `https://api-maas.teleai.com.cn/aipaas-file/lm`；
- 图像接口只支持文生图、没有参考图入参，图生图入口要明确拒绝，而不是让用户选了才报错。

另一类问题是凭据存储。把 Key 加密进 SQLite 之后，**加密密钥本身成了单点**：`data/credential-key` 丢了，已保存的 Key 全部解不开，所以必须备份它、或者用 `CREDENTIAL_ENCRYPTION_KEY` 显式指定。多用户靠页面访问密钥隔离（`FRONTEND_ACCESS_KEYS`，未配置就维持单用户），验证时用两个账号互查，确认对方数据全部 `false`、库里是 `v1:iv:tag:cipher` 密文。

顺带一条 Skill 的教训：给 Agent 用的工具 Skill 里**不要写死部署域名**，改成模板 + 动态路由按请求地址渲染，反代下要开 `TRUST_PROXY=1` 才能拼出 `https://`。以及「Agent 免传 Key」必须把 Key 配在服务端 `.env`——网页保存的 Key 只对网页生效，两者不是一套凭据。

## 十三、语音 TTS：双 Provider 与渠道格式

给聊天机器人加语音输出，接了两家 TTS：MiMo 和 Qwen-Audio-TTS。这一块的坑集中在「格式」和「渠道适配」上。

**MiMo 的请求形态不是常见的 `input=文本`**：它把 `user` 当音色描述、`assistant` 当目标文本；`optimize_text_preview=true` 且省略 `assistant` 时，返回的是 `final_text_preview`（文本优化预览）而不是音频。四种调用实测都返回 **24 kHz 单声道 MP3**，时长从 2.24 秒到 30.88 秒不等。支持预置音色、风格指令、音色设计三种模式。

**Qwen 的兼容接口不通**：`/audio/speech` 返回 404（无 body）、`/chat/completions` 返回 400 `invalid_parameter_error: url error`。最后改用独立的原生 `SpeechSynthesizer` 协议，Base URL 由配置传入，失败时不切换 Provider/Endpoint。**兼容接口不存在时，不要用猜路径的方式硬试**。

渠道侧的问题更大：

- **QQ 只认 WAV/OGG 的时长解析**：MP3 算不出时长就会被降级成「文件卡片」而不是语音条。解法是加一个纯 Go 的 MP3 CBR/VBR 解析器，只在时长 ≤60 秒时走 `file_type=3 + msg_type=7`；
- **微信的语音条只接受 SILK**：按 `VoiceItem(type=3, encode_type=7)` 发 MP3，API 返回成功但客户端不渲染，典型的「假成功」。而 iLink 的 `voice_item` 只收 SILK，且语音上限 60 秒（实测 83.5 秒直接超限）。最后改成 MP3 文件附件，原生语音条没有交付；
- **入站 `.amr` 其实是 SILK v3**：文件扩展名是 `.amr`、内容以 `#!SILK_V3` 开头，`file` 和 `ffprobe` 都判无效。不下载转码，改用平台 `asr_refer_text`，为空就回「没听清，再说一遍」；
- **C2C 的 DTO 缺 ASR 字段**：botgo v0.2.1 的 `dto.MessageAttachment` 在群聊有 `voice_wav_url`/`asr_refer_text`，单聊没有——只能自己解析原始事件。

还有一个产品层的小决定：意图判定（「讲个笑话」「唱个歌」「语音回复」）要显式实现「只发语音、不重复文字」，否则用户会同时收到两条消息。

## 十四、访问控制的两套钥匙：多密钥与单密钥必须同步

一个生成站上线后打不开，浏览器在 `/unlock` 和首页之间来回跳。根因是访问控制改了一半：

v2.11.0 把访问控制从单密钥 `FRONTEND_ACCESS_KEY` 改成多密钥 `FRONTEND_ACCESS_KEYS`，但 `/unlock` 页面还在用旧判断。线上只配了多密钥、没配单密钥，于是未登录访问 `/unlock` 也被当成「需要解锁」再 302 回 `/unlock`，形成循环。

修复后的行为：`/unlock` 未登录返回 200（显示解锁页）、`/` 未登录 302 → `/unlock`、带 `X-Access-Key` 访问首页 200。项目 `AGENTS.md` 里补了一条硬规则：**涉及访问控制/认证的改动，必须分别以「只配多密钥」和「只配单密钥」两种模式各跑一遍**，并且 `/unlock` 内联模板、`public/index.html`、Skill 模板、README/`.env.example` 与 `lib/config.js` 要同步。

另一处反代问题在下载的 Skill 上。站点地址生成成了 `http://`。原因是 Express 在反向代理后读不到 `X-Forwarded-Proto`，线上 `.env` 加 `TRUST_PROXY=1` 后变回 https，这类「代码没错、部署环境缺一个开关」的问题，先看反代头，别急着改代码。

## 十五、第三家 TTS 与 SILK 的教训

这一轮又接了两家语音，把「渠道格式」的账继续算下去。

**Voice Studio（阿里云伶鹊）**：Base URL 只填平台 origin（`https://convai-platform.aliyuncs.com`），适配器确定性映射到 `/v1/tts/synthesize`，带路径的 Base URL 直接拒绝，不做多路径兜底；`Authorization: Bearer`，请求固定 `format=mp3`、`sample_rate=24000`、`volume=50`、`rate=1.0`、`pitch=1.0`；返回的是音频 URL，要立即下载、校验真实 MP3 后再入 MediaStore。

**内置音色列表是个坑**：从 Mimo-TTS 里搬了 31 个「平台系统音色 UUID」，在当前 Voice Studio 账号下全部返回 500（抽查 5 个都失败），而用户给的一个克隆音色 ID 返回 200 并成功合成。结论是平台系统音色按账号/区域不同，不能跨账号复用内置列表。修法是移除内置列表、只保留「平台音色 ID」输入框（系统音色或克隆音色都从控制台复制），音色来源切换时自动隐藏无关输入，而不是留一个无效下拉。

**Mimo-TTS 自己的 UI 也踩过同类**：预置音色/音色克隆/音色设计三个分区混在一起，用户会误以为应用能本地上传克隆。拆成三个分区后明确「克隆在平台控制台完成，应用只填 ID」——克隆 API 有额外授权和样本要求，不该在应用里做。

**SILK 的不兼容**：给 QQ/微信接语音时先上了 SILK（`go-silk` 转码），1.1.1 修 QQ/微信的 SILK 类型，实测发现 go-silk 不兼容 QQ、iLink 直接丢弃 bot 语音，最后彻底删掉 SILK 恢复 MP3 发 1.1.2。教训很直白：有参考实现（dsh-im）就先对照它直接下结论，别在编码格式上反复试错。

配套的工程细节：`format=mp3` + 24kHz 是多家平台的最小公约数；语音时长上限（QQ 60 秒）和格式解析要一起改；自定义 UUID 输入框的受控状态要允许空值，否则退出编辑就弹回默认音色。

## 十六、精确额度：micro-cents 接口与回退

余额监控里「小数点后两位」的额度值，以前是用两个点插值算出来的，本质是伪精确。这轮换成查 OpenCode Console 的精确接口：`GET https://opencode.ai/console/api/go/status`，读 `access.meters.{fiveHour,week,month}` 的 `limitMicroCents`/`usedMicroCents`（微美分，1e-8 美元），月窗口没有 `resetsAt` 时用 `access.endsAt`；接口失效直接返回整数百分比，不再插值。

两个工程点：

- **两套实现要共用一个口径**：Rust 版和 Python legacy 版的窗口语义要对齐（用 `precise_windows` 标记），否则同一个账户在两个客户端显示的小数位不同；
- **接口失效要有明确的降级**：直接给整数百分比，而不是退回旧的插值模型——保留两套口径比没有精确值更糟。

CodeArts 的额度同理：本机 `SDK-HMAC-SHA256` 签名直连 `/snap-manager/v1/statistics/plugin`，解析 `data.metrics[]` 的四个积分桶（total/basic/on_demand/bonus），不依赖代理项目、环境变量或网页登录。

## 十七、上游排队：首字节前识别、保持连接重试与 SSE 保活

给一个官方 CLI 写本地代理，撞到上游「高负载排队」——返回的是排队提示。官方客户端自己会处理，代理不处理就会把「排队」当失败透传，用户看到一句看不懂的英文，重问一遍又排到队尾。

处理分四步：

**在首字节前识别。** 排队消息出现在响应体开头，形如 `high demand`、`position N of the queue`，中文版是「排队」、「第 N 位」。必须在把首字节转发给客户端之前判断，否则客户端已经按正常响应解析了一半。

**保持客户端连接、重试上游。** 不要断开客户端再让它重连；每 5 秒重试一次上游，并复用同一个 `Session-Id` / `Chat-Id` / `x-deveco-task`——换了 ID 等于重新排队。

**SSE 发注释保活。** 流式连接长时间没数据会被中间层断掉，等待期间定期发一行 `: queue-waiting`（SSE 注释行，客户端会忽略内容但知道连接还活着）。

**重试期间不要反复退出会话队列。** 每次重试都调一遍 `exitSessionQueue`，队列位置会被反复释放又申请，整个回合只应在结束时退出一次。

等待上限做成配置（`DEVECO_QUEUE_WAIT_MAX_SEC` 默认 600 秒，`0` 关闭），超时再按正常失败返回。官方客户端的实际做法是「5 秒轮询重试」而不是保持同连接等待——**照着客户端的真实行为抄，别自己发明协议**。

## 十八、模型下架判定与实时速率显示

**模型「下架」后可能仍返回 200。** 排查 GLM-5.3 是否下线时，直接请求 `GLM-5.3-DevEco` 返回的是 200——但响应里的 `model` 字段是 `deepseek-v4.1-flash-1017`，日志也显示实际后端是 DeepSeek。平台做了静默重路由：名字还认，实际换模型。判据不能只看状态码，要看**响应里的 `model` 字段与后端日志**；确认下架后把静态兜底、模型映射、视觉兜底路由一起删掉，不留兼容别名。

**实时速率显示的正确形态**：流式输出期间只有估算值（生成中 token 数 / 已用时间），请求结束时才有准确值（总 token / 总耗时）——两者要分开显示，别用估算值冒充最终值。轮尾再给一行本会话内的平均 TPS。这类数据**只显示当前会话、不持久化**：跨会话的「历史 TPS」没有可比性（模型、网络、上下文长度都不一样），存下来只会变成噪声。

## 十九、多账号控制台：刷新凭证、自动签到与「一个函数名引发的血案」

给一个多账号的 AI 编程插件做网页控制台，加了几件事，也踩到一个很隐蔽的坑。

**刷新凭证要「一次刷全部」，不是逐个刷。** 右上角一个「刷新凭证」按钮遍历所有已保存的 OAuth 账号刷新临时凭证，返回成功/失败数；账号行不再各放一个刷新按钮。签到状态、积分、过期时间随刷新一起重载。

**自动签到要「先查再签」。** 每轮先刷新所有 OAuth 凭证，再查福利中心的今日签到状态，已签到的账号直接跳过、不调领取接口（否则重复领取会报错或丢积分）；AK/SK 账号没有临时凭证，不参与刷新和签到。开关存 `settings.json`（0600），环境变量只作兜底。

**一个函数名引发的血案。** 加「计价倍率」时，模型辅助函数和账号积分函数都被命名为 `creditText`——JS 里后定义的覆盖前定义，于是账号积分渲染拿到的是 `usage` 对象（没有 `credit` 数组），积分直接显示成 `—`。修法是把模型函数改名 `modelCreditText`/`modelCreditTitle`，并加一条「`creditText` 只定义一次」的回归断言。**同一作用域里两个同职责的函数重名，是纯 JS 项目最容易漏的静默覆盖。**

**云服务器「未登录也开机自启」要 `loginctl enable-linger`。** `systemd --user` 服务默认只在用户登录后启动；服务器场景要开 lingering，这属于环境变更，只在 README 说明、不由程序擅自执行。

## 二十、TeleAI 图片与 ASR：文档写的和实际返回的不一样

接 TeleAI 的 Xing-Image2.0 与 Xing-Audio4.0，最大的坑是「文档契约不等于真实响应」。

**图片生成最慢要 89 秒，查询超时从提交起算。** 实测 1 张 1:1 normal 25 秒、4 张 16:9 highres 88.66 秒、1 张 1:1 lowres 42 秒；轮询超时不能用单次请求限时，要按「从提交开始的总耗时」算，默认给 600 秒（可配 60–1800）。返回 `requestId` + `resultUrl`，下载 4 张并发即可。

**ASR 的真实响应没有顶层 `code`。** 提交返回 `output.task_id` + `output.task_status`，查询必须用 `output.task_id` 当 `requestId`，传 `request_id` 会报 `10903 非法数据查询请求`；所以解析要兼容「文档版 `data.status`」与「实际版 `output.task_status`」两套结构。

**只有公网 `file_link` 不够用时就换接口。** 非流式 ASR 要求服务端能访问的 HTTP(S) 地址，本地收到的语音得靠临时签名 URL 暴露；干脆改用「短语音识别」：本地 `ffmpeg` 转 16k/16bit/单声道 PCM，按 60 秒切片 Base64 提交（单次 ≤1 分钟、Base64 ≤4MB），同步返回结果，不再需要公网桥。另一个渠道 MiMo 走 OpenAI 兼容 `/chat/completions`，`input_audio` 用 data URL 传 wav/mp3。

**同一个 Key 在一个站 401 不代表失效。** Agnes 的 `api.agnes-ai.cn` 一直返回 401，换 `apihub.agnes-ai.cn` 同 Key 立刻可用（`size` 支持 1K–4K，`extra_body.response_format` 可切 url/b64_json）。测试 Key 用完别写进配置或日志。

## 二十一、HTTP 200 里的业务错误：压缩超限与错误码归类

用户报 `Compact failed provider=codearts provider_code=ModelArts.81001 ... Failed to process successful response`。日志里 HTTP 层是成功的，问题出在 body：上游返回的是 **HTTP 200 + SSE 业务错误**，`error_code: ModelArts.81001`，`error_msg` 是 `Prompt length exceeds: 1055978 must less than maximum input length 1044480`。代理之前把 200 当成功透传，客户端拿着一个它解析不了的响应报错。

这条链路有两层要拆开看：`ModelArts.81001` 是上游的业务错误码，`Prompt length exceeds` 才是原因——请求 prompt 1,055,978 tokens，超过了模型 `deepseek-v4.1-flash-1017` 的实际上限 1,044,480（目录里写的是 1,048,576，差 4,096）。代理需要检查 body 里的 `error_code`，而不是只看 HTTP 状态。

**错误码要按客户端能识别的类别归一。** 第一版把超限映射成自定义的 `codearts_context_limit`，结果客户端不会触发「缩小压缩提示词后重试」——它的重试逻辑只认 `prompt_too_long` / `context_length_exceeded` 这两个码。改成 `ModelArts.81001` 的超限消息映射为 HTTP 400、`code: prompt_too_long`，消息里带上实际长度、上限和模型上下文。同一类上游错误还要区分语义：`ModelArts.81011` 的 `content filtered` 是内容审核拒绝，归成 `400 codearts_content_filtered`，不重试不切账号；`81001` 超限才是可重试的 `prompt_too_long`。

**流式和非流式是两条路径，都要转。** 流式响应要把业务错误发成独立的 OpenAI `error` SSE 事件；非流式（压缩请求走的是这条）收到 SSE 时转换成标准 Chat Completions JSON，解析不了就返回 `502 codearts_invalid_response`。只改其中一条，另一条还是会让人看到「成功响应解析失败」。

**目录里的上下文长度不等于实际上限。** `deepseek-v4.1-flash-1017` 目录值 1,048,576，真实提示上限 1,044,480；超限判断以报错里给的数字为准，别拿目录值硬算。


## 总结

对接第三方 AI 服务的核心经验：**把"文档契约"当作假设而非事实**，多路径兜底、打印原始响应片段、把模型能力探测做成独立层。同时应用侧自身的并发语义（session、槽位、重试去重）需要显式设计与实测，因为"连通"和"正确"完全是两回事。
