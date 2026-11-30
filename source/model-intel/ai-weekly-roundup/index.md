---
title: AI 大模型一周汇总：11-23 → 11-30
date: 2026-11-30
---

> 全球模型发布、平台清单、额度与渠道变化的滚动窗口综述。数据抓取日 **2026-11-30**。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据窗口：**2026-11-23 → 2026-11-30**（7 天）。抓取时间：**2026-11-30**。
> 数据来源：OpenAI / Anthropic / 智谱 / Kimi / 小米 / MiniMax 官方发布页与定价页、The Verge、OpenCode 官方页与清单 API、CommandCode 官方页与 CLI、OpenRouter 模型与 endpoints API、OpenDesign / Ollama 定价页。
> 口径：模型价格均为**每百万 token 美元价**（除注明人民币者）；折算汇率 **1 USD = 6.7080 CNY**（中国外汇交易中心 2026-11-30 中间价）；涨跌配色**涨 = 红、跌 = 绿**（中国惯例）。
> ⚠️ 平台侧数字均为 **2026-11-30 实测**；OpenRouter 渠道价为抓取时刻快照，**不可跨日沿用**。

---

## 一、本周主线：额度与目录继续重排，Gemini 4 Argon 折扣到期

本周（11-23 → 11-30）**没有新开放 API 的前沿旗舰发布**；影响采购的变化集中在四处：

1. **OpenCode Go 36 款**：`kimi-k2.7-code` 已从 Go 清单移除（K2 系列 12 月底下线），文本模型 30 款（26 付费 + 4 免费）；`gemini-4-argon` 50% 折扣到期，Go 内部价已变为 **$4 / $20 / $0.20**。
2. **OpenCode Zen 110 款**：`longcat-2.5-free` 退出，免费档由 11 款降至 **10 款**；付费区扩至 99 款。
3. **OpenDesign Coding Plan 扩至 13 款**：**GPT-6 Luna** 与 **Claude Haiku 5.5** 从 Top Models 移入 Coding Plan，Go 档可直接使用（各 $15 档）；Top Models 缩至 18 款。
4. **CommandCode CLI 1.93.5**：目录仍 **105 款**，与网关差集 0；本周为版本维护，无模型增减。

> **一句话**：本周是"**折扣到期 + 目录瘦身**"周；Go 侧的最大变化是 Kimi K2.7 Code 下架与 Argon 恢复全价。

## 二、厂商动态

**1. OpenAI（11-24，官方新闻页）**
- **11-24｜GPT-6 models demonstrate intrinsic protein-design capabilities**：内部研究模型在多项蛋白质设计任务上匹配或超过专用模型；与 Onava 的实验室测试中，基于 **GPT-6.2** 设计的蛋白在 5 个靶点上出现结合证据，重设计抗体也保留结合能力。模型输出的推理与代码显示其调用数学、物理、化学与生物学知识。
- **11-24｜Searching for distant planets with Astra**：用 Astra 模型辅助搜寻遥远行星。
- 本周 OpenAI 新闻页无新模型或定价公告。

**2. Anthropic（11-23）——Claude Ship 进入"自主提 PR + 修复"**
- The Verge 11-23 报道：Anthropic 为软件工程师推出 **Claude Ship**，可**自行审阅 pull request 并提交修复**。Claude Code 类产品从"辅助编码"进一步走向"自主交付"。

**3. Meta / Amazon（11-23 / 11-25）——Agent 与电商的流量博弈**
- 11-23：**Meta Muse 可在 Walmart 完成黑色星期五购物**。
- 11-25：The Verge 报道 **Amazon 正与 Meta 谈判，要求终止 Muse 的 AI 购物屏蔽/抓取行为**。

**4. 内容与合规（11-24 / 11-26）**
- **11-24｜Tidal 下月起禁止 AI 生成音乐**。
- **11-26｜美国 42 州总检察长联合施压，要求阻止 Character.AI 出售用户聊天记录**。

**5. 智谱——GLM-5.4 仍只向 Coding Plan 开放**
- 智谱文档将 **GLM-5.4** 列为旗舰：首款 **Loop Transformer** 架构、新增视觉理解、智能水平对标 2–3T 级模型，**1M 上下文 / 128K 输出**。
- **API 尚未开放**：官方原文「GLM-5.4 已向 GLM Coding Plan 全量用户开放。模型 API 将在完成安全评估后开放。」→ **Go / Zen / CommandCode / OpenRouter 均无该 ID，也无 API 价格**。

**6. Kimi——K2 系列退场进入执行阶段**
- **K2 系列 2026-10-31 起停止新用户注册，计划 12 月底全部下线**。
- **Go 侧已移除 `kimi-k2.7-code`**；Zen 与 CommandCode 仍保留该 ID，但长期配置应迁移到 **K3 / K3.1 Pro**。

**7. OpenRouter 新收录 `inclusionai/lingsante-3.1-air-vl`（11-26）**
- 131K 上下文、**$0.06 / $0.18 / 缓存 $0.012**，当前仅 1 家渠道；属蚂蚁 inclusionAI 的 LingSante 系列，**官方人民币价未获取**。

## 三、四平台清单（2026-11-30 实测）

| 平台 | 当前规模 | 本周变化 |
|---|---|---|
| **OpenCode Go** | **36 ID** = 30 文本（26 付费 + 4 免费）+ 3 decision + 3 embedding | **移除 `kimi-k2.7-code`**；`gemini-4-argon` 折扣到期、价格升至 **$4/$20/$0.20**；`glm-5.3` $200、`kimi-k3.1-pro` $60 维持不变 |
| **OpenCode Zen** | **110 款** = 10 `-free` + Big Pickle + 99 付费 | **`longcat-2.5-free` 退出**；免费档剩 10 款；付费区新增至 99 款 |
| **CommandCode** | **105 款 / CLI 1.93.5**（网关 105，差集 0） | 无模型增减；GOAT 页头 **GOAT plan 76 / All plans 107 / Deals 3 / Free 2** |
| **OpenRouter** | **472 款**（`:free` 10 / `:batch` 95 / `~` 别名 19） | 新收录 `inclusionai/lingsante-3.1-air-vl`；免费档由 11 降至 **10** |

**Go 额度现状（关键数）**：

| 模型 | 月额度 | Plus | 5h 请求（Console） | 备注 |
|---|---:|---:|---:|---|
| `glm-5.3` | **$200** | $400（2x） | 2,640 | 全目录性价比第一（20.0x） |
| `deepseek-v4.1-flash` | **$100** | $200（2x） | 43,300 | 文本次高档 |
| `kimi-k3.1-pro` | **$60** | $120（2x） | 147 ⚠️ | Console 请求数未随额度更新 |
| `gemini-4-argon` | **$30** | $120（4x） | 566 ⚠️ | **价格已翻倍**，Console 请求数未更新 |
| `kimi-k3` | $15 | $60（4x） | 98 | 智能第一，请求量地板 |

> ⚠️ **Console 两处滞后**：① Limits Tab 仍显示 `GLM-5.2`（792 / 2,370）与 `Kimi K2.7 Code`（994 / 2,980）两行，API 已移除；② `gemini-4-argon` 仍按折后价估算 566 次/5h，实际单价翻倍后请求量应减半。**以 API 清单与单价为准。**
> ⚠️ **Go 的 decision / embedding 6 款为 $10 档**：3 款 decision（`jev-1.14`、`gemini-decision-1`、`gpt-6-luna-decision`）+ 3 款 embedding，Go $10 / Plus $40 / Teams $15，无需 `x-opencode-session`。

## 四、调用量榜（OpenCode Data，已更新 11月30日 UTC 11:06 / GMT+8 19:06）

- **周榜**：`deepseek-v4.1-flash` **169T（-9%）**；**`hy4-flash` 69T（+31%）**；**`hungerg` 8.8T（新）第 3**；`beam` 4.5T；`muse-spark-1.3-contributor` 4.1T；`glm-5.3-flash` 3.5T（-35%）；`mimo-v2.6-flash` 2.5T；`glm-5.3` 2.3T（-56%）；**`seaglass-alpha` 1.7T（新）第 9**；**`kimi-k3.1-pro` 434B（+132%）第 17**。
- **日榜（NOV 29）**：`deepseek-v4.1-flash` **23T**、`hy4-flash` 11T、`hungerg` 1.4T、`beam` 693B、`muse-spark-1.3-contributor` 505B、**`seaglass-alpha` 460B**。
- **作者份额（NOV 30）**：**DeepSeek 64.2%**、**Tencent 23.6%**、Other 5.8%、Zhipu 2.0%、Reflection 1.5%、Meta 1.3%、Xiaomi 0.9%、NVIDIA 0.4%、**MiniMax 0.2%**。
- **国家份额（前 5）**：中国 **20%（348T）**、美国 11%（189T）、印度 5%（79T）、德国 4%（71T）、巴西 4%（69T）。**全站缓存比例 97%**（已缓存 1.6T / 未缓存 56.6B）。
- **解读**：`hy4-flash` 与 `hungerg` 继续放量；`seaglass-alpha` 新上榜即第 9，说明**免费/低价端点仍是榜单最大变量**；`glm-5.3` 在额度回落 $200 后周环比 -56%，`kimi-k3.1-pro` 则因额度上调 +132%。

## 五、OpenRouter 渠道格局（11-30 endpoints 实测）

| 模型 | 渠道数 | 最低输入 | 最低输出 | 最低缓存读 |
| :--- | :--: | :--- | :--- | :--- |
| deepseek/deepseek-v4.1-flash | **37** | **$0.051**（Wafer） | **$0.336**（DeepInfra，disc 0.30） | **$0.002**（CoreWeave） |
| deepseek/deepseek-v4-pro | 12 | $0.888（Relace） | **$1.5069**（Relace） | $0.075（StreamLake，disc 0.484） |
| z-ai/glm-5.3 | **50** | **$0.0698**（Wafer） | **$1.32**（Wafer） | $0.0689（Wafer） |
| z-ai/glm-5.3-flash | 41 | **$0.0356**（Relace） | **$0.0815**（Relace） | $0.0075（Pareto） |
| moonshotai/kimi-k3 | 28 | **$0.1453**（Wafer） | **$9.00**（KT） | $0.10（KT） |
| moonshotai/kimi-k3.1-pro | **33** | **$0.2403**（Relace） | **$6.20**（Decart，disc 0.38） | $0.124（Decart） |
| minimax/minimax-m3.1-flash | 11 | **$0.075**（Inferact） | **$0.30**（Inferact） | $0.0075 |
| minimax/minimax-m3 | 6 | **$0.224**（DeepInfra） | **$0.88**（DeepInfra） | $0.0448 |
| xiaomi/mimo-v2.6-flash | 8 | **$0.10**（Darkbloom） | **$0.28**（Darkbloom） | $0.0028 |
| tencent/hy4 | 3 | **$0.417**（Tencent，disc 0.50） | **$1.2505** | $0.021 |
| **inclusionai/lingsante-3.1-air-vl**（新） | 1 | **$0.06** | **$0.18** | **$0.012** |

- **`deepseek-v4.1-flash` 仍是渠道套利最充分的旗舰**：输入 $0.051 为官方 $0.15 的 34%、输出 $0.336 为官方 $0.60 的 56%、缓存 $0.002 为官方 $0.003 的 67%。
- **`deepseek-v4-pro` 结论相反**：输入 $0.888 ≈ ¥5.96（官方 ¥4.50，贵 32%）、缓存 $0.075 ≈ ¥0.50（官方 ¥0.15，贵 235%）、仅输出便宜 25%。**缓存密集型场景必须官方直连。**
- **`glm-5.3` 的 50 家渠道里，最低输入与最低输出均来自 Wafer 但非同一服务档**；**按输入/输出比例选渠道**，不能只看单一最低值。
- **`kimi-k3` 输入降至 $0.1453**（官方 ¥20 ≈ $2.98 的 4.9%），输出仍为官方 60%；**K2 系列下线后，K3 / K3.1 Pro 的渠道套利空间更大**。

## 六、订阅平台：OpenDesign / Ollama

**OpenDesign（open-design.ai/pricing，11-30）**
- 档位与月额度未变：**Go $10 / Plus $20 / Pro $100 / Max $200**；月总额度 **$220 / $310 / $780 / $1,410**；年付 Go $84、Plus $168、Pro $840、Max $1,680。
- **Coding Plan 扩至 13 款**：新增 **GPT-6 Luna**（12,100 次/7 天、$15）与 **Claude Haiku 5.5**（5,400 次/7 天、$15）；其余为 DeepSeek V4.1 Flash / Eco / V4 Flash / V4 Pro、MiniMax M3.1 Flash、GLM-5.3 Flash、Kimi K2.7 Code、Hy4 Preview、MiMo V2.6 Flash / Pro、DeepSeek V4 Flash Vision Exp。
- **Top Models 缩至 18 款**：GPT-6 Astra、Claude Fable 5.2 / 5.1 / Opus 5.5、GPT-6 Sol / 6.1 Terra、Kimi K3 / K3.1 Pro、Gemini 4 Neon / Hydrogen / Argon、Grok 4.7、Claude Sonnet 5.5、Muse 系列等；**Go 档仍为 $0**，调用会直接失败。
- **促销仍为 Motion Week**：DeepSeek V4.1 Flash 1017 按官方 API 全天 off-peak 价计费一周；Go 档 credit 在 off-peak 费率下最多跑出 **$60/周** 的 V4.1 Flash 等值用量，**不是额外额度**。

**Ollama（ollama.com/pricing，11-30）**
- 档位与价格未变：**Pro $20 含 $60/月**（年付 $200 = $16.67/月）、**Max $100 含 $300**、**Team $500 含 $1,000 共享**；**无 5 小时 / 无每周窗口**。
- **峰谷定义**：工作日 **12:00–18:00 UTC** 为 peak，其余与周末全天为 off-peak；DeepSeek 系保留双档（peak = off-peak × 2）。
- **逐模型 26 款**：`minimax-m3` 仍为 **$0.60/$2.40/$0.12**，是官方价（$0.30/$1.20/$0.06）的 **2 倍**，为表内最明显溢价项。

## 七、下周关注（P0 → P2）

- **P0｜Kimi K2 系列 12 月底下线**：Go 已移除 `kimi-k2.7-code`；Zen / CommandCode 仍保留，**12 月内需完成迁移**到 `kimi-k3` / `kimi-k3.1-pro`。
- **P0｜`gemini-4-argon` 全价后的实际用量**：Go 内部价已 $4/$20/$0.20，Console 仍按 566 次/5h 估算；**实际请求量约为其一半**，重度用户需重算额度。
- **P1｜GLM-5.4 API 开放**：目前仅 GLM Coding Plan；一旦开放 API，Go / CommandCode / OpenRouter 是否跟进，将决定 GLM 系下一轮性价比。
- **P1｜OpenDesign Coding Plan 扩容后的额度竞争**：Claude Haiku 5.5 / GPT-6 Luna 进入 Coding Plan，$15 档即可用，可能改变 $10 档"premium 不可用"的旧结论。
- **P2｜`hungerg` / `seaglass-alpha` 的身世与持续性**：两者均为榜单新变量，厂商未标；Go / Zen 侧均为免费档，需观察是否转付费。
- **P2｜OpenRouter 免费档缩至 10 款**：`longcat-2.5-free` 退出后，OpenRouter 免费池结构变化；跨平台选型需重新核对免费兜底。

---

> 引用须署名对应来源；OpenCode 榜单数据须注明 **OpenCode Data（opencode.ai/data）** 与页面更新时间 **2026-11-30 UTC 11:06（GMT+8 19:06）**。
