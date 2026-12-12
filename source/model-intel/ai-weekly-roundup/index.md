---
title: AI 大模型一周汇总：12-06 → 12-12
date: 2026-12-12
---

模型发布、平台清单、额度与渠道变化的滚动窗口综述（2026-12-06 → 2026-12-12）。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据窗口：**2026-12-06 → 2026-12-12**（7 天）。抓取时间：**2026-12-12**。
> 数据来源：OpenAI / Anthropic / Google / Meta / 阿里 / 中国电信 / 商汤官方发布页与博客、The Verge、TechCrunch、量子位、OpenCode 官方页与清单 API、CommandCode 官方页与 CLI、OpenRouter 模型与 endpoints API、OpenDesign / Ollama 定价页。
> 口径：模型价格均为**每百万 token 美元价**（除注明人民币者）；折算汇率 **1 USD = 6.7088 CNY**（中国外汇交易中心 2026-12-11 中间价；12-12 非交易日）；涨跌配色**涨 = 红、跌 = 绿**。
> ⚠️ 平台侧数字均为 **2026-12-12 实测**；OpenRouter 渠道价为抓取时刻快照，**不可跨日沿用**。第三方单源消息已标「未证实」。

---

## 一、本周主线：双旗舰落地，平台清单再收缩

本周（12-06 → 12-12）的主线是 **OpenAI GPT-6.3 Astra 与 Anthropic Claude Duet 同日（12-11）落地**，以及 **OpenCode Go 下架两款腾讯模型、CommandCode 与 Zen 接入 Astra**：

1. **OpenAI GPT-6.3 Astra（12-11）**：$8 / $40 / 缓存 $0.40，1.05M 上下文，**首次原生理解音视频**，Codex persistent 模式可连续工作 24 小时以上；ChatGPT 额度提升至 GPT-6.2 Astra 的 **3 倍**。**已进 Zen / CommandCode 网关 / OpenRouter，未进 Go。**
2. **Anthropic Claude Duet 全量开放（12-11）**：底层 Claude Opus 5.5，云端"云电脑 + 远程浏览器"常驻，可在 Duet 内启动并指挥 Claude Code；**额度与 Claude / Claude Code 共用，无单独定价**。
3. **Google 双线**：12-08 发布图像模型 **Nano Banana 3**；12-09 起 **AI Ultra 订阅可在 OpenCode 等 7 个第三方 coding agent 中使用 Gemini 4**（独立额度，试点至 2027-01-09）。
4. **Meta Muse Ember 1.1（12-08/12-09）**：轻量推理模型，1M 上下文，OpenRouter 先行免费端点，**12-09 进入 Go 与 Zen 免费档**；一周内冲上周榜第 3（20.4T）。
5. **Go 清单收缩**：**`hy3` 与 `hy4-preview` 下架**，$30 档仅剩 `qwen3.8-flash`；**`step-5` 额度由 $15 上调至 $60（3x）**；免费档 3 → **4 款**（新增 `muse-ember-1.1-free`）。
6. **免费档整体收缩**：Zen 免费 11 → **10**、OpenRouter 免费 12 → **11**；Go 虽增至 4 款，但 `beam` / `iceman` 带训练条款，`subq` / `muse-ember-1.1` 限地区且为限时。
7. **OpenDesign 促销换挡**：Black Friday 结束，年付折扣统一为 **30%**（Pro 年付 $720 → **$840**、Max $1,200 → **$1,680**）；改为 **Motion Week：DeepSeek V4.1 Flash 1017 全天 off-peak 费率一周**。

> **一句话**：本周是"**双旗舰 + 平台瘦身**"周；采购侧最大变化是 Go 少了腾讯两款中档模型、多了 Step 5 的 $60 档，以及 Astra 只在 Zen / CommandCode / OpenRouter 可得。

## 二、厂商动态

**1. OpenAI——GPT-6.3 Astra（12-11）**
- 定价 **$8 输入 / $40 输出 / $0.40 缓存读**；OpenRouter 另设 **>272K 长上下文档 $16/$60**、`batch` 档 **$4/$20**；上下文 **1,050,000**。
- **首次原生理解音视频**（按帧组处理、token 更省）；Codex / Responses API 新增 **persistent 模式**，可连续工作 **超过 24 小时**。
- ChatGPT / Codex 向 Plus / Pro / Business / Edu / Enterprise 推送，**额度为 GPT-6.2 Astra 的 3 倍**。
- 安全：达到准备框架**网络安全 "critical" 阈值**，生物 / 化学为 high。
- 基准：AA Intelligence Index v5.0.2 **64.0**、Terminal-Bench 4.1 **67.3%**、FrontierCode-AA 2.0 **48.4%**。
- 12-08：Millennium 扩大 OpenAI 模型与专家访问；发布关键漏洞协同响应博文。12-09：与 Moonshot 合作，在 ChatGPT 中引入更早的暴力伤害干预机制。

**2. Anthropic——Claude Duet 全量（12-11）**
- 结束研究预览、取消候补；底层 **Claude Opus 5.5**，覆盖 Pro / Max / Ultra / Team，iOS / Android / Mac / Web。
- 云端"云电脑 + 远程浏览器"持续跑任务，可在 Duet 内启动并指挥 Claude Code；**额度与 Claude / Claude Code 共用**，无单独定价。
- 12-10 更新 8 月风险报告的对齐与 AI R&D 风险评估（非模型发布）。

**3. Google——图像、转录、科研三线**
- **12-08 Nano Banana 3**：原生 1K/2K，可放大至 4K/8K；支持图层拆分、hex 换色、透明背景、SVG 图层导出；落地 Gemini App、Search、Flow、Adobe / Figma / Unreal 与 Gemini API 付费层。OpenRouter 定价 **$1.5 / $7.5** + 图像输出 **$0.03**，上下文 131K。
- **12-09 AI Ultra × 第三方 coding agent**：试点至 **2027-01-09**，覆盖 **Amp、Vercel fx、Hermes Agent、omp、OpenClaw、OpenCode、Pi**；**独立月度额度**，不占用 Antigravity / Gemini App / AI Studio 配额；仅限个人 Ultra（@gmail.com），Pro / 家庭组 / Workspace 不适用。
- **12-10 Gemini Transcribe 1 / Transcribe Live 1**：批量最长 8 小时、词级时间戳、15 分钟内最多 8 说话人；Live 版面向 8kHz 电话流实时转写；已进 Gemini App、YouTube 自动字幕、Chrome、Antigravity。**官方未公布价格。**
- **12-11 AlphaFold Kinome**：预测激酶—底物作用与磷酸化位点，联合 EMBL-EBI 向非商业科研免费开放 6 物种 **1.5 亿+ 条预测**。

**4. Meta——Muse Ember 1.1 与硬件**
- **12-08 Muse Ember 1.1**：轻量执行模型，**1M 上下文**，$0.07 输入 / $0.35 输出 / $0.002 缓存读（**第三方 DataLearner 口径，Meta 官网未复核**）；OpenRouter 同日上 `:free` 免费端点，**12-09 进入 Go / Zen**。
- **12-10 Muse Charm 设备评测解禁**：$299、2 英寸 OLED、前后摄、Verizon 免费一年蜂窝，围绕 Meta Muse agent；上市日期未披露。

**5. 国内厂商——低价与开源**
- **12-07 中国电信星辰 Xing4.1-Preview**：285B MoE（激活 17B）、1M 上下文、主攻打码与长程 Agent，开放权重 + API；12-15 前可领 **10 亿 token** 免费体验。
- **12-08 阿里 HappyWan**：千问创作首发，单次最长 45 秒、最多 70 个全模态参考、支持按时间戳改人物 / 台词 / 语言；首次生成限时免费，定价未公布。
- **12-09 昆仑万维 SkyAudio**（全音频一体化）、秘塔 AI 视频降价至 **1 分钱/秒**；信通院评测前十中仅 **MiniMax M4** 为国产。
- **12-11 商汤 SenseNova Realita**：开源实时数字人视频模型，24fps、动作指令最快 0.7 秒更新、连续生成 24 小时以上；API **Lite ¥59/小时、Pro ¥99/小时**。
- **12-11 MiniMax MIM 分级开放**：仅面向受信任科研机构 / 企业，覆盖密码学、数学、芯片设计、网络、AI；参数与收费未披露。
- **12-12 Qwen-SVG**：SVG / 多模态生成向，社区热度高；无官方定价页。

**6. 算力、监管与安全**
- **12-09 NVIDIA 将黄仁勋年薪降至 1 美元**，停发奖金与新股票激励（TechCrunch）。
- **12-10 黄仁勋就芯片流向在国会作证**，遭议员质疑；**Nscale 的 Anthropic 数据中心项目因 Nvidia 紧缩被搁置**。
- **12-11 美国监管双线**：参议员 Warren 拟推动新 AI 监管机构、安全强制要求、**禁止自改进模型**、对高管追究民刑事责任；**TRACE Act 提案**要求 Hugging Face、GitHub 等对特定开源模型上传 / 下载者做 **KYC 式实名登记**，平台违规每次最高罚 5 万美元——**仍是提案、未生效**。
- **12-11 Google SynthID Detector 开始校验 C2PA 元数据**。

> ⚠️ **未证实**：OpenAI 解散数学团队（量子位单源）；「GPT-6.3 / Sonnet 5.6 偷跑」（12-08 传闻）。**不计入结论。**

## 三、四平台清单（2026-12-12 实测）

| 平台 | 当前规模 | 本周变化 |
|---|---|---|
| **OpenCode Go** | **37 ID** = 31 文本（27 付费 + 4 免费）+ 3 decision + 3 embedding | **新增 `muse-ember-1.1-free`（12-09）**；**下架 `hy3`、`hy4-preview`**；**`step-5` 额度 $15 → $60**；免费档 3 → 4 |
| **OpenCode Zen** | **118 款** = 10 `-free` + Big Pickle + 107 付费 | **新增 `gpt-6.3-astra`、`gemini-nano-banana-3`、`muse-ember-1.1-free`、`flint-v1.1-free`**；免费档 11 → 10（`seaglass-alpha-free`、`tinsel-alpha-free` 退出） |
| **CommandCode** | **网关 116 / CLI 1.96.0 目录 112**（**分叉 6 款**）；页头 **GOAT 86 / All plans 118 / Deals 7 / Free 6** | 网关新增 `gpt-6.3-astra`、`meta/muse-ember-1.1`（+`:free`）、`stealth/crux-alpha:free`、`stealth/glyph-cluster:free`、`subquadratic/subq-savant-1.4:free`；**`tinsel-alpha:free` 退出网关、仅留 CLI**；Deals 小节实列 **12 条** |
| **OpenRouter** | **466 款**（`:free` 11 / `:batch` 88 / `~` 别名 26） | 新增 `gpt-6.3-astra`（+batch）、`gemini-nano-banana-3`、`muse-ember-1.1:free`；**`tencent/hy3`、`tencent/hy4-preview` 已无 endpoints**；`qwen/qwen3.8-max` 标准 slug 下架（保留 0902 / prime） |

**Go 额度现状（关键数）**：

| 模型 | 月额度 | Plus | 5h 请求 | 备注 |
|---|---:|---:|---:|---|
| `glm-5.3` | **$200** | $400（2x） | 2,640 | 20.0x，全目录第一 |
| `deepseek-v4.1-flash` | **$100** | $200（2x） | 43,300 | 10.0x |
| `hy4-flash` | **$100** | $200（2x） | **60,700** | 10.0x，请求量天花板 |
| `kimi-k3.1-pro` | $60 | $120（2x） | 588 | 6.0x |
| **`step-5`** | **$60** | **$180（3x）** | **1,700** | **原 $15 档；额度 4 倍** |
| `glm-5.4` | $15 | $60（4x） | 198 | 1.5x，新旗舰 |
| `minimax-m4` | $15 | $60（4x） | 790 | 1.5x |
| `gemini-4-argon` | $15 | $60（4x） | 142 | 1.5x |

> ⚠️ **Go 免费层为 4 款**：`beam-contributor`（训练换免费、限地区、30 天留存）、`iceman-contributor-free`（训练、Not ZDR）、`subq-savant-1.4-free`（不训练、Not ZDR、4.19M、限地区）、`muse-ember-1.1-free`（不训练、Not ZDR、1M / 270K、限地区）。**前两者带训练条款，敏感项目不要用。**
> ⚠️ **`hy3` / `hy4-preview` 下架后**，腾讯系只剩 `hy4`（$60）与 `hy4-flash`（$100）；需要 Hy4 Preview 只能去 GOAT（$20）。

## 四、调用量榜（OpenCode Data，已更新 12月12日 UTC 13:23 / GMT+8 21:23）

- **周榜**：`deepseek-v4.1-flash` **198.9T（-2%）**；**`subq-savant-1.4` 25.1T 第 2（新）**；**`muse-ember-1.1` 20.4T 第 3（新）**；`hy4-flash` 9.1T（-69%）；`seaglass-alpha` 6.0T（-1%）；`muse-spark-1.3-contributor` 3.7T；`glm-5.3-flash` 3.4T；`iceman` 3.1T（+21%）；`mimo-v2.6-flash` 3.1T；`glm-5.3` 1.7T。
- **日榜（DEC 12）**：`deepseek-v4.1-flash` **29.9T（-7%）**、**`muse-ember-1.1` 6.9T（+19%）第 2**、`subq-savant-1.4` 4.1T 第 3、`hy4-flash` 1.2T。
- **作者份额（DEC 7–12 周）**：**DeepSeek 69.0%**、**Meta 9.4%**、Tencent 3.2%、Zhipu 1.8%、Xiaomi 1.2%、NVIDIA 0.8%、MiniMax 0.3%、Reflection 0.3%、Other 14.0%。**日份额（DEC 12）**：DeepSeek 62.8%、Meta 16.6%、**Subquadratic 10.9%**、Tencent 2.7%。
- **国家份额（前 5）**：中国 **21.2%（408.9T）**、美国 11.0%（211.9T）、印度 4.4%（84.5T）、德国 4.1%（78.8T）、巴西 4.1%（78.2T）。
- **缓存比例**：`deepseek-v4.1-flash` 行 **96.9%**（已缓存 191.7T / 未缓存 6.2T）；全表最高 `seaglass-alpha` 98.2%、`muse-ember-1.1` 97.8%。
- **解读**：DeepSeek 仍以 198.9T / 69.0% 绝对领先；**SubQ 与 Muse Ember 1.1 一周内占据周榜第 2 / 第 3**，Meta 日份额升至 16.6%；`hy4-flash` 免费档退出后继续回落至 9.1T。

## 五、OpenRouter 渠道格局（12-12 endpoints 实测）

| 模型 | 渠道数 | 最低输入 | 最低输出 | 最低缓存读 |
| :--- | :--: | :--- | :--- | :--- |
| deepseek/deepseek-v4.1-flash | **36** | **$0.02**（Relace turbo） | **$0.20**（Relace fp4） | **$0.002**（CoreWeave） |
| deepseek/deepseek-v4-pro | 10 | **$0.20787**（Baidu，disc 0.877） | **$0.41574**（Baidu） | **$0.01722**（Baidu） |
| z-ai/glm-5.3 | **50** | **$0.0697**（Wafer） | **$1.10**（Fireworks） | **$0.03**（Pearl Research） |
| z-ai/glm-5.4 | 12 | $1.20（PrimeIntellect） | $4.00（PrimeIntellect） | $0.14（Mistral） |
| z-ai/glm-5.3-flash | **44** | **$0.0356**（Relace） | **$0.0784**（Relace） | $0.0075（Fireworks） |
| moonshotai/kimi-k3 | 29 | **$0.153**（Wafer） | **$3.50**（Relace） | $0.107（InferenceNet） |
| moonshotai/kimi-k3.1-pro | **39** | **$0.2403**（Relace） | **$5.00**（Fireworks） | $0.10（Fireworks） |
| minimax/minimax-m4 | 1 | $0.80（MiniMax） | $3.10 | $0.05 |
| minimax/minimax-m3.1-flash | 12 | **$0.13125**（Venice，disc 0.3） | **$0.30**（Doubleword） | $0.013125（Venice） |
| xiaomi/mimo-v2.6-flash | 5 | **$0.14**（Venice） | **$0.27**（Makora） | $0.0028（Venice） |
| qwen/qwen3.8-flash | 3 | $0.15（Alibaba） | $0.47 | $0.016 |
| qwen/qwen4-max | 2 | **$1.425**（Alibaba，disc 0.05） | **$4.275** | $0.07125 |
| qwen/qwen4-35b-a3b | **14** | **$0.024**（Darkbloom） | **$0.144**（Darkbloom） | **$0.0012**（Darkbloom） |
| tencent/hy4 | 3 | **$0.417**（Tencent，disc 0.50） | **$1.2505** | $0.021 |
| tencent/hy4-flash | 5 | **$0.035**（Fireworks） | **$0.1405**（Fireworks） | $0.0015（Fireworks） |
| stepfun/step-5 | 2 | $1.00（Together） | $2.70 | $0.10 |
| amazon/ergo-1.0 | **15** | **$0.765**（Chutes，disc 0.1） | **$2.20**（Doubleword） | $0.0256（Chutes） |

- **DeepSeek V4.1 Flash 输入最低降至 $0.02（Relace turbo）**，输出 $0.20；V4 Pro 三项均为 Baidu 折后价（disc **0.877**），输入 / 输出 / 缓存分别 **-69.0% / -79.3% / -23.0%** 于官方。
- **GLM-5.3 渠道扩至 50 家**，输出最低 **$1.10**（Fireworks）；**GLM-5.4 仍无套利空间**（输入 $1.20 ≈ 官方）。
- **Kimi 输出端继续下探**：K3 最低 **$3.50**（Relace）、K3.1 Pro 最低 **$5.00**（Fireworks）。
- **`hy4-preview` 与 `hy3` 已无 endpoints**；`tencent/hy4-flash` 由 Fireworks 承接最低位 **$0.035/$0.1405**。

## 六、订阅平台：OpenDesign / Ollama

**OpenDesign（open-design.ai/pricing，12-12）**
- 档位与月额度未变：**Go $10 / Plus $20 / Pro $100 / Max $200**；月总额度 **$220 / $310 / $780 / $1,410**。
- **Black Friday 结束，促销换挡为 Motion Week**：四档年付统一 **30% off**（Go $84 / Plus $168 / Pro **$840** / Max **$1,680**），次年恢复标准年价（$120 / $240 / $1,200 / $2,400）；四档月付首月 20% off。
- **Coding Plan 15 款**：新增 **Hunyuan 4 Flash**（3,920 次/7 天、$60 档），与 Hy4 Preview 分列；含 MiniMax M4（15,000 次/7 天、$60）、GPT-6 Luna、Claude Haiku 5.5、DeepSeek V4.1 Flash / Eco / V4 Flash / V4 Pro、MiniMax M3.1 Flash、GLM-5.3 Flash、Kimi K2.7 Code、MiMo V2.6 Flash / Pro、DeepSeek V4 Flash Vision Exp。
- **Top Models 21 款**：含 GPT-6.2 Astra / Sol、Claude Fable 5.2 / 5.1 / Opus 5.5 / Sonnet 5.5、Gemini 4 系、Kimi K3 / K3.1 Pro、Grok 4.7、Muse Ember / Spark 1.3 / Wonder、GLM-5.3 Flash-X；**Go 档 $0**。多模态 17 款（新增 HappyWan，**Magi-2 已不在当前列表**）。
- **Motion Week 促销**：DeepSeek V4.1 Flash 1017 按官方 API 全天 off-peak 价计费一周；Go / Plus / Pro / Max 的 off-peak 等值用量分别为 **$60 / $80 / $180 / $300 / 周**，**不是额外额度**。

**Ollama（ollama.com/pricing，12-12）**
- 档位与价格未变：**Pro $20 含 $60/月**、**Max $100 含 $300**、**Team $500 含 $1,000 共享**；**无 5h / 周窗口**；年付 $200（$16.67/月）。
- **逐模型价格表 28 行（26 款 + 2 条 Off-Peak）**：`minimax-m3` 仍为 $0.60/$2.40/$0.12（官方价约 1.9 倍）；DeepSeek 系保留 Peak / Off-Peak 双档。

## 七、下周关注（P0 → P2）

- **P0｜GPT-6.3 Astra 的 Go 侧缺位**：当前只在 Zen / CommandCode / OpenRouter 可得；若 Go 后续上架，$8/$40 的定价将直接改变 $15 档格局，需逐日 diff。
- **P0｜Muse Ember 1.1 免费窗口**：OpenRouter 免费端点与 Go 免费档均为限时（GOAT 页标「至 12-15」）；到期后 `muse-ember-1.1-free` 可能转付费或下架。
- **P0｜SubQ Savant 1.4 的持续性**：周榜第 2（25.1T）但免费档限地区；GOAT 的 `subq-savant-1.4:free` 仅到 **12-13 00:00 UTC**。
- **P1｜Step 5 的 $60 档是否稳定**：Go 从 $15 提到 $60（4 倍），5h 请求 426 → 1,700；若回调将影响 `step-5` 作为主力开发模型的性价比。
- **P1｜Claude Duet 与 Go 的关系**：Duet 额度与 Claude / Claude Code 共用，不含 OpenCode Go；若后续支持 API 或第三方 agent，需重算 $20 档对比。
- **P1｜Google AI Ultra × OpenCode 试点（至 2027-01-09）**：独立额度、仅个人 Ultra；若正式化，将成为 Go 的直接替代路径。
- **P2｜TRACE Act 与开源模型实名**：仍是提案；若推进，将影响 Hugging Face / GitHub 的模型分发与企业合规。
- **P2｜OpenDesign 年付折扣回落**：Pro / Max 年付从 40% / 50% 降至 30%，续费按标准年价，采购须按续费价算。

---

> 引用须署名对应来源；OpenCode 榜单数据须注明 **OpenCode Data（opencode.ai/data）** 与页面更新时间 **2026-12-12 UTC 13:23（GMT+8 21:23）**。
