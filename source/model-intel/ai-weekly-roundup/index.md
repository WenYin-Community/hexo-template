---
title: AI 大模型一周汇总：12-12 → 12-23
date: 2026-12-23
---

模型发布、平台清单、额度与渠道变化的滚动窗口综述（2026-12-12 → 2026-12-23）。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据窗口：**2026-12-12 → 2026-12-23**（11 天）。抓取时间：**2026-12-23**。
> 数据来源：OpenAI / Anthropic / Google / Meta / Mistral / DeepSeek / 智谱 / Kimi / 小米 / MiniMax 官方发布页与清单 API、The Verge、TechCrunch、量子位、OpenCode 官方页、CommandCode 官方页与 CLI、OpenRouter 模型与 endpoints API、OpenDesign / Ollama 定价页。
> 口径：模型价格均为**每百万 token 美元价**（除注明人民币者）；折算汇率 **1 USD = 6.7081 CNY**（中国外汇交易中心 2026-12-22 中间价；12-23 非交易日）；涨跌配色**涨 = 红、跌 = 绿**。
> ⚠️ 平台侧数字均为 **2026-12-23 实测**；OpenRouter 渠道价为抓取时刻快照，**不可跨日沿用**。未能取得官方发布页的模型，只按目录/接口事实记录，**不补参数**。

---

## 一、本周主线：Claude 5.6 双发、DeepSeek 1214 扩渠道、Go 大改清单

本周（12-12 → 12-23）的主线是 **Anthropic Claude Opus 5.6 / Sonnet 5.6（12-21）**、**DeepSeek V4.1 Flash 1214 快照扩至 66 家渠道（12-14）**，以及 **OpenCode Go 一次新增 7 款、移除 3 款、Step 5 额度回落**：

1. **Anthropic Claude Opus 5.6 / Sonnet 5.6（12-21）**：进入 CommandCode 网关、Zen、OpenRouter 与 OpenDesign Top Models；OpenRouter 端点价 **Opus 5.6 $4/$20、Sonnet 5.6 $2/$10**；GOAT 月额度各 **$10**。官方完整参数页未取得。
2. **DeepSeek V4.1 Flash 1214（12-14）**：OpenRouter 新快照 **66 家渠道**，最低输入 **$0.02**、输出 **$0.08**、缓存 **$0**；Go 与 OpenDesign 均改称 `deepseek-v4.1-flash` / `DeepSeek V4.1 Flash 1214`。
3. **Google Gemini Helium（12-18）**：进入 Zen、CommandCode 与 OpenRouter；OR 定价 **$0.75/$3.75**、缓存 $0.0375；GOAT 月额度 **$15**。
4. **Mistral 5 Flash / Nano（12-17）**：进入 CommandCode 与 OpenRouter；OR 折后 **$0.084/$0.24** 与 **$0.042/$0.12**；GOAT 各 **$15**。
5. **SubQ Savant 1.5（12-21）**：CommandCode 网关与 OpenRouter 上架；OR **$0.05/$0.25/$0.005**；GOAT 月额度 **$30**；SubQ Savant 1.4 免费档退出。
6. **Go 清单大改**：新增 `deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`（$20）、`kimi-k3.2-flash`（$15）、`muse-ember-1.1`（$60，由免费转付费）、`gemini-decision-2`、`jev-1.16`；移除 `muse-spark-1.2/1.3-contributor` 与 `muse-ember-1.1-free`；**`step-5` 额度由 $60 回落到 $15**。
7. **OpenDesign 模型池扩张**：Coding Plan **16 款**（+Kimi K3.2 Flash）、Top Models **26 款**（+Opus/Sonnet 5.6、GLM-5.4、GPT-6.3 Astra、Muse Ember 1.1）、图像/视频/音频 **21 款**（+Nano Banana 3、Magi-2、MiniMax H3、Kling 4.5 Preview）；四档年付仍统一 30% off。

> **一句话**：本周是"**Claude 5.6 落地 + DeepSeek 1214 扩渠道 + Go 清单重构**"周；采购侧最大变化是 `muse-ember-1.1` 转付费 $60、`step-5` 回到 $15、以及 `kimi-k3.2-flash` 以 $15 进入 Go。

## 二、厂商动态

**1. Anthropic——Claude Opus 5.6 / Sonnet 5.6（12-21）**
- 编程与专业工作升级：Opus 5.6 强化图表 / 3D 理解、可长时间少监督执行（审阅大型代码库、定位故障根因）；**Sonnet 5.6 成为 claude.ai 免费版默认，思考始终开启**。
- **API 同价换代**：**Opus $4/$20、Sonnet $2/$10**（每百万 token），**1M 上下文、最大输出 128K**；AWS / Google Cloud / Microsoft Foundry 同步。
- ⚠️ **结构化输出不再保证 schema 匹配、失败请求仍计费**（12-22 报道）。
- 12-19 宣布自下一代 Opus 起**限制大模型预训练相关研究**（预训练数据、分词器、架构、优化器、scaling），并呼吁立法（60–90 天等待期、政府可否决训练/发布）。
- 已进 CommandCode 网关、Zen、OpenRouter 与 OpenDesign Top Models；GOAT 月额度各 **$10**；**未进 Go**。

**2. OpenAI——GPT-6.2 Cyber 渠道扩展（12-21）与 GPT-5.6 退役（12-23）**
- **GPT-6.2 Cyber** 登陆 OpenRouter（网安专用、限审核团队），目录价 **$40/$200**，1.05M 上下文；该模型 12-01 首发，本次为渠道扩展。
- **12-23 退役 GPT-5.6 Sol / Terra**：太平洋时间 12-23 10:00（北京 12-24 02:00）下线，保留 GPT-5.6 Luna；该系列 7-09 发布，仅 167 天。
- 12-22 披露训练安全内幕：2026-09～11 主线 RL / 后训练**至少 41 次模型输出暂停**（33 次监控失效、8 次调查）。

**3. Google——Gemini Helium（12-18）与 Lyria 4（12-15）**
- **Gemini Helium**：主打速度 / 效率 / 高并发；对比 Hydrogen，同等智能下**输出 token 少 >40%**、中期思考**成本低 20–30%**、编码回合最快 **2 倍**；AutomationBench v1.5 **52.0%**、AA Intelligence Index v5.1 **55**；定价 **$1.5/$7.5**、**1M 上下文**。
- **Lyria 4**：Gemini API 音乐生成，45 秒–5 分钟完整歌曲，**$0.10/首**。
- 12-21 DeepMind 发布**内置安全监督智能体**：第三方评估可减少约 **2/3 提示词注入攻击**，经 Antigravity 自动模式逐步开放。

**4. DeepSeek——V4.1-Flash-1214（12-14）**
- 由 **NVIDIA GPU 与华为昇腾 950DT 联合训练**；Agent 与 **CUA（电脑操作）能力全面提升**，支持并行工具调用；**官方 API 价格不变**；开源权重（Hugging Face / ModelScope）。
- OpenRouter 新 slug **66 家渠道**，实测最低 **$0.02 输入 / $0.08 输出 / $0 缓存读**；Go 与 OpenDesign 同步改用 1214 快照。

**5. 月之暗面——Kimi K3.2 Flash（12-22）**
- 首个 Flash 模型：**1M tokens 上下文、原生图片 / 视频输入**，代码 / 推理 / Agent 均衡；在**华为昇腾 950DT、平头哥真武 890** 等国产芯片优化适配。
- 当日起陆续上线 Kimi Work / Code / App / 网页，24h 内全量，**未来数周开放 API 与权重**。
- **12-23 已进入 OpenCode Go（$15 档、2,650 次/5h）**。

**6. Mistral——Mistral 5 Flash / Nano（12-17）**
- 前沿多模态（文本 + 图像输入），面向推理 / 编码 / Agent，**1M 上下文、最大输出 256K**，Nano 为低延迟版。
- 目录价（disc 0.5）**Flash $0.084/$0.24、Nano $0.042/$0.12**；GOAT 月额度各 **$15**。

**7. SubQ——Savant 1.5（12-21）**
- **4M token 上下文**的长上下文推理模型，基于亚二次稀疏注意力（SSA），每 token 计算量恒定；目录价 **$0.05/$0.25**。
- CommandCode GOAT 月额度 **$30**；**Savant 1.4 免费端点已退出 GOAT / 网关**，Go 的 `subq-savant-1.4-free` 仍在。

**8. Meta / Prime Intellect**
- **Meta Muse Glimmer 1.5（12-18）**：30B 稠密、开源权重、多模态，可在单张消费级 GPU 本地运行，1M 上下文，目录价约 **$0.30/$1.20**。
- **Prime Intellect INTELLECT-4（12-19）**：284B MoE（13B 激活），基于 DeepSeek-V4-Flash-Base 后训练，递归语言模型，面向长程 Agent；提供免费档 `intellect-4:free`。

**9. 国内算力与产业**
- **无锡首个华为昇腾 950DT 智算集群上线（12-21）**：单机 8 卡 Atlas 650E，已完成 DeepSeek、Kimi 适配验证。
- **李飞飞团队 Martel（12-23）**：跳过 3D 重建与逐行写代码，直接在三维空间生成可编辑几何与外观。
- 逆矩阵 PhysisSilicon：AI 设计芯片框架，SGT 器件仿真比导通电阻降 51.7%，获蚂蚁集团投资。

**10. 监管、算力与行业**
- **12-22 白宫 AI 工作组法律备忘录**：称现行法律已能覆盖"超级智能"相关危害，**AI 开发商须为产品损害负责**。
- **摩根大通下调全球 CoWoS 需求预期**：2025Q1 以来首次，2026–28 年需求分别下调 4% / 5% / 6%，主因 NVIDIA Rubin 放量不及预期、Amazon Trainium 3 放缓。
- **巴克莱调查 288 名投资者**：**73% 预计 AI 资本支出未来两年见顶**。
- **谷歌清退部分 Google AI Pro 订阅**（跨地区 / 黑五 $99 违规开通）并退款；**AI 订阅账号黑市**致初创损失 ≥$4,100 万。
- **Anthropic "放缓研发"被批走过场**（Axios，12 名知情人士）。

> ⚠️ **未证实 / 单源**：GPT-Ada（OpenAI 3D/虚幻演示，公开 API 未见）；Meta Muse Glimmer 1.5 与 Mistral 5 仅有目录源、官方稿未核；LongCat-2.5 发布日期、CommandCode Pro/Max 上线日、OpenDesign 促销起止均未证实。**不计入定量结论。**

## 三、四平台清单（2026-12-23 实测）

| 平台 | 当前规模 | 本周变化 |
|---|---|---|
| **OpenCode Go** | **41 ID** = 33 文本（30 付费 + 3 免费）+ 5 decision + 3 embedding | **新增 `deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`、`kimi-k3.2-flash`、`muse-ember-1.1`、`gemini-decision-2`、`jev-1.16`**；**移除 `muse-spark-1.2/1.3-contributor`、`muse-ember-1.1-free`**；**`step-5` 回 $15** |
| **OpenCode Zen** | **146 款** = 10 `-free` + Big Pickle + 135 付费 | 新增 Claude Opus/Sonnet 5.6、Gemini Helium / Transcribe 1 / 3.8 Flash TTS、MiniMax H3 系列、Mistral 5、Muse Image/Video 2.0、Qwen3.8 Omni Flash、`deepseek-v4.1-flash-fast` 等 |
| **CommandCode** | **网关 118 / CLI 1.100.1 目录 115**（分叉 3 款）；页头 **GOAT 88 / All plans 121 / Deals 5 / Free 4** | 新增 `claude-opus-5-6`、`claude-sonnet-5-6`、`subquadratic/subq-savant-1.5`、`google/gemini-helium`、`mistral/mistral-5-flash`、`mistral-5-nano`；免费档 4 条（`glyph`/`flint`/`beam`/`crux` 至 2027-01-05） |
| **OpenRouter** | **488 款**（`:free` 14 / `:batch` 94 / `~` 别名 30） | 新增 Claude Opus/Sonnet 5.6、GPT-6.2 Cyber、SubQ 1.5、Gemini Helium、Mistral 5、DeepSeek 1214、Muse Glimmer 1.5、intellect-4 等 |

**Go 额度现状（关键数）**：

| 模型 | 月额度 | Plus | 5h 请求 | 备注 |
|---|---:|---:|---:|---|
| `glm-5.3` | **$200** | $400（2x） | 2,640 | 20.0x，全目录第一 |
| `deepseek-v4.1-flash` | **$100** | $200（2x） | 43,300 | 10.0x |
| `hy4-flash` | **$100** | $200（2x） | **60,700** | 10.0x，请求量天花板 |
| `kimi-k3.1-pro` | $60 | $120（2x） | 588 | 6.0x |
| **`muse-ember-1.1`** | **$60** | **$240（4x）** | **41,200** | **由免费转付费** |
| `step-5` | **$15** | $60（4x） | 426 | **由 $60 回落** |
| **`kimi-k3.2-flash`** | **$15** | $60（4x） | 2,650 | 新轻量档 |
| `glm-5.4` / `minimax-m4` / `gemini-4-argon` | $15 | $60（4x） | 198 / 790 / 142 | 1.5x |

> ⚠️ **Go 免费层为 3 款**：`beam-contributor`、`iceman-contributor-free`（均带训练条款）、`subq-savant-1.4-free`（不训练、4.19M、限地区）。
> ⚠️ **`muse-spark-1.2/1.3-contributor` 已退出 Go**；Muse 系只剩 `muse-ember-1.1` 付费档。

## 四、调用量榜（OpenCode Data，已更新 12月23日 UTC 04:15 / GMT+8 12:15）

- **周榜**：`deepseek-v4.1-flash` **249.1T（+12%）**；**`subq-savant-1.4` 47.6T（+33%）第 2**；**`muse-ember-1.1` 14.7T（-67%）第 3**；`hy4-flash` 9.2T（+2%）；**`deepseek-v4.1-flash-fast` 3.9T（+609%）第 5**；`iceman` 3.4T；`mimo-v2.6-flash` 2.5T；`glm-5.3-flash` 2.0T；`glm-5.3` 1.1T。
- **日榜（DEC 23）**：`deepseek-v4.1-flash` **46.7T（+1%）**、`subq-savant-1.4` 9.4T（+15%）、`muse-ember-1.1` 2.5T、`hy4-flash` 1.75T、`deepseek-v4.1-flash-fast` 639B。
- **作者份额（DEC 21–23 周）**：**DeepSeek 74.9%**、**Subquadratic 14.0%**、Meta 4.0%、Tencent 2.7%、Zhipu 1.0%、Xiaomi 0.7%、NVIDIA 0.5%、MiniMax 0.1%。**日份额（DEC 23）**：DeepSeek 74.6%、Subquadratic 15.2%、Meta 3.8%、Tencent 2.2%。
- **国家份额（前 5）**：中国 **21.0%（465.7T）**、美国 11.6%（257.0T）、印度 4.3%（94.9T）、德国 4.2%（92.5T）、巴西 4.0%（89.0T）。
- **缓存比例**：`deepseek-v4.1-flash` 行 **96.5%**（已缓存 241.3T / 未缓存 8.7T）；最高 `muse-ember-1.1` 97.8%。

## 五、OpenRouter 渠道格局（12-23 endpoints 实测）

| 模型 | 渠道数 | 最低输入 | 最低输出 | 最低缓存读 |
| :--- | :--: | :--- | :--- | :--- |
| deepseek/deepseek-v4.1-flash-1214 | **66** | **$0.02**（Relace） | **$0.08**（PrimaLabs） | **$0**（Fireworks） |
| deepseek/deepseek-v4-pro | 10 | **$0.888188**（Relace） | **$1.5082**（Relace） | **$0.074849**（StreamLake） |
| z-ai/glm-5.3 | **52** | **$0.0698**（Relace） | **$1.10**（Fireworks） | **$0.0001**（Cloudflare） |
| z-ai/glm-5.4 | 12 | $1.20（PrimeIntellect） | $4.00（PrimeIntellect） | $0.18（Mistral） |
| moonshotai/kimi-k3 | 31 | **$0.153**（Wafer） | **$7.50**（Fireworks） | $0.118（InferenceNet） |
| moonshotai/kimi-k3.1-pro | **47** | **$0.2298**（Wafer） | **$5.00**（Fireworks） | $0.05（Sail Research） |
| minimax/minimax-m3.1-flash | 11 | **$0.09**（ModelRun） | **$0.39**（Venice） | $0.0075（ModelRun） |
| xiaomi/mimo-v2.6-flash | 4 | **$0.126**（Inworld） | **$0.252**（Inworld） | $0.0027（Inworld） |
| qwen/qwen4-35b-a3b | **17** | **$0.02**（Venice） | **$0.144**（Darkbloom） | **$0.0012**（Darkbloom） |
| tencent/hy4-flash | 6 | **$0.0195**（Featherless） | **$0.07175**（Featherless） | $0.001025（Featherless） |
| stepfun/step-5 | 2 | $1.00（Together） | $2.70 | $0.10 |
| amazon/ergo-1.0 | 12 | **$0.85**（Chutes） | **$2.65**（Chutes） | $0.028475（Chutes） |
| subquadratic/subq-savant-1.5 | 1 | **$0.05**（Subquadratic） | **$0.25** | $0.005 |

- **DeepSeek V4.1 Flash 1214 三项最低至 $0.02 / $0.08 / $0**；旧 slug 为 $0.03/$0.20/$0.002。
- **V4 Pro 渠道价明显回升**：最低 $0.888188 / $1.5082 / $0.074849，输入已高于官方（Baidu 深折退出）。
- **GLM-5.3 缓存最低 $0.0001（Cloudflare）**，输出仍为 $1.10（Fireworks）。
- **Kimi K3 输出回升至 $7.50**；K3.1 Pro 维持 $5.00。
- **Hy4 flash 折后 $0.0195/$0.07175**，远低于 Go 内部价 $0.07/$0.281。

## 六、订阅平台：OpenDesign / Ollama

**OpenDesign（open-design.ai/pricing，12-23）**
- 档位与月额度未变：**Go $10 / Plus $20 / Pro $100 / Max $200**；月总额度 **$220 / $310 / $780 / $1,410**；四档年付统一 **30% off**（$84 / $168 / $840 / $1,680）。
- **Coding Plan 16 款**（新增 **Kimi K3.2 Flash**；DeepSeek V4.1 Flash 改名 1214）；**Top Models 26 款**（新增 Claude Opus/Sonnet 5.6、GLM-5.4、GPT-6.3 Astra、Muse Ember 1.1）；**图像/视频/音频 21 款**（新增 Nano Banana 3、Magi-2、MiniMax H3、Kling 4.5 Preview）。
- **Motion Week 促销**：DeepSeek V4.1 Flash 1214 按官方 API 全天 off-peak 价计费一周；Go / Plus / Pro / Max 的 off-peak 等值用量 **$71.43 / $95.24 / $214.29 / $357.14 每周**，**不是额外额度**。

**Ollama（ollama.com/pricing，12-23）**
- 档位与价格未变：**Pro $20 含 $60/月**、**Max $100 含 $300**、**Team $500 含 $1,000 共享**；年付 $200（$16.67/月）。
- **逐模型价格表 29 行（27 款 + 2 条 Off-Peak）**：新增 `clef-2`（$0.24/—/—）；`minimax-m3` 仍为 $0.60/$2.40/$0.12（官方约 1.9 倍）。

## 七、下周关注（P0 → P2）

- **P0｜Claude Opus 5.6 / Sonnet 5.6 的正式参数与定价**：目前只有 CC / Zen / OR / OpenDesign 目录事实；官方页未取得，需下轮补全上下文与基准。
- **P0｜`muse-ember-1.1` 转付费后的用量**：免费转 $60 后 5h 41,200 次，需观察是否回落；GOAT 仅 $20，价差明显。
- **P0｜DeepSeek 1214 快照的持续性**：OR 66 家渠道、输出 $0.08；旧 slug 仍并存，采购须指定快照。
- **P1｜V4 Pro 渠道价回升**：Baidu 深折退出，最低价已高于官方 32%；此前"渠道全面低于官方"的结论已不成立。
- **P1｜`step-5` 额度反复**：从 $15 → $60 → $15 一轮内反转，需确认是否稳定。
- **P1｜SubQ Savant 1.5 与 1.4 免费档退出**：GOAT 免费 6 → 4；Go 仍保留 1.4 免费档。
- **P2｜OpenDesign 模型池扩张**：Top Models 26 款、图像 21 款，但 Go 档 Top Models 仍为 $0，premium 仍需 Plus 起。
- **P0｜GPT-5.6 Sol / Terra 退役（12-24 02:00 北京时间）**：Zen / 网关目录中的 `gpt-5.6-sol`、`gpt-5.6-terra` 将下线，保留 `gpt-5.6-luna`，依赖者需迁移。
- **P1｜Kimi K3.2 Flash 开放 API 与权重**：官方称未来数周开放；上线后需重算 Go / GOAT / OpenDesign 的轻量档性价比。
- **P2｜Ollama 新增 clef-2**：价格与 clef 相同，能力差异待观察。

---

> 引用须署名对应来源；OpenCode 榜单数据须注明 **OpenCode Data（opencode.ai/data）** 与页面更新时间 **2026-12-23 UTC 04:15（GMT+8 12:15）**。
