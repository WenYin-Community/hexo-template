---
title: OpenCode Go 定价与性价比测算（2026-12-23 实测）
date: 2026-12-23
---

Go 内部价、请求数上限、峰谷时段与月等效价值测算。数据抓取日 **2026-12-23**。

[← 返回「模型情报」合集](/model-intel/)

---

> **数据抓取日期：2026-12-23**。数据来源：**OpenCode Go 清单 API `GET https://opencode.ai/inference/go/v1/models`**（**首选权威源**，单次返回单价 / 三档月额度 / ZDR / 峰谷倍率 / 上下文，**无需登录**）、**Console Go 页 `opencode.ai/console/go`**（**公开页，HTTP 200**）、官方文档 opencode.ai/docs/go、**OpenCode Zen 清单 API（146 款）**、**CommandCode Provider API（118 端点）/ CLI 1.100.1 目录（115 款，分叉 3 款）**、**OpenRouter 模型与 endpoints API（目录 488 款）**、各厂商官方 API 定价页（DeepSeek / 智谱 / Kimi / 小米 / MiniMax 2026-12-23 实测）。
> **折算汇率：1 美元 ≈ 6.7081 元人民币**（中国外汇交易中心 **2026-12-22** 中间价；12-23 为非交易日，取最近交易日。第三方 6.6859 / 6.6706）。
> **现行口径**：**三档订阅**——**Go $10/月**、**Go Plus $40/月**（Higher usage limits）、**Go Teams $20/成员/月**（逐模型额度 = Go + $5）。**三档 Token 单价完全相同**，仅月度额度上限不同。
> 🔑 **额度语义**：**所有付费模型共用一个额度池**——官方原文 "share one allowance" / "Switching models draws from the same allowance"；Console 现表述「All Go models draw on the same limits」。逐模型 Monthly limit 是**"若把全部额度只花在这一个模型上"的分母**，**不可相加**。
> **目录口径**：清单 API **41 个 ID** = **33 款文本（30 付费 + 3 免费）+ 5 款 decision + 3 款 embedding**；Console Limits 显示 **33 行文本**，**与 API 逐款一致**。
> **Plus 倍率**：**文本模型 2x / 3x / 4x 三档，上限即 4x**；**Teams 恒为 Go + $5**。**decision / embedding 例外**：Go $10 / Plus $40 / Teams $15。

---

## 一、官方使用限制

**额度定义**：官方原文 "Usage limits are defined as monthly dollar amounts"，"5-hour — **20%** of the monthly limit; weekly — **50%**; and monthly — **100%**"。**Token pricing is the same for Go and Go Plus.**

| Go 月额度档 | 每 5 小时（20%） | 每周（50%） | 每月（100%） | 款数 |
|---|---|---|---|---|
| **$10**（decision / embedding） | — | — | $10 | 6 |
| **$15** | $3 | $7.50 | $15 | 14 |
| **$20** | $4 | $10 | $20 | 4 |
| **$30** | $6 | $15 | $30 | 1 |
| **$60** | $12 | $30 | $60 | 8 |
| **$100** | $20 | $50 | $100 | 2 |
| **$200** | $40 | $100 | $200 | 1 |

- 🔑 **额度是"月度美元上限 + 比例窗口"**：窗口额度随档位自动按比例生成。**三档共用同一套比例**。
- **现行 7 档分布**：**$10（8 款）**、**$15（14 款）**、**$20（4 款）**、**$30（1 款）**、**$60（8 款）**、**$100（2 款，`deepseek-v4.1-flash` + `hy4-flash`）**、**$200（1 款）**。
- ⚠️ **`gemini-4-argon` 现为 $15 档**：单价 $4/$20/$0.20，5h 请求 142 次，性价比 1.5x。
- ⚠️ **`hy4-flash` 转付费即 $100 档**：$0.07/$0.281/$0.003，5h 60,700 次，Go 内请求量最高。
- ⚠️ **`step-5` 额度回落至 $15 档（4x）**：5h 426 次（Plus 1,700）；$60 档已撤销。
- ⚠️ **新增 7 款**：`deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`（$20）、`kimi-k3.2-flash`（$15）、`muse-ember-1.1`（$60，由免费转付费）、`gemini-decision-2` 与 `jev-1.16`（$10 decision）。
- **decision / embedding 的 $10 档没有折扣**：官方原文 "come at list price, with no Go discount: their monthly limit matches what you pay, $10 on Go and $40 on Go Plus. On Go Teams it's $15"。
- **为什么部分模型额度低**：多数模型靠**批量折扣 + 预留 GPU 容量**换取高月额度；新模型或公开价本身已打折的模型无折扣空间。
- **客户端要求**：① 典型 coding agent 流量；② 自带 user agent；③ 稳定 `x-opencode-session`；**decision / embedding 无需该头**。
- **已验证客户端**：OpenCode、Hermes（v0.21.6+）、Claude Code、Codex、ZCode、Pi、jcode（v0.81.6+）、OpenClaw（2026.11.7+）、MiMo Code（v0.1.16+）、Kilo Code CLI（PR #13752）。
- **已知有问题**：DeepSeek Harness、GitHub Copilot Chat、Kimi Code。
- **超额处理**：达月限额**不自动回落**，可切免费模型或开 **Extra Usage**。响应头 `opencode.allowance`。
- **订阅范围**：**Go / Go Plus 仅限单成员**；**Go Teams $20/成员/月、2 成员起**，第二席位免费，期中加入收 $20 获全额，服务账号不覆盖。
- **端点**：`https://opencode.ai/inference/go/{openai,anthropic,google,systemone}/v1*`；旧 `zen/go/v1/*` 仍 200。

---

## 二、三档额度与倍率（30 款付费文本模型，12-23 API 实测）

| 档位 | 月费 / 人 | 与 Go 的关系 | 加成逻辑 | 单位价值（vs Go） |
|---|---|---|---|---|
| **Go** | **$10** | 基准 | — | **1.00x** |
| **Go Plus** | **$40** | **×2 / ×3 / ×4** | **乘数** | **0.50x / 0.75x / 1.00x** |
| **Go Teams** | **$20** | **+$5** | **加数** | **0.51x–0.67x** |

### 2.1 Plus 倍率分组

| 倍率 | 款数 | 单位成本（Go = 1.00） | 结论 | 模型（Go → Plus） |
|---|:--:|---|---|---|
| **4x** | **21** | **1.00x（持平）** | **⚪ 单位成本等同 Go** | `deepseek-v4-pro`、`glm-5.4`、`grok-4.7`、`gpt-5.6-luna`、`gpt-6-luna`、`claude-haiku-5-5`、`kimi-k3`、`kimi-k3.2-flash`、`mimo-v2.6-pro`、`minimax-m4`、`qwen3.8-max`、`qwen4-max`、`gemini-4-argon`、`step-5`（均 $15→$60）、`minimax-m3.1-flash`、`deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`（$20→$80）、`muse-ember-1.1`、`hy4`、`longcat-2.5`（$60→$240） |
| **3x** | **4** | **1.33x（贵 33%）** | **⚠️ 单位成本上升** | `glm-5.3-flash`、`minimax-m3`、`qwen3.7-plus`（$60→$180）、`qwen3.8-flash`（$30→$90） |
| **2x** | **5** | **2.00x（贵 100%）** | **🚫 最不划算** | **`glm-5.3`（$200→$400）**、**`deepseek-v4.1-flash`、`hy4-flash`（$100→$200）**、`kimi-k3.1-pro`、`mimo-v2.6-flash`（$60→$120） |
| 免费 | 3 | — | 三档 Unlimited | `beam-contributor`、`iceman-contributor-free`、`subq-savant-1.4-free` |
| **$10 档** | **8** | — | **Go $10 / Plus $40 / Teams $15** | 5 decision + 3 embedding |

> 🔑 **Plus 的盈亏平衡点恰好是 4x**：Plus 月费为 Go 的 4 倍，**4x 持平、3x 贵 33%、2x 贵 100%**。**现行清单内没有 5x 及以上**。

### 2.2 Teams 逐模型额度（恒为 Go + $5）

| Go 档 | Teams 档 | Teams/Go 额度比 | 单位价值 | 款数 | 模型 |
|---|---|---|---|---|---|
| **$10** | **$15** | 1.50x | **0.75x** | 8 | 5 decision + 3 embedding |
| **$15** | **$20** | 1.33x | **0.67x** | 14 | 旗舰档全员 |
| **$20** | **$25** | 1.25x | **0.63x** | 4 | 极速档 |
| **$30** | **$35** | 1.17x | **0.58x** | 1 | `qwen3.8-flash` |
| **$60** | **$65** | 1.08x | **0.54x** | 8 | 主力档全员 |
| **$100** | **$105** | 1.05x | **0.53x** | 2 | `deepseek-v4.1-flash`、`hy4-flash` |
| **$200** | **$205** | 1.03x | **0.51x** | 1 | `glm-5.3` |

> ⚠️ **Teams 的额度效率随档位升高而下降**：$15 档 +$5 换 33% 额度（0.67x），$200 档只换 2.5%（0.51x）。**Teams 只能为"多成员独立额度 + 合规"买单。**

---

## 三、逐模型请求数（5h = Console 实测，周 / 月按 20% / 50% / 100% 推出）

| 模型 | Go 5h | Go 周 | Go 月 | Plus 5h | 月额度 Go / Plus | 上下文 |
|---|---:|---:|---:|---:|---|---:|
| `hy4-flash` | **60,700** | 151,750 | 303,500 | 121,000 | **$100 / $200** | 1M |
| `deepseek-v4.1-flash` | **43,300** | 108,250 | 216,500 | 86,700 | **$100 / $200** | 1M |
| `muse-ember-1.1` | **41,200** | 103,000 | 206,000 | 165,000 | **$60 / $240** | 1M |
| `mimo-v2.6-flash` | **30,100** | 75,250 | 150,500 | 60,200 | **$60 / $120** | 1M |
| `longcat-2.5` | **11,400** | 28,500 | 57,000 | 45,700 | **$60 / $240** | 1M |
| `glm-5.3-flash` | **6,320** | 15,800 | 31,600 | 18,900 | **$60 / $180** | 1M |
| `qwen3.8-flash` | **5,400** | 13,500 | 27,000 | 16,200 | **$30 / $90** | 1M |
| `qwen3.7-plus` | **4,310** | 10,775 | 21,550 | 12,900 | **$60 / $180** | 1M |
| `deepseek-v4.1-flash-fast` | **4,300** | 10,750 | 21,500 | 17,200 | **$20 / $80** | 1M |
| `gpt-6-luna` | **4,230** | 10,575 | 21,150 | 16,900 | **$15 / $60** | 1.05M |
| `minimax-m3.1-flash` | **3,880** | 9,700 | 19,400 | 15,500 | **$20 / $80** | 1M |
| `claude-haiku-5-5` | **3,850** | 9,625 | 19,250 | 15,400 | **$15 / $60** | 1M |
| `mimo-v2.6-pro` | **3,260** | 8,150 | 16,300 | 13,000 | **$15 / $60** | 1M |
| `minimax-m3` | **3,210** | 8,025 | 16,050 | 9,620 | **$60 / $180** | 1M |
| `hy4` | **2,710** | 6,775 | 13,550 | 10,800 | **$60 / $240** | 1M |
| `kimi-k3.2-flash` | **2,650** | 6,625 | 13,250 | 10,600 | **$15 / $60** | 1M |
| `glm-5.3` | **2,640** | 6,600 | 13,200 | 5,280 | **$200 / $400** | 1M |
| `gpt-5.6-luna` | **2,050** | 5,125 | 10,250 | 8,200 | **$15 / $60** | 1.05M |
| `deepseek-v4-pro` | **1,040** | 2,600 | 5,200 | 4,180 | **$15 / $60** | 1M |
| `minimax-m4` | **790** | 1,975 | 3,950 | 3,160 | **$15 / $60** | 1M |
| `kimi-k3.1-pro` | **588** | 1,470 | 2,940 | 1,180 | **$60 / $120** | 1M |
| `qwen4-max` | **463** | 1,157 | 2,315 | 1,850 | **$15 / $60** | 1M |
| `step-5` | **426** | 1,065 | 2,130 | 1,700 | **$15 / $60** | 1M |
| `glm-5.4` | **198** | 495 | 990 | 792 | **$15 / $60** | 1M |
| `grok-4.7` | **169** | 422 | 845 | 676 | **$15 / $60** | 500K |
| `qwen3.8-max` | **162** | 405 | 810 | 647 | **$15 / $60** | 1M |
| `gemini-4-argon` | **142** | 355 | 710 | 566 | **$15 / $60** | 1M |
| `kimi-k3.1-pro-fast` | **117** | 292 | 585 | 468 | **$20 / $80** | 1M |
| `glm-5.3-fast` | **105** | 262 | 525 | 418 | **$20 / $80** | 1M |
| `kimi-k3` | **98** | 245 | 490 | 392 | **$15 / $60** | 1M |
| `beam-contributor` / `iceman-contributor-free` / `subq-savant-1.4-free` | **∞** | ∞ | ∞ | ∞ | **免费** | — |

- **请求量天花板**：**`hy4-flash` 303,500 次/月** > `deepseek-v4.1-flash` 216,500 > `muse-ember-1.1` 206,000 > `mimo-v2.6-flash` 150,500；地板是 **`kimi-k3` 490 次/月**。
- 🔑 **请求数只是 `月额度 ÷ 单次典型成本` 的结果**，与"便宜"无因果关系。
- **上下文最短**：`iceman-contributor-free` 262,144；`grok-4.7` 500,000；`gpt-*` 1,050,000；`muse-ember-1.1-free` 1,048,576。

---

## 四、Go 内部定价（每百万 Token，三档同价）

| 模型 ID | Input | Output | Cache read | Cache write | Go 月额度 | 备注 |
|---|---:|---:|---:|---:|---:|---|
| `beam-contributor` | Free | Free | Free | — | **∞** | 训练/限地区 |
| `iceman-contributor-free` | Free | Free | Free | — | **∞** | 训练 |
| `subq-savant-1.4-free` | Free | Free | Free | — | **∞** | 限地区 |
| `glm-5.3` | $1.4 | $4.4 | $0.26 | — | **$200** |  |
| `deepseek-v4.1-flash` | $0.15 | $0.6 | $0.003 | — | **$100** | 峰谷×2 |
| `hy4-flash` | $0.07 | $0.281 | $0.003 | — | **$100** |  |
| `mimo-v2.6-flash` | $0.14 | $0.28 | $0.0028 | — | **$60** |  |
| `longcat-2.5` | $0.3 | $1.2 | $0.006 | $0 | **$60** |  |
| `glm-5.3-flash` | $0.15 | $0.5 | $0.03 | — | **$60** |  |
| `minimax-m3` | $0.3 | $1.2 | $0.06 | — | **$60** |  |
| `qwen3.7-plus` | $0.4 | $1.6 | $0.04 | $0.5 | **$60** |  |
| `hy4` | $0.834 | $2.501 | $0.042 | — | **$60** |  |
| `kimi-k3.1-pro` | $2 | $10 | $0.2 | $2 | **$60** |  |
| `muse-ember-1.1` | $0.07 | $0.35 | $0.002 | — | **$60** | 限地区 |
| `qwen3.8-flash` | $0.15 | $0.47 | $0.016 | $0.2 | **$30** |  |
| `minimax-m3.1-flash` | $0.15 | $0.6 | $0.015 | — | **$20** |  |
| `deepseek-v4.1-flash-fast` | $0.3 | $1.2 | $0.006 | — | **$20** |  |
| `glm-5.3-fast` | $2.8 | $8.8 | $0.52 | — | **$20** |  |
| `kimi-k3.1-pro-fast` | $4 | $20 | $0.4 | $4 | **$20** |  |
| `gpt-5.6-luna` | $0.2 | $1.2 | $0.02 | 分档 | **$15** |  |
| `gpt-6-luna` | $0.1 | $0.5 | $0.01 | 分档 | **$15** |  |
| `claude-haiku-5-5` | $0.1 | $0.5 | $0.01 | $0.125 | **$15** |  |
| `kimi-k3` | $3 | $15 | $0.3 | $3 | **$15** |  |
| `kimi-k3.2-flash` | $0.3 | $1.2 | $0.006 | $0.3 | **$15** |  |
| `mimo-v2.6-pro` | $0.435 | $0.87 | $0.003625 | — | **$15** |  |
| `deepseek-v4-pro` | $0.66 | $1.98 | $0.022 | — | **$15** | 峰谷×2 |
| `qwen3.8-max` | $2 | $6 | $0.25 | $2.5 | **$15** |  |
| `qwen4-max` | $1.5 | $4.5 | $0.075 | 分档 | **$15** |  |
| `grok-4.7` | $2 | $6 | $0.5 | — | **$15** |  |
| `glm-5.4` | $1.4 | $4.4 | $0.26 | — | **$15** |  |
| `minimax-m4` | $0.8 | $3.1 | $0.05 | — | **$15** |  |
| `gemini-4-argon` | $4 | $20 | $0.2 | — | **$15** |  |
| `step-5` | $1 | $2.7 | $0.1 | — | **$15** |  |
| `jev-1.14` | $0.042 | Free | — | — | **$10** | decision；64K |
| `jev-1.16` | $0.021 | Free | — | — | **$10** | decision；64K |
| `gemini-decision-1` | $0.1 | Free | — | — | **$10** | decision；262K |
| `gemini-decision-2` | $0.1 | Free | — | — | **$10** | decision；262K |
| `gpt-6-luna-decision` | $0.1 / $0.2（>272K） | Free | $0.01 / $0.02 | $0.125 / $0.25 | **$10** | decision；1.05M |
| `text-embedding-3-small` | $0.02 | — | — | — | **$10** | embedding；8K |
| `qwen3-embedding-8b` | $0.01 | — | — | — | **$10** | embedding；32K |
| `gemini-embedding-2` | $0.2 | — | — | — | **$10** | embedding；8K / 3,072 维 |

> **结构特征**：① 文本输入价区间 **$0.07（hy4-flash）→ $4（argon）**；输出 **$0.20（muse）→ $20（argon）**；② 缓存读取普遍为输入价 0.8%–20%；③ 收缓存写入费的 11 款（`gpt-*`、`claude-haiku-5-5`、`kimi-k3`、`kimi-k3.1-pro`、`qwen3.8-max`、`qwen4-max`、`qwen3.7-plus`、`qwen3.8-flash`、`gpt-6-luna-decision`、`longcat-2.5`）；④ decision / embedding 无输出费。

---

## 五、性价比测算（月等效价值 ÷ $10 月费）

| 模型 | 月额度 | 月请求（=5h×5） | 单次成本 | **性价比** |
|---|---:|---:|---:|---:|
| `hy4-flash` | **$100** | 303,500 | $0.000329 | **10.0x** |
| `deepseek-v4.1-flash` | **$100** | 216,500 | $0.000462 | **10.0x** |
| `muse-ember-1.1` | **$60** | 206,000 | $0.000291 | **6.0x** |
| `mimo-v2.6-flash` | **$60** | 150,500 | $0.000399 | **6.0x** |
| `longcat-2.5` | **$60** | 57,000 | $0.001053 | **6.0x** |
| `glm-5.3-flash` | **$60** | 31,600 | $0.001899 | **6.0x** |
| `qwen3.8-flash` | **$30** | 27,000 | $0.001111 | **3.0x** |
| `qwen3.7-plus` | **$60** | 21,550 | $0.002784 | **6.0x** |
| `deepseek-v4.1-flash-fast` | **$20** | 21,500 | $0.000930 | **2.0x** |
| `gpt-6-luna` | **$15** | 21,150 | $0.000709 | **1.5x** |
| `minimax-m3.1-flash` | **$20** | 19,400 | $0.001031 | **2.0x** |
| `claude-haiku-5-5` | **$15** | 19,250 | $0.000779 | **1.5x** |
| `mimo-v2.6-pro` | **$15** | 16,300 | $0.000920 | **1.5x** |
| `minimax-m3` | **$60** | 16,050 | $0.003738 | **6.0x** |
| `hy4` | **$60** | 13,550 | $0.004428 | **6.0x** |
| `kimi-k3.2-flash` | **$15** | 13,250 | $0.001132 | **1.5x** |
| `glm-5.3` | **$200** | 13,200 | $0.015152 | **20.0x** |
| `gpt-5.6-luna` | **$15** | 10,250 | $0.001463 | **1.5x** |
| `deepseek-v4-pro` | **$15** | 5,200 | $0.002885 | **1.5x** |
| `minimax-m4` | **$15** | 3,950 | $0.003797 | **1.5x** |
| `kimi-k3.1-pro` | **$60** | 2,940 | $0.020408 | **6.0x** |
| `qwen4-max` | **$15** | 2,315 | $0.006479 | **1.5x** |
| `step-5` | **$15** | 2,130 | $0.007042 | **1.5x** |
| `glm-5.4` | **$15** | 990 | $0.015152 | **1.5x** |
| `grok-4.7` | **$15** | 845 | $0.017751 | **1.5x** |
| `qwen3.8-max` | **$15** | 810 | $0.018519 | **1.5x** |
| `gemini-4-argon` | **$15** | 710 | $0.021127 | **1.5x** |
| `kimi-k3.1-pro-fast` | **$20** | 585 | $0.034188 | **2.0x** |
| `glm-5.3-fast` | **$20** | 525 | $0.038095 | **2.0x** |
| `kimi-k3` | **$15** | 490 | $0.030612 | **1.5x** |
| 3 款免费 | **∞** | ∞ | Free | **∞** |

> **峰谷注释**：DeepSeek 系按 **Off-Peak（空闲 / 周末）** 价测算；**工作日 Peak 时段（北京 9:00-12:00、14:00-18:00）单价 ×2**，同请求量额度消耗翻倍。
> **反推说明**：`hy4-flash` / `hy4` / `minimax-m3.1-flash` / `claude-haiku-5-5` / `minimax-m4` / `qwen4-max` / `step-5` / `glm-5.4` / `gemini-4-argon` 未公布典型 token，单次成本按 `月额度 ÷ 月请求数` 反推。

### 5.1 三档单位价值对照

| 模型档位 | Go（$10） | Plus（$40） | Teams（$20/人） |
|---|---|---|---|
| **$10 档（8 款）** | 1.0x | 1.0x（$40） | 1.5x（$15 → **0.75x**） |
| **$15 档（14 款）** | 1.5x | 1.5x（4x → **1.00x**） | 2.0x（0.67x） |
| **$20 档（4 款）** | 2.0x | 2.0x（4x → 1.00x） | 2.5x（0.63x） |
| **$30 档（1 款）** | 3.0x | 3.0x（4x → 1.00x） | 3.5x（0.58x） |
| **$60 档（8 款）** | 6.0x | 6.0x（4x）/ 4.5x（3x）/ 3.0x（2x） | 6.5x（0.54x） |
| **$100 档（2 款）** | 10.0x | 5.0x（2x → 0.50x） | 10.5x（0.53x） |
| **$200 档（1 款）** | 20.0x | 10.0x（2x → 0.50x） | 20.5x（0.51x） |

**关键结论**：

1. **Plus 不是"更便宜"，而是"能跑更久"**——4x 21 款持平、3x 4 款贵 33%、2x 5 款贵 100%。
2. **🔴 `glm-5.3` / `deepseek-v4.1-flash` / `hy4-flash` / `kimi-k3.1-pro` 均在 2x 档**：升 Plus 单位成本翻倍，**主力为它们时留在 Go**。
3. **🟢 4x 档 21 款是唯一"不亏"的升级路径**。
4. **P0 决策规则**：2x 档留 Go；4x 档且需更大额度升 Plus；3x 档仅为额度付费；多成员选 Teams。

---

## 六、厂商官方 API 定价（每百万 Token，2026-12-23 实测）

| 模型 | 输入 | 缓存读 | 输出 | 缓存写 | 上下文 | 备注 |
|---|---:|---:|---:|---:|---|---|
| **DeepSeek V4.1 Flash**（`deepseek-flash`） | **¥1.00 空闲 / ¥2.00 高峰** | ¥0.02 / ¥0.04 | **¥4.00 / ¥8.00** | - | 1M / 384K | `DeepSeek-V4.1-Flash-1017` |
| **DeepSeek V4 Pro**（`deepseek-v4-pro`） | ¥4.50 / ¥9.00 | ¥0.15 / ¥0.30 | ¥13.50 / ¥27.00 | - | 1M / 384K | `DeepSeek-V4-Pro-0813` |
| **GLM-5.4** | **¥8.00** | **¥2.00** | **¥28.00** | 限时免费 | 1M / 128K | 图片/视频/文件/文本；API 已开放 |
| GLM-5.3 | ¥8.00 | ¥2.00 | ¥28.00 | 限时免费 | 1M / 128K | 文本 |
| GLM-5.3-Flash | ¥0.80 | ¥0.23 | ¥2.80 | 限时免费 | 1M / 128K | 多模态 |
| GLM-5.3-FlashX | ¥2.00 | ¥0.57 | ¥7.00 | 限时免费 | 1M / 128K | 极速档 |
| **Kimi K3** | ¥20.00 | ¥2.00 | ¥100.00 | ¥20 / ¥40 | 1,048,576 | — |
| **Kimi K3.1 Pro** | **¥13.00** | **¥1.30** | **¥68.00** | **¥13 / ¥26** | 1,048,576 | HighSpeed ¥26/¥136 |
| Kimi K2.7 Code | ¥6.50 | ¥1.30 | ¥27.00 | — | 262,144 | HighSpeed ¥13/¥54 |
| **MiniMax M4** | **¥5.00** | **¥0.30** | **¥20.00** | - | 1M | 262K 输出；标准档 |
| MiniMax M3.1 Flash | ¥1.00 | ¥0.10 | ¥4.00 | - | 1M | 标准档 |
| MiniMax M3（≤512K） | ¥2.10 | ¥0.42 | ¥8.40 | - | 1M | 永久五折 |
| **MiMo-V2.6-Flash** | ¥1.00 | ¥0.02 | ¥2.00 | 限时免费 | 1M | 海外 $0.14/$0.28 |
| **MiMo-V2.6-Pro** | ¥3.00 | ¥0.025 | ¥6.00 | 限时免费 | 1M | 海外 $0.435/$0.87 |
| **MiMo-V2.6-Pro-UltraSpeed** | ¥30.00 | ¥0.25 | ¥60.00 | 限时免费 | 1M | Go 未上架 |

> **要点**：① **GLM-5.4 官方价与 GLM-5.3 相同**，Go 内部价也相同（$1.4/$4.4）；② **MiniMax M4 官方 ¥5/¥20/¥0.30**，Go 内部 $0.8/$3.1 接近等值；③ Go 对 GLM/Kimi 的折扣透传依旧明显（Kimi K3.1 官方 ¥13/¥68 ≈ Go $2/$10）。
> **未列出的厂商（阿里 / 腾讯 / 美团 / StepFun）官方人民币页为 JS 渲染或未提供可核表，按"未获取"处理**；其 OpenRouter 实测价见第七节。

### 6.1 Go 侧已退出 / 更名

| ID | 状态 | 替代 |
|---|---|---|
| `glm-5.2` | 已从 API / docs 移除 | `glm-5.3` / `glm-5.3-flash` |
| `kimi-k2.7-code` | **Go 侧已移除**；Zen / CC 仍保留；K2 系列 12 月底下线 | `kimi-k3` / `kimi-k3.1-pro` |
| `longcat-2.5-free` | 转付费 `longcat-2.5`（$60） | `longcat-2.5` |
| `minimax-m3.1-flash-free` | 转付费 $20 档 | `minimax-m3.1-flash` |
| `beam-free` | 退出；由 `beam-contributor` 替代（训练条款） | `beam-contributor` |
| `hy4-flash-free` | 转付费 `hy4-flash`（$100 档） | `hy4-flash` |
| `hungerg-free` | 退出 | 无 |
| `step-5-preview` | **更名** | `step-5`（现 $15 档） |
| `hy3` | **已从 Go 移除**（GOAT 仍保留） | `hy4` / `hy4-flash` |
| `hy4-preview` | **已从 Go 移除**（GOAT 仍保留） | `hy4` / `hy4-flash` |

---

## 七、OpenRouter 渠道价（2026-12-23 endpoints 实测）

> 每百万 token 美元价；`disc` = `pricing.discount`（已是折后实付价，原价 = 折后 ÷ (1 − disc)）。**渠道数与最低位逐日变化，不可跨日沿用。**

| 模型 | 渠道数 | 最低输入 | 最低输出 | 最低缓存读 |
| :--- | :--: | :--- | :--- | :--- |
| **deepseek/deepseek-v4.1-flash-1214** | 66 | **$0.02**（Relace） | **$0.08**（PrimaLabs） | **$0**（Fireworks） |
| **deepseek/deepseek-v4.1-flash** | 30 | **$0.03**（Relace） | **$0.2**（Relace） | **$0.002**（CoreWeave） |
| **deepseek/deepseek-v4-pro** | 10 | **$0.888188**（Relace） | **$1.5082**（Relace） | **$0.074849**（StreamLake d0.48） |
| **z-ai/glm-5.3** | 52 | **$0.0698**（Relace） | **$1.1**（Fireworks） | **$0.0001**（Cloudflare） |
| **z-ai/glm-5.4** | 12 | **$1.2**（PrimeIntellect） | **$4**（PrimeIntellect） | **$0.18**（Mistral） |
| **z-ai/glm-5.3-flash** | 47 | **$0.0375**（Fireworks） | **$0.125**（Fireworks） | **$0.0075**（Fireworks） |
| **z-ai/glm-5.3-flashx** | 1 | **$0.37**（Z.AI） | **$1.25**（Z.AI） | **$0.075**（Z.AI） |
| **moonshotai/kimi-k3** | 31 | **$0.153**（Wafer） | **$7.5**（Fireworks） | **$0.118**（InferenceNet） |
| **moonshotai/kimi-k3.1-pro** | 47 | **$0.2298**（Wafer） | **$5**（Fireworks） | **$0.05**（Sail Research） |
| **moonshotai/kimi-k2.7-code** | 7 | **$0.6**（CoreWeave） | **$3**（CoreWeave） | **$0.12**（CoreWeave） |
| **minimax/minimax-m4** | 3 | **$0.8**（Modal） | **$3.1**（Modal） | **$0.05**（Modal） |
| **minimax/minimax-m3.1-flash** | 11 | **$0.09**（ModelRun） | **$0.39**（Venice d0.35） | **$0.0075**（ModelRun） |
| **minimax/minimax-m3** | 7 | **$0.224**（DeepInfra） | **$0.88**（DeepInfra） | **$0.0448**（DeepInfra） |
| **xiaomi/mimo-v2.6-flash** | 4 | **$0.126**（Inworld d0.1） | **$0.252**（Inworld） | **$0.0027**（Inworld） |
| **xiaomi/mimo-v2.6-pro** | 4 | **$0.3655**（Inworld d0.15） | **$0.7395**（Inworld） | **$0.00306**（Inworld） |
| **qwen/qwen3.8-max-0902** | 2 | **$2**（Alibaba） | **$6**（Alibaba） | **$0.25**（Alibaba） |
| **qwen/qwen3.8-flash** | 2 | **$0.15**（Alibaba） | **$0.47**（Alibaba） | **$0.016**（Alibaba） |
| **qwen/qwen3.7-plus** | 2 | **$0.32**（Alibaba） | **$1.28**（Alibaba） | **$0.064**（Alibaba） |
| **qwen/qwen4-max** | 2 | **$1.425**（Alibaba d0.05） | **$4.275**（Alibaba） | **$0.07125**（Alibaba） |
| **qwen/qwen4-35b-a3b** | 17 | **$0.02**（Venice d0.5） | **$0.144**（Darkbloom） | **$0.0012**（Darkbloom） |
| **qwen/qwen3.8-27b** | 24 | **$0.035**（Darkbloom） | **$1.05**（StreamLake d0.65） | **$0.0175**（Darkbloom） |
| **tencent/hy4** | 3 | **$0.417**（Tencent d0.5） | **$1.2505**（Tencent） | **$0.021**（Tencent） |
| **tencent/hy4-flash** | 6 | **$0.0195**（Featherless d0.75） | **$0.07175**（Featherless） | **$0.001025**（Featherless） |
| **stepfun/step-5** | 2 | **$1**（Together） | **$2.7**（Together） | **$0.1**（Together） |
| **amazon/ergo-1.0** | 12 | **$0.85**（Chutes） | **$2.65**（Chutes） | **$0.028475**（Chutes） |
| **inclusionai/ling-3.1-flash** | 1 | **$0.075**（Ant Digital d0.75） | **$0.225**（Ant Digital） | **$0.015**（Ant Digital） |
| **inclusionai/lingsante-3.1-air-vl** | 1 | **$0.12**（DeepInfra） | **$0.36**（DeepInfra） | **$0.024**（DeepInfra） |
| **subquadratic/subq-savant-1.5** | 1 | **$0.05**（Subquadratic） | **$0.25**（Subquadratic） | **$0.005**（Subquadratic） |
| **meta/muse-ember-1.1** | 2 | **$0.07**（Meta） | **$0.35**（Meta） | **$0.002**（Meta） |

- **DeepSeek 渠道价**：最新快照 `deepseek-v4.1-flash-1214`（66 家渠道）输入 **$0.02**、输出 **$0.08**、缓存 **$0**；`deepseek-v4-pro` 最低 **$0.888188 / $1.5082 / $0.074849**，较上一轮明显回升（Baidu 深折已退）。
- **`glm-5.3` 缓存最低 $0.0001（Cloudflare）**，输出最低 **$1.10（Fireworks）**，渠道 52 家。
- **`minimax-m3.1-flash`**：输入 $0.09（ModelRun）、输出 $0.39（Venice，disc 0.35）、缓存 $0.0075。
- **`hy4-flash` 渠道 6 家**：Featherless 折后 **$0.0195/$0.07175/$0.001025**，远低于 Go 内部价 $0.07/$0.281；`hy4-preview` 已无 endpoints。

---

## 八、模型评分（Artificial Analysis，08-18 快照）

| 模型 | 智能 | Agentic | 性价比 | 评分定位 |
|---|---:|---:|---:|---|
| `kimi-k3` | **59.70** | 54.26 | 1.5x | Go 内智能第一，但 490 次/月 |
| `glm-5.3` | 59.51 | **59.10** | **20.0x** | Agentic 第一、性价比第一 |
| `qwen3.8-max` | 58.08 | 58.40 | 1.5x | Agentic 第二 |
| `glm-5.3-flash` | **57.5** | — | 6.0x | 多模态 + 1M |
| `deepseek-v4-pro` | 53.20 | 49.56 | 1.5x | 深度推理 |
| `gpt-5.6-luna` | 52.32 | 46.90 | 1.5x | 第一梯队 |
| `minimax-m3` | 45.40 | 36.1 | 6.0x | $60 中上 |
| `qwen3.7-plus` | 39.4 | 20.7 | 6.0x | 中下 |
| 其余 22 款（GLM-5.4 / MiniMax M4 / Hy4 Flash / Step 5 / K3.1 Pro / GLM-5.3 Fast 等） | — | — | 1.5–10.0 | AA 未收录 |

> 参照：Claude Opus 5 = 63.05/59.17，GPT-5.6 Sol = 60.93/57.78，Claude Fable 5 = 62.07/56.59（均非 Go 模型）。

**评分洞察**：
1. **AA 快照停在 08-18**；`glm-5.3` 仍是唯一"评分 + 性价比"双高项（20.0x）。
2. **`kimi-k3` 智能第一但仅 490 次/月**，不适合批量。
3. **$100 档现有两款**：`deepseek-v4.1-flash`（10.0x，通用）与 `hy4-flash`（10.0x，303,500 次/月）——**后者是请求量天花板**。
4. **$15 档新增 GLM-5.4 / MiniMax M4**：评分未收录，但单价与 GLM-5.3 相同，**1.5x 档适合"高质量、低频"**。

---

## 九、现行结论

1. **Go 目录 41 ID**：33 文本（30 付费 + 3 免费）+ 5 decision + 3 embedding；Console 33 行，两源一致。
2. **额度是"月度美元 + 比例窗口"**：5h 20%、周 50%、月 100%，**共享单池不可相加**。
3. **Plus 上限 4x**：4x 21 款持平、3x 4 款贵 33%、2x 5 款贵 100%；**无 5x**。
4. **Teams 是加数**：$15 档 0.67x，$200 档 0.51x。
5. **`glm-5.3` $200 维持**，20.0x 全目录第一；**`hy4-flash` $100/10.0x**，请求量 303,500/月。
6. **`step-5` 回到 $15 档（4x）**：5h 426 次，性价比 1.5x；上一轮 $60 档撤销。
7. **`hy3` / `hy4-preview` / `muse-spark-1.2/1.3-contributor` 已退出 Go**；`muse-ember-1.1` 转付费 $60。
8. **新增 7 款**：`deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`（$20）、`kimi-k3.2-flash`（$15）、`muse-ember-1.1`（$60）、`gemini-decision-2`、`jev-1.16`（$10）。
9. **免费层 3 款**：`beam-contributor`、`iceman-contributor-free`（训练换免费）、`subq-savant-1.4-free`（不训练、4.19M、限地区）。
10. **Kimi K2 系列 12 月底下线**：Go 早已移除 K2.7 Code；Zen / CC 仍保留。
11. **OpenRouter 渠道价**：V4.1 Flash 1214 输出最低 $0.08、缓存 $0；V4 Pro 回升至 $0.888/$1.508/$0.0748；Hy4 Flash 折后 $0.0195/$0.07175。
12. **OpenRouter 目录 488 款**（free 14 / batch 94 / 别名 30），新增 Claude Opus/Sonnet 5.6、GPT-6.2 Cyber、SubQ 1.5、Gemini Helium、Mistral 5 等。

## 十、推荐配置（评分 + 性价比 + 数据条款）

### 10.1 Claude Code（四层）

| 层 | 推荐 | 理由 |
|---|---|---|
| Fable（总规划） | **`glm-5.3-flash`**（1M，6.0x） | 57.5 + 多模态 + $60 |
| Opus（深度推理） | **`glm-5.3`**（$200，20.0x） | Agentic 第一；`glm-5.4` 作新旗舰备选 |
| Sonnet（主力开发） | **`kimi-k3.1-pro`**（1M，6.0x） | $2/$10，588 次/5h |
| Haiku（辅助） | **`hy4-flash`**（$100，10.0x） | 60,700 次/5h，1M |

### 10.2 oh-my-opencode-slim

| Agent | 推荐 | 备选 |
|---|---|---|
| Orchestrator | `glm-5.3-flash` | `glm-5.4` / `kimi-k3` |
| Oracle | `glm-5.3` | `glm-5.4` / `qwen3.8-max` / `minimax-m4` |
| Librarian | `hy4-flash` | `mimo-v2.6-flash` / `longcat-2.5` |
| Explorer | `hy4-flash` | `mimo-v2.6-flash` / `glm-5.3-flash` |
| Designer | `kimi-k3.1-pro` | `minimax-m4` / `minimax-m3` |
| Fixer | `kimi-k3.1-pro` | `minimax-m4` / `glm-5.3-flash` |
| Council | `kimi-k3` + `glm-5.3` + `kimi-k3.1-pro` | 平衡：`glm-5.3-flash` + `kimi-k3.1-pro` + `glm-5.4` |

### 10.3 使用原则（70/15/10/5）

- **70% 日常开发**：`kimi-k3.1-pro`（6.0x，1M）/ `minimax-m4`（$15，262K 输出）
- **15% 架构与推理**：`glm-5.3-flash`（57.5，6.0x）；`glm-5.3` / `glm-5.4` 留关键决策
- **10% 搜索与日志**：`hy4-flash`（$100，60,700 次/5h）/ `mimo-v2.6-flash` / `longcat-2.5`
- **5% 疑难**：`kimi-k3`（490 次/月）/ `glm-5.3` / `qwen3.8-max`
  - DeepSeek 错峰：工作日 UTC 01–04、06–10 单价 ×2，周末全天空闲价。
- **升档判断**：2x 档留 Go；4x 档需额度升 Plus；3x 档仅付费；多成员选 Teams。