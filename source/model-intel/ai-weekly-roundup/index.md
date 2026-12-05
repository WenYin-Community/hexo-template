---
title: AI 大模型一周汇总：11-28 → 12-05
date: 2026-12-05
---

> 全球模型发布、平台清单、额度与渠道变化的滚动窗口综述。数据抓取日 **2026-12-05**。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据窗口：**2026-11-28 → 2026-12-05**（7 天）。抓取时间：**2026-12-05**。
> 数据来源：OpenAI / Anthropic / 智谱 / Kimi / 小米 / MiniMax 官方发布页与定价页、The Verge、OpenCode 官方页与清单 API、CommandCode 官方页与 CLI、OpenRouter 模型与 endpoints API、OpenDesign / Ollama 定价页。
> 口径：模型价格均为**每百万 token 美元价**（除注明人民币者）；折算汇率 **1 USD = 6.7050 CNY**（中国外汇交易中心 2026-12-04 中间价；12-05 非交易日）；涨跌配色**涨 = 红、跌 = 绿**。
> ⚠️ 平台侧数字均为 **2026-12-05 实测**；OpenRouter 渠道价为抓取时刻快照，**不可跨日沿用**。

---

## 一、本周主线：GLM-5.4 / MiniMax M4 开放，Go 侧额度重排

本周（11-28 → 12-05）有 **4 款新模型进入可用目录**，且 Go 的额度结构发生显著变化：

1. **智谱 GLM-5.4 开放 API**：官方 ¥8 / ¥28 / 缓存 ¥2，1M 上下文 / 128K 输出，支持图片、视频、文件、文本；**同日进入 Go（$15 档）、GOAT（$15）、OpenRouter（7 渠道）**。
2. **MiniMax M4 上架**：官方 ¥5 / ¥20 / ¥0.30，1M / 262K 输出；**Go $15、GOAT $20、OpenDesign Coding Plan $60、OpenRouter 1 渠道**。
3. **Amazon Ergo 1.0**：1.05M 上下文、$1/$3；OpenRouter 13 渠道最低 $0.80/$2.50。
4. **Qwen4-35B-A3B / Tinsel Alpha**：阿里小尺寸 MoE（$0.03/$0.18）与 stealth 免费端点。
5. **Go 额度重排**：`hy4-flash` 转付费直接进入 **$100 档**（60,700 次/5h）；`gemini-4-argon` 额度由 $30 降至 **$15**；免费档缩至 **2 款**（Beam Contributor / Iceman）。
6. **CommandCode 首次两源分叉**：网关 **111**、CLI 1.94.0 目录 **107**（新增 4 款仅网关可见）。

> **一句话**：本周是"**新旗舰开放 + 免费收缩**"周；采购侧最大变化是 Hy4 Flash 成为 Go 的请求量天花板、Argon 跌回 1.5x 档。

## 二、厂商动态

**1. 智谱——GLM-5.4 正式开放 API**
- 官方定价页已列 **GLM-5.4**：输入 **¥8**、输出 **¥28**、缓存命中 **¥2**（缓存存储限时免费），**1M 上下文 / 128K 输出**，输入模态含**图片、视频、文件、文本**。
- GLM-5.4 采用 **Loop Transformer** 架构，官方称智能水平对标 2–3T 级模型；**Go / GOAT / OpenRouter 均已上架**，Go 内部价与 GLM-5.3 相同（$1.4/$4.4/$0.26）。

**2. MiniMax——M4 发布并同步进入四平台**
- 官方 **MiniMax-M4**：输入 **¥5**、输出 **¥20**、缓存 **¥0.30**，1M 上下文 / **262K 输出**。
- **Go $15 / GOAT $20 / OpenDesign Coding Plan $60（15,000 次/7 天）/ OpenRouter $0.80/$3.10**。

**3. Amazon——Ergo 1.0**
- **12-01 上架 OpenRouter**：1.05M 上下文、可调推理、工具调用，**$1/$3/$0.03（写 $1.25）**；OpenRouter 13 家渠道最低 $0.80/$2.50/$0.027。GOAT 月额度 $20（1,380 次/5h）。

**4. 阿里——Qwen4-35B-A3B**
- **12-04 上架 OpenRouter**：9 家渠道，最低 **$0.03/$0.18、缓存 $0**；官方人民币价未获取。

**5. stealth / 免费端点**
- **`tinsel-alpha`（12-04）**：OpenRouter 与 Zen 同步出现，免费、身世未公布。
- **`subq-savant-1.4`**：Subquadratic 模型，**4.2M 上下文**（全目录最长）；Zen 有 `subq-savant-1.4-free`，GOAT 付费档 $15。

**6. OpenAI（12-01 → 12-03，官方新闻页）**
- **12-03｜How we measure alignment**：安全与对齐度量方法。
- **12-02｜The demand for frontier intelligence**：前沿智能需求研究。
- **12-02｜OpenAI and Salesforce expand partnership**；**12-02｜Joint statement on post-quantum cryptography**；**12-02｜Bringing Dots to more people in ChatGPT**；**12-01｜OpenAI and AWS expand partnership at re:Invent**。
- **11-30｜People must remain in control of the future**。
- 本周无新模型发布。

**7. Google（12-02）——Gemini 4 Live 语音模型**
- The Verge 12-02：Google 发布 **Gemini 4 Live** 语音模型，称响应更快、可在用户开口前开始说话；**未进入 Go / Zen / GOAT 目录**。

**8. 行业与安全（12-02 → 12-04）**
- **12-02｜OpenAI 将 Dots 价格下调 $80/月**（The Verge）。
- **12-03｜Amazon 下架多款 AI 玩具**（安全争议）。
- **12-04｜DoorDash 系统被"自动化 AI 工具"攻破**。
- **12-03/04｜CISA、Anthropic、OpenAI 等联合呼吁尽快升级后量子加密**；同期出现"AI 破解加密"传闻与比特币波动。

## 三、四平台清单（2026-12-05 实测）

| 平台 | 当前规模 | 本周变化 |
|---|---|---|
| **OpenCode Go** | **37 ID** = 31 文本（29 付费 + 2 免费）+ 3 decision + 3 embedding | **新增 `glm-5.4`、`minimax-m4`、`hy4-flash`（付费）、`beam-contributor`**；`step-5-preview` → **`step-5`**；**`beam-free` / `hy4-flash-free` / `hungerg-free` 退出**；Argon 额度 $30 → **$15** |
| **OpenCode Zen** | **110 款** = 11 `-free` + Big Pickle + 98 付费 | **新增 `subq-savant-1.4-free`、`tinsel-alpha-free`**；**`beam-free` 退出** |
| **CommandCode** | **网关 111 / CLI 1.94.0 目录 107**（**首次分叉**） | 网关新增 `minimax/minimax-m4`、`reflection/beam-contributor:free`、`subquadratic/subq-savant-1.4`、`thinkingmachines/inkling-2-small`；CLI 未收录 |
| **OpenRouter** | **472 款**（`:free` 12 / `:batch` 90 / `~` 别名 19） | 新收录 `glm-5.4`、`minimax-m4`、`ergo-1.0`、`qwen4-35b-a3b`、`tinsel-alpha`、`scaledown/toolcall:free` |

**Go 额度现状（关键数）**：

| 模型 | 月额度 | Plus | 5h 请求 | 备注 |
|---|---:|---:|---:|---|
| `glm-5.3` | **$200** | $400（2x） | 2,640 | 20.0x，全目录第一 |
| `deepseek-v4.1-flash` | **$100** | $200（2x） | 43,300 | 10.0x |
| **`hy4-flash`** | **$100** | $200（2x） | **60,700** | **10.0x，请求量天花板** |
| `kimi-k3.1-pro` | $60 | $120（2x） | 588 | 6.0x |
| `glm-5.4` | **$15** | $60（4x） | 198 | 1.5x，新旗舰 |
| `minimax-m4` | **$15** | $60（4x） | 790 | 1.5x |
| `gemini-4-argon` | **$15** | $60（4x） | 142 | **1.5x（原 $30/3.0x）** |

> ⚠️ **Go 免费层只剩 2 款**：`beam-contributor`（训练换免费、限地区、30 天留存）与 `iceman-contributor-free`（训练、Not ZDR）。**两者都带训练条款**。
> ⚠️ **`hy4-flash` 的价格与额度**：$0.07/$0.281/$0.003、$100 档、60,700 次/5h——**Go 侧最慷慨的付费模型**。
> ⚠️ **`gemini-4-argon` 量价双降**：单价 $4/$20/$0.20、额度 $15、142 次/5h；**不再是 $30/3.0x 档**。

## 四、调用量榜（OpenCode Data，已更新 12月5日 UTC 09:13 / GMT+8 17:13）

- **周榜**：`deepseek-v4.1-flash` **186T（+1%）**；**`hy4-flash` 28T（-60%）**；**`seaglass-alpha` 5.5T（+436%）第 3**；`muse-spark-1.3-contributor` 4.1T；`glm-5.3-flash` 3.6T；`beam` 3.0T（-41%）；`mimo-v2.6-flash` 3.0T；`iceman` 2.3T；**`step-5` 2.3T（-67%）**；`glm-5.3` 2.0T（-37%）。
- **日榜（DEC 4）**：`deepseek-v4.1-flash` **30T**、`hy4-flash` 1.8T、`seaglass-alpha` 1.1T；**`minimax-m4` 80B 第 15**。
- **作者份额（DEC 5）**：**DeepSeek 80.9%**、**Tencent 4.9%**、Other 7.5%、Zhipu 1.8%、Meta 1.5%、Xiaomi 1.4%、NVIDIA 1.0%、Reflection 0.5%、MiniMax 0.4%。
- **国家份额（前 5）**：中国 **21%（375T）**、美国 11%（196T）、印度 4%（80T）、德国 4%（74T）、巴西 4%（72T）。**全站缓存比例 97%**（已缓存 2.2T / 未缓存 68.4B）。
- **解读**：DeepSeek 份额跃升至 80.9%，Tencent 随 `hy4-flash` 免费档退出降至 4.9%；`seaglass-alpha` 与 `iceman` 承接免费流量；`minimax-m4` 首日即进日榜。

## 五、OpenRouter 渠道格局（12-05 endpoints 实测）

| 模型 | 渠道数 | 最低输入 | 最低输出 | 最低缓存读 |
| :--- | :--: | :--- | :--- | :--- |
| deepseek/deepseek-v4.1-flash | **32** | **$0.0501**（Baidu，disc 0.833） | **$0.2004**（Baidu） | **$0.001002**（Baidu） |
| deepseek/deepseek-v4-pro | 10 | **$0.34152**（Relace） | **$0.70304**（Baidu，disc 0.792） | $0.02912（Baidu） |
| z-ai/glm-5.3 | **48** | **$0.0697**（Wafer） | **$1.32**（Wafer） | **$0.03** |
| **z-ai/glm-5.4** | 7 | $1.20 | $4.00 | $0.18 |
| z-ai/glm-5.3-flash | 37 | **$0.0356**（Relace） | **$0.0815**（Relace） | $0.0075 |
| moonshotai/kimi-k3 | 29 | **$0.1453**（Wafer） | **$9.50**（KT） | $0.13（KT） |
| moonshotai/kimi-k3.1-pro | 34 | **$0.2403**（Relace） | **$6.70**（Decart） | $0.10（Decart） |
| **minimax/minimax-m4** | 1 | $0.80（MiniMax） | $3.10 | $0.05 |
| minimax/minimax-m3.1-flash | 10 | **$0.135**（Wafer） | **$0.54**（Wafer） | $0.0135 |
| tencent/hy4-flash | 4 | **$0.05**（Tencent，disc 0.50） | **$0.20** | $0.003 |
| **amazon/ergo-1.0** | 13 | **$0.80** | **$2.50** | $0.027 |
| **qwen/qwen4-35b-a3b** | 9 | **$0.03** | **$0.18** | **$0** |

- **DeepSeek 渠道价全面下探**：V4.1 Flash 三项精确为官方空闲价的 **1/3**（Baidu disc 0.833）；**V4 Pro 输入 -49%、输出 -65%，仅缓存 +30%**——长输出可走渠道，缓存密集型仍走官方。
- **GLM-5.3 渠道折价最大**（输入 -94%、缓存 -90%）；**GLM-5.4 渠道价几乎等于官方**（输入 +0.6%、输出 -4.2%），新旗舰无套利空间。
- **MiniMax M4 渠道价反而贵 4%–12%**（仅一家渠道），**直接走官方**；M3.1 渠道仅便宜 9.5%。
- **`hy4-flash` 渠道 4 家**：Tencent 直供折后 $0.05/$0.20/$0.003，**低于 Go 内部价 $0.07/$0.281**。

## 六、订阅平台：OpenDesign / Ollama

**OpenDesign（open-design.ai/pricing，12-05）**
- 档位与月额度未变：**Go $10 / Plus $20 / Pro $100 / Max $200**；月总额度 **$220 / $310 / $780 / $1,410**。
- **Coding Plan 扩至 14 款**：新增 **MiniMax M4**（15,000 次/7 天、$60 档）；其余为 GPT-6 Luna、Claude Haiku 5.5、DeepSeek V4.1 Flash / Eco / V4 Flash / V4 Pro、MiniMax M3.1 Flash、GLM-5.3 Flash、Kimi K2.7 Code、Hy4 Preview、MiMo V2.6 Flash / Pro、DeepSeek V4 Flash Vision Exp。
- **Top Models 扩至 22 款**：新增 **GPT-6.2 Astra / Sol、Gemini 4 Carbon、Hunyuan 4 Flash**；Top Models 仍为 **Go 档 $0**。
- **促销仍为 Motion Week**：DeepSeek V4.1 Flash 1017 按官方 API 全天 off-peak 价计费一周；Go / Plus / Pro / Max 的 off-peak 等值用量分别为 **$60 / $80 / $180 / $300 / 周**，**不是额外额度**。

**Ollama（ollama.com/pricing，12-05）**
- 档位与价格未变：**Pro $20 含 $60/月**、**Max $100 含 $300**、**Team $500 含 $1,000 共享**；**无 5h / 周窗口**。
- **逐模型价格表新增 GLM-5.4（$1.40/$0.26/$4.40）与 Ergo（$1.10/$0.033/$3.30）**；完整价格行 27 条（含 Off-Peak）。
- **`minimax-m3` 仍为 $0.60/$2.40/$0.12**，是官方价（¥2.10/¥8.40/¥0.42 ≈ $0.313/$1.253/$0.063）的约 1.9 倍。

## 七、下周关注（P0 → P2）

- **P0｜Kimi K2 系列 12 月底下线**：Go 已移除 K2.7 Code；Zen / CommandCode 仍保留，**12 月内完成迁移**到 K3 / K3.1 Pro。
- **P0｜Go 免费层只剩 2 款且都带训练条款**：`beam-contributor` / `iceman-contributor-free`；敏感项目**不应再用免费档兜底**。
- **P0｜`gemini-4-argon` 的 $15 档是否稳定**：量价双降后 5h 仅 142 次，重度用户需重算额度。
- **P1｜GLM-5.4 / MiniMax M4 的实际表现**：两者均无 AA 评分；Go 侧同为 $15/1.5x，**是否值得替换 GLM-5.3 需看实测**。
- **P1｜CommandCode 两源分叉**：网关 111 / CLI 107，新增 4 款无档位数据；CLI 1.95 是否补齐值得跟踪。
- **P2｜OpenDesign Coding Plan 扩容**：14 款含 MiniMax M4，$60 档；Top Models 22 款仍不含于 Go。
- **P2｜`tinsel-alpha` / `subq-savant-1.4` 的持续性**：前者 stealth 免费，后者 4.2M 上下文；需观察是否转付费。

---

> 引用须署名对应来源；OpenCode 榜单数据须注明 **OpenCode Data（opencode.ai/data）** 与页面更新时间 **2026-12-05 UTC 09:13（GMT+8 17:13）**。