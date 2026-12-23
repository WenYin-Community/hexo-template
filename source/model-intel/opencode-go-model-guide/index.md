---
title: OpenCode Go 模型配置指南（2026-12-23 实测）
date: 2026-12-23
---

Go 套餐 41 个模型 ID（33 文本 + 5 decision + 3 embedding）的清单口径、端点归属、倍率与配置推荐。数据抓取日 **2026-12-23**。

[← 返回「模型情报」合集](/model-intel/)

---

> 版本：**2026-12-23**（数据抓取日 2026-12-23）
> 适用：Claude Code · OpenCode Go · oh-my-opencode-slim · Linux · FreeBSD · Docker · Kubernetes · Rust · Go · Python · 网络设备运维
> ⚠️ 本版**只保留现行有效口径**。模型清单、额度与价格每次以官方清单 API diff 复核。

## OpenCode Go 模型列表

**数据来源**：OpenCode Go 官方文档（[opencode.ai/docs/go](https://opencode.ai/docs/go/)，**2026-12-23 抓取**）与 **Console Go 页 opencode.ai/console/go（公开页）**、清单 API `GET https://opencode.ai/inference/go/v1/models`、各厂商官方 API 定价。智能/Agentic = Artificial Analysis 智能指数 / Agentic 指数（AA 已移除编码指数，沿用 08-18 快照；另有 Command Code GOAT 页 "Intelligence" 单列，**与 AA 快照不同标度、不可混用**）。
**清单口径**：清单 API **41 个 ID** = **33 款文本模型（30 付费 + 3 免费）+ 5 款 decision 模型 + 3 款 embedding 模型**；Console Go 页 Limits Tab 显示 **33 行**，**与 API 的 33 款文本逐款一致**。
**额度口径**：**付费模型共用一个额度池**，官方原话「The paid models you use on Go **share one allowance**」「**Switching models draws from the same allowance**」，Console 现表述为「**All Go models draw on the same limits**」；**每个模型公布的额度是"只使用该模型"时的分母**。窗口为 **5 小时 = 月度额度 20%**（**自首次使用起算 5 小时**）、**每周 = 50%**（每周一 00:00 UTC 重置）、**每月 = 100%**（随付费周期重置）。
> ⚠️ **逐模型「Monthly limit」不可相加**。官方举例：**在 $15 档模型上花掉 $1.50 = 用了 10% 月额度；在 $60 档模型上花掉 $6 同样 = 10%**。
> **Go 侧现行档位共 7 档（按模型分配，12-23 API 实测）**：**$10 / $15 / $20 / $30 / $60 / $100 / $200**。其中 **$10 仅用于 3 款 decision + 3 款 embedding**（官方原文：这些模型「come at list price, with no Go discount」，月额度等于月费：**Go $10 / Plus $40 / Teams $15**）；文本模型分 **$15 / $20 / $30 / $60 / $100 / $200** 六档。
**订阅与免费模型**：Go 订阅管理已并入 OpenCode Zen 控制台；免费模型为 Zen 的独立 `-free` 端点，**不自动回落、需手动切换模型 ID**。**Go / Go Plus 均限于单成员 workspace**（带 Go 订阅的 workspace 无法邀请成员）。
**限时免费（现行 3 款，均为 ∞ 额度）**：`beam-contributor`（**训练数据用于改进：是**、**限地区**、30 天留存）、`iceman-contributor-free`（**训练数据用于改进：是**、Not ZDR、1.05M）、`subq-savant-1.4-free`（**4.19M 上下文 / 输出**、Not ZDR、不训练、**限地区**；Subquadratic）。**`muse-ember-1.1-free` 已转为付费档 `muse-ember-1.1`（$60）**；`muse-spark-1.2/1.3-contributor` 已退出 Go。
> ⚠️ **`glm-5.3` 的 $200 维持不变**（Plus $400、Teams $205），仍为文本最高性价比档（20.0x）。
> ⚠️ **`gemini-4-argon` 已恢复全价且额度下调**：单价 **$4 / $20 / $0.20**，月额度 **$15**（Plus $60、Teams $20），5h 请求 **142** 次，性价比 **1.5x**。
> ⚠️ **`hy4-flash` 已由免费转付费，且直接进入 $100 档**：$0.07/$0.281/$0.003、月额度 **$100**、5h **60,700 次**，是 Go 侧请求量最高的付费模型。
> ⚠️ **`step-5` 额度回落至 $15 档（4x）**：单价仍为 $1/$2.7/$0.1，5h 请求 426 次（Plus 1,700）；上一轮的 $60 档已撤销。
> ⚠️ **本轮新增 6 款付费模型**：`deepseek-v4.1-flash-fast`（$20）、`glm-5.3-fast`（$20）、`kimi-k3.1-pro-fast`（$20）、`kimi-k3.2-flash`（$15）、`muse-ember-1.1`（$60，由免费转付费）、`jev-1.16`（$10 decision）；另新增 `gemini-decision-2`（$10 decision）。
> ⚠️ **`GLM-5.4` 已进入 Go**：$1.4/$4.4/$0.26、月额度 **$15**、1M 上下文 / 131K 输出、1M 多模态；官方 API 价与 GLM-5.3 相同（¥8/¥28/缓存 ¥2）。
> ⚠️ **`MiniMax M4` 已进入 Go**：$0.8/$3.1/$0.05、月额度 **$15**、1M 上下文 / **262K 输出**，同时支持 Chat Completions 与 Messages。

> ⚠️ **docs/go 现行结构**：官方页保留 **5 张表**（套餐表、客户端 Session support、客户端 Status、字段说明、Model / Data retention），并含 **Decision models / Embedding models 两节**；逐模型价目表、请求数表、端点表指向 **Console Go 页** `opencode.ai/console/go`（**公开页，无需登录**）。
> 🔑 **首选数据源 = 清单 API**：`GET https://opencode.ai/inference/go/v1/models` 单次返回 `cost.text.{input,output}.price`、`cost.text.input.cache.{read,write}`、**`go.monthly_usage.{go,go-plus,go-teams}`**、`go.zdr` / `go.training` / `go.limited_regions`、`limit.context` / `limit.output`、`capabilities.reasoning.effort`、`cost.multipliers`。**逐模型价目与额度一律以 API 为准**。
> 🔑 **官方正文明确的现行规则**：① **Token prices 为每 1M tokens，Go / Go Plus / Go Teams 三档完全相同**；② **5 小时窗口 = 月额度 20%**，**每周窗口 = 50%，每周一 00:00 UTC 重置**；③ **Go / Go Plus 仅覆盖订阅者本人与 workspace API keys**；④ **Go Teams $20/成员/月、2 成员起（最低 $40/月）**，第二个席位覆盖下一个加入的成员不再收费，期中加入者收 $20 并获全额月度额度，**服务账号不被覆盖**；⑤ 达限额后可切免费模型或开启 **Extra Usage** 走 Console credits；⑥ 响应头 `opencode.allowance` 回报本次请求计入的额度；⑦ **可用 workspace credit 支付 Go 订阅/续费/升级**；⑧ **Decision / embedding 请求无需 `x-opencode-session`**。

### Go 三档订阅结构（Go $10 / Go Teams $20·成员 / Go Plus $40）

| 计划 | 月费 | 官方定位 | 模型清单 |
|---|---|---|---|
| **Go** | **$10** | Lower-cost access to the models below | 同一份清单（33 款文本 + 8 款 decision/embedding） |
| **Go Plus** | **$40** | **Higher usage limits** across the models below | 同上 |
| **Go Teams** | **$20 / 成员 / 月** | **Every member gets their own limits, $5/month higher than Go on every model** | 同上 |

> 🔑 **三档的 Token 单价完全相同**（官方原话「Token pricing is the same for Go and Go Plus」）——**Plus / Teams 买的是额度上限，不是更便宜的单价**。
> 🔑 **Go Teams**：**逐模型额度 = Go 档 + $5**（如 DeepSeek V4.1 Flash $100 → $105、GLM-5.3-Flash $60 → $65、Kimi K3 $15 → $20），**每成员独立计额**。
> **额度结构**：5 小时 = 月度上限 20%、每周 = 50%、每月 = 100%。**Go / Go Plus 仅限单成员 workspace**。

**逐模型额度倍率（Plus ÷ Go）**——12-23 API 实测，30 款付费文本模型分 **2x / 3x / 4x** 三档，3 款免费不分档：

| 倍率 | 款数 | 模型 | Go → Plus → Teams 月额度 |
|---|---|---|---|
| **4x** | **21** | `deepseek-v4-pro`、`glm-5.4`、`grok-4.7`、`gpt-5.6-luna`、`gpt-6-luna`、`claude-haiku-5-5`、`kimi-k3`、`kimi-k3.2-flash`、`mimo-v2.6-pro`、`minimax-m4`、`qwen3.8-max`、`qwen4-max`、`gemini-4-argon`、`step-5`（均 $15→$60）、`minimax-m3.1-flash`、`deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`（$20→$80）、`muse-ember-1.1`、`hy4`、`longcat-2.5`（$60→$240） | 与 Go 同倍率放大 |
| **3x** | **4** | `glm-5.3-flash`、`minimax-m3`、`qwen3.7-plus`（$60→$180）、`qwen3.8-flash`（$30→$90） | 贵 33% |
| **2x** | **5** | `glm-5.3`（$200→$400）、`deepseek-v4.1-flash`、`hy4-flash`（$100→$200）、`kimi-k3.1-pro`、`mimo-v2.6-flash`（$60→$120） | 贵 100% |
| 免费 | 3 | `beam-contributor`、`iceman-contributor-free`、`subq-savant-1.4-free` | ∞ → ∞ |

> ⚠️ **算账结论（Plus $40 vs Go $10，价格 4 倍）**：
> - **上限就是 4x，没有任何文本模型超过 4x**——**Plus 最好只能做到"单位成本持平"**。**4x 的 21 款 = 持平**，**3x 的 4 款贵约 33%**，**2x 的 5 款贵 100%**。
> - **Plus 的真正卖点是额度天花板，不是单价**。
>
> **算账结论（Teams $20·成员 vs Go $10，价格 2 倍）**：
> - **Teams 单位价值恒为 0.51x–0.67x**：$15 档 → 0.67x；$20 档 → 0.63x；$30 档 → 0.58x；$60 档 → 0.54x；$100 档 → 0.53x；$200 档 → 0.51x。
> - **单看额度，Teams 一定不如"每人各买一份 Go"**；Teams 的价值只在"一张账单 + 统一隐私/区域管控 + 每成员独立额度"。
>
> **P0 选型建议**：① 单人主力 → **Go $10**；② 团队需要统一账单/隐私 → **Teams $20·成员**；③ 大项目防撞墙 → **Plus $40**，优先 4x 档；④ **不要为了"更便宜"买 Plus**。

### Go 逐模型价目与额度（41 款全表，12-23 API 实测）

> 全部字段取自 `GET https://opencode.ai/inference/go/v1/models` 的 `cost` / `go` / `limit` 节点。**Token 单价三档完全相同**。

| 模型 ID | Input /1M | Output /1M | Cache read | Cache write | Go 月额度 | 5h 请求 | 上下文 | 输出上限 | ZDR |
|---|---|---|---|---|---|---|---|---|---|
| `beam-contributor` | Free | Free | Free | — | **∞** | ∞ | 1,048,576 | 131,072 | — |
| `iceman-contributor-free` | Free | Free | Free | — | **∞** | ∞ | 1,048,576 | 131,072 | 🔺训练 |
| `subq-savant-1.4-free` | Free | Free | Free | — | **∞** | ∞ | 4,194,304 | 4,194,304 | — |
| `glm-5.3` | $1.4 | $4.4 | $0.26 | — | **$200** | 2,640 | 1,000,000 | 131,072 | ✅ |
| `deepseek-v4.1-flash` | $0.15 | $0.6 | $0.003 | — | **$100** ⏫峰谷 | 43,300 | 1,000,000 | 384,000 | ✅ |
| `hy4-flash` | $0.07 | $0.281 | $0.003 | — | **$100** | 60,700 | 1,048,576 | 65,536 | ✅ |
| `mimo-v2.6-flash` | $0.14 | $0.28 | $0.0028 | — | **$60** | 30,100 | 1,048,576 | 131,072 | ✅ |
| `longcat-2.5` | $0.3 | $1.2 | $0.006 | $0 | **$60** | 11,400 | 1,000,000 | 262,144 | ✅ |
| `glm-5.3-flash` | $0.15 | $0.5 | $0.03 | — | **$60** | 6,320 | 1,000,000 | 131,072 | ✅ |
| `minimax-m3` | $0.3 | $1.2 | $0.06 | — | **$60** | 3,210 | 1,000,000 | 131,072 | ✅ |
| `qwen3.7-plus` | $0.4 | $1.6 | $0.04 | $0.5 | **$60** | 4,310 | 1,000,000 | 65,536 | ✅ |
| `hy4` | $0.834 | $2.501 | $0.042 | — | **$60** | 2,710 | 1,048,576 | 65,536 | ✅ |
| `kimi-k3.1-pro` | $2 | $10 | $0.2 | $2 | **$60** | 588 | 1,048,576 | 1,048,576 | ✅ |
| `muse-ember-1.1` | $0.07 | $0.35 | $0.002 | — | **$60** | 41,200 | 1,048,576 | 270,000 | — |
| `qwen3.8-flash` | $0.15 | $0.47 | $0.016 | $0.2 | **$30** | 5,400 | 1,000,000 | 131,072 | ✅ |
| `minimax-m3.1-flash` | $0.15 | $0.6 | $0.015 | — | **$20** | 3,880 | 1,000,000 | 524,288 | ✅ |
| `deepseek-v4.1-flash-fast` | $0.3 | $1.2 | $0.006 | — | **$20** | 4,300 | 1,000,000 | 384,000 | ✅ |
| `glm-5.3-fast` | $2.8 | $8.8 | $0.52 | — | **$20** | 105 | 1,000,000 | 131,072 | ✅ |
| `kimi-k3.1-pro-fast` | $4 | $20 | $0.4 | $4 | **$20** | 117 | 1,048,576 | 1,048,576 | ✅ |
| `gpt-5.6-luna` | $0.2 | $1.2 | $0.02 | 30m $0.25 / 12h $0.5 | **$15** | 2,050 | 1,050,000 | 128,000 | — |
| `gpt-6-luna` | $0.1 | $0.5 | $0.01 | 30m $0.125 / 12h $0.25 | **$15** | 4,230 | 1,050,000 | 128,000 | — |
| `claude-haiku-5-5` | $0.1 | $0.5 | $0.01 | $0.125 | **$15** | 3,850 | 1,000,000 | 128,000 | — |
| `kimi-k3` | $3 | $15 | $0.3 | $3 | **$15** | 98 | 1,048,576 | 1,048,576 | ✅ |
| `kimi-k3.2-flash` | $0.3 | $1.2 | $0.006 | $0.3 | **$15** | 2,650 | 1,048,576 | 1,048,576 | ✅ |
| `mimo-v2.6-pro` | $0.435 | $0.87 | $0.003625 | — | **$15** | 3,260 | 1,048,576 | 131,072 | ✅ |
| `deepseek-v4-pro` | $0.66 | $1.98 | $0.022 | — | **$15** ⏫峰谷 | 1,040 | 1,000,000 | 384,000 | ✅ |
| `qwen3.8-max` | $2 | $6 | $0.25 | $2.5 | **$15** | 162 | 1,000,000 | 131,072 | ✅ |
| `qwen4-max` | $1.5 | $4.5 | $0.075 | 5m $1.875 / 1h $3 | **$15** | 463 | 1,000,000 | 262,144 | ✅ |
| `grok-4.7` | $2 | $6 | $0.5 | — | **$15** | 169 | 500,000 | 500,000 | — |
| `glm-5.4` | $1.4 | $4.4 | $0.26 | — | **$15** | 198 | 1,000,000 | 131,072 | ✅ |
| `minimax-m4` | $0.8 | $3.1 | $0.05 | — | **$15** | 790 | 1,000,000 | 262,144 | ✅ |
| `gemini-4-argon` | $4 | $20 | $0.2 | — | **$15** | 142 | 1,048,576 | 65,536 | — |
| `step-5` | $1 | $2.7 | $0.1 | — | **$15** | 426 | 1,000,000 | 65,536 | ✅ |
| `jev-1.14` | $0.042 | Free | — | — | **$10** | — | 64,000 | — | ✅ |
| `jev-1.16` | $0.021 | Free | — | — | **$10** | — | 64,000 | — | ✅ |
| `gemini-decision-1` | $0.1 | Free | — | — | **$10** | — | 262,144 | — | — |
| `gemini-decision-2` | $0.1 | Free | — | — | **$10** | — | 262,144 | — | — |
| `gpt-6-luna-decision` | $0.1 / $0.2（>272K） | Free | $0.01 / $0.02 | $0.125 / $0.25 | **$10** | — | 1,050,000 | 128,000 | — |
| `text-embedding-3-small` | $0.02 | — | — | — | **$10** | — | 8,192 | — | — |
| `qwen3-embedding-8b` | $0.01 | — | — | — | **$10** | — | 32,768 | — | — |
| `gemini-embedding-2` | $0.2 | — | — | — | **$10** | — | 8,192 | 3,072 dim | — |

> **标记说明**：**⏫峰谷** = 工作日 **01:00–04:00 与 06:00–10:00 UTC** 单价 **×2**（`deepseek-v4-pro`、`deepseek-v4.1-flash`）。
> **ZDR**：✅ = `go.zdr=true`；**🔺训练** = `go.training=true`（`iceman-contributor-free`、`beam-contributor` 两款）。
> **Cache write 分档**：`gpt-5.6-luna` / `gpt-6-luna` 按 30m / 12h；`qwen4-max` 按 5m / 1h；`longcat-2.5` 写入 $0。
> **Decision / embedding 额度**：**Go $10 / Plus $40 / Teams $15**，与文本模型同池计算。
> **上下文与输出**：最长上下文 **`subq-savant-1.4-free` 4,194,304**；其次 `gpt-5.6/6-luna` **1,050,000**；最长输出 `kimi-k3` / `kimi-k3.1-pro` / `kimi-k3.2-flash` **1,048,576**（与 `subq-savant-1.4-free` 并列）；最短上下文为 embedding 的 8K 与 `jev-1.14/1.16` 64K。**`muse-ember-1.1` 为 1,048,576 / 270,000。**
> **已退出**：`hy3`、`hy4-preview`、`muse-spark-1.2/1.3-contributor`、`muse-ember-1.1-free`（转付费）；**新增** `deepseek-v4.1-flash-fast`、`glm-5.3-fast`、`kimi-k3.1-pro-fast`、`kimi-k3.2-flash`、`gemini-decision-2`、`jev-1.16`。

### 高级推理模型

| 模型 | 定位 | 智能/Agentic | 上下文 | 月额度 | 性价比 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| GLM-5.3 | 编码+网络安全旗舰（743B，CyberGym 领先） | **59.51/59.10**¹ | 1M | **$200**（Plus $400，2x） | **20.0x**（Plus 10.0x） |
| **GLM-5.4** | **智谱新一代旗舰（Loop Transformer、视觉理解）；$15 档** | AA 未收录 | 1M | **$15**（Plus $60，4x） | **1.5x**（单价与 GLM-5.3 同） |
| **GLM-5.3-Flash** | 多模态 + 1M + $60 档，智能 57.5 | **57.5**³ | 1M | $60 | **6.0x**（Plus 4.5x / 3x） |
| **Kimi K3.1 Pro** | K3 升级档（$2/$10，低于 K3 的 $3/$15） | AA 未收录 | 1M | **$60**（Plus $120，2x） | **6.0x**（Plus 3.0x） |
| **MiniMax M4** | **MiniMax 新一代（$0.8/$3.1、262K 输出、1M）** | AA 未收录 | 1M | **$15**（Plus $60，4x） | **1.5x** |
| Kimi K3 | 旗舰推理（智能第一，**仅 490 次/月**） | **59.70/54.26** | 1M | $15 | 1.5x |
| DeepSeek V4 Pro（官方 `DeepSeek-V4-Pro-0813`） | 深度推理（**继续在役**） | 53.20/49.56 | 1M | $15 | 1.5x |
| MiMo-V2.6-Pro | MiMo 旗舰（2026-09-21 上线） | AA 未收录 | 1.05M | $15 | 1.5x |
| GPT 5.6 Luna | OpenAI 低成本旗舰 | 52.32/46.90 | 1.05M | $15 | 1.5x |
| **GPT 6 Luna** | OpenAI 最新低成本档；$0.10/$0.50/$0.01 | AA 未收录 | 1.05M | $15 | **1.5x** |
| Qwen3.8 Max | 阿里旗舰（Agentic 第二） | 58.08/58.40 | 1M | $15 | 1.5x |
| **Qwen4 Max** | 阿里新一代旗舰；缓存写分档 | AA 未收录 | 1M | $15 | 1.5x |
| Grok 4.7 | xAI 旗舰（Go 内唯一 Grok） | AA 未收录 | 500K | $15 | 1.5x |
| **Step 5**（原 `step-5-preview`） | StepFun 旗舰；426 次/5h | AA 未收录 | 1M | **$15**（Plus $60，4x） | **1.5x** |
| DeepSeek V4.1 Flash（`DeepSeek-V4.1-Flash-1017`） | DeepSeek 主力旗舰 | AA 未收录 | 1M | **$100**（Plus $200，2x） | **10.0x** |
| **Hy4 Flash** | **腾讯轻量档转付费；$100 档、60,700 次/5h** | AA 未收录 | 1M | **$100**（Plus $200，2x） | **10.0x** |
| **`glm-5.3-fast`** | 智谱极速档；$2.8/$8.8、105 次/5h | AA 未收录 | 1M | **$20**（Plus $80，4x） | **2.0x** |
| **`kimi-k3.2-flash`** | Kimi 新轻量档；2,650 次/5h、1M 输出 | AA 未收录 | 1M | **$15**（Plus $60，4x） | **1.5x** |
| **`deepseek-v4.1-flash-fast`** | DeepSeek 高吞吐档；4,300 次/5h | AA 未收录 | 1M | **$20**（Plus $80，4x） | **2.0x** |

¹ GLM-5.3 AA 08-18 快照：智能 59.51、**Agentic 59.10（Go 内最高）**；权重 2026-08-28 开源（MIT）。³ GLM-5.3-Flash 的 AA 值由 Command Code GOAT 页披露，**异口径**。
> ⚠️ **`gemini-4-argon` 已降至 $15 档**：单价 $4/$20/$0.20、5h 142 次、性价比 **1.5x**；留存 55 天。

### Coding 模型

| 模型 | 定位 | 智能/Agentic | 上下文 | 月额度 | 性价比 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Kimi K3.1 Pro | 编码 Agent 升级档（1M） | AA 未收录 | 1M | **$60** | **6.0x** |
| MiniMax M3 | 综合开发（$60 档 Agentic 最高） | 45.40/36.1 | 1M | $60 | **6.0x** |
| Qwen3.7 Plus | 综合开发 | 39.4/20.7 | 1M | $60 | **6.0x** |
| LongCat 2.5 | 美团新一代；1.6T / 48B 激活、262K 输出 | AA 未收录 | 1M | $60 | **6.0x** |
| MiniMax M4 | 新一代综合开发（262K 输出） | AA 未收录 | 1M | $15 | 1.5x |

> ⚠️ **Kimi K2.7 Code 已自 Go 下架**（K2 系列 12 月底全线下线）；Zen / CommandCode 仍保留。

### 快速辅助模型

| 模型 | 定位 | 智能/Agentic | 上下文 | 月额度 | 性价比 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Hy4 Flash** | **腾讯轻量档；60,700 次/5h（Go 内最高）、1M** | AA 未收录 | 1M | **$100**（Plus $200，2x） | **10.0x** |
| GLM-5.3-Flash | 多模态视觉辅助（6,320 次/5h） | 57.5 | 1M | **$60**（Plus **$180**，3x） | **6.0x** |
| MiMo-V2.6-Flash | MiMo 轻量档；30,100 次/5h | AA 未收录 | 1.05M | $60 | **6.0x** |
| DeepSeek V4.1 Flash | DeepSeek 主力旗舰 | AA 未收录 | 1M | **$100**（Plus $200，2x） | **10.0x** |
| LongCat 2.5 | 高请求量通用（11,400 次/5h，262K 输出） | AA 未收录 | 1M | $60（Plus $240，4x） | **6.0x** |
| **`muse-ember-1.1`** | **Meta Muse Ember 1.1（$60 档，41,200 次/5h）；1M / 270K、限地区** | AA 未收录 | 1M | **$60**（Plus $240，4x） | **6.0x** |
| **`beam-contributor`** | **Reflection Contributor 档；训练换免费、限地区、30 天留存** | AA 未收录 | 1M | **免费（Unlimited）** | 免费 |
| **`iceman-contributor-free`** | Contributor 档；1.05M；训练换免费 | AA 未收录 | 1M | **免费（Unlimited）** | 免费 |
| **`minimax-m3.1-flash`** | MiniMax 轻量档；1M / **512K 输出** | AA 未收录 | 1M | **$20**（Plus $80，4x） | **2.0x** |
| Qwen3.8 Flash | 阿里高性价比辅助（5,400 次/5h） | AA 未收录 | 1M | $30 | **3.0x** |
| **Claude Haiku 5.5** | Anthropic 低成本档；留存 30 天 | AA 未收录 | 1M | **$15**（Plus $60，4x） | 1.5x |
| **Gemini 4 Argon** | Google 旗舰；$4/$20/$0.20；留存 55 天 | AA 未收录 | 1M | **$15**（Plus $60，4x） | 1.5x |
| **GLM-5.4** | 新一代多模态旗舰；198 次/5h | AA 未收录 | 1M | **$15**（Plus $60，4x） | 1.5x |

> **性价比口径**：官方直接给出月额度，故「性价比 ≡ 月额度 ÷ $10」。`claude-haiku-5-5` / `gemini-4-argon` / `hy4` / `minimax-m3.1-flash` / `qwen4-max` / `glm-5.4` / `minimax-m4` 的典型 token 口径未公布，单次成本只能反推。

### 模型评分参照（Artificial Analysis，08-18 快照）

智能指数 / Agentic 指数，artificialanalysis.ai 独立评测。参照：Claude Opus 5 = 63.05/59.17，Claude Fable 5 = 62.07/56.59。

| 模型 | 智能 | Agentic | 性价比 | 评分定位 |
| :--- | :---: | :---: | :---: | :--- |
| Kimi K3 | **59.70** | 54.26 | 1.5x | Go 内智能第一（**仅 490 次/月**） |
| GLM-5.3 | 59.51 | **59.10** | **20.0x** | Agentic 第一；$200 档性价比第一 |
| Qwen3.8 Max | 58.08 | 58.40 | 1.5x | Agentic 第二 |
| GLM-5.3-Flash | **57.5** | — | **6.0x** | 多模态主力替代位 |
| DeepSeek V4 Pro（0813） | 53.20 | 49.56 | 1.5x | 深度推理 |
| GPT 5.6 Luna | 52.32 | 46.90 | 1.5x | 第一梯队（$15） |
| MiniMax M3 | 45.40 | 36.1 | **6.0x** | $60 中 Agentic 中上 |
| Qwen3.7 Plus | 39.4 | 20.7 | **6.0x** | 中下 |
| 其余 19 款（含 GLM-5.4 / MiniMax M4 / Hy4 Flash / Step 5 / Kimi K3.1 Pro 等） | — | — | 1.5 / 2.0 / 3.0 / 6.0 / 10.0 | AA 未收录 |

> **场外参考**：**Gemini 3.7 Flash**（未入 Go）AA 56.03/45.10。GOAT 页 Intelligence：GPT-5.6 Sol 60.9、Muse Spark 1.2 56.8、Qwen 3.8 27B 52.0、Nemotron 3 Ultra 38.3、Kimi K2.5 36.0、GLM-5 40.6。

### Command Code GOAT 页 "Intelligence" 列（独立标度）

> ⚠️ **口径隔离**：下表取自 commandcode.ai/docs/plans/goat 的 **Intelligence** 列（12-23 抓取），**与 AA 08-18 快照不是同一标度**；禁止混排、禁止互相补空值。

| 模型 | GOAT 页 Intelligence | 模型 | GOAT 页 Intelligence |
|---|---:|---|---:|
| Claude Sonnet 5.5 | 56.0 | **Claude Haiku 5.5** | **43.4** |
| Muse Spark 1.3 | 48.1 | Ling 3.1 Flash | 41.1 |
| GPT-5.6 Sol | 47.0 | Gemini 3.8 Flash | 40.9 |
| Grok 4.7 | 46.4 | Qwen 3.8 Max | 40.2 |
| MiMo V2.6 Pro | 46.3 | Muse Spark 1.2 | 39.6 |
| Qwen 3.8 Max 0902 | 45.4 | DeepSeek V4.1 Flash | 39.5 |
| GLM-5.3 | 44.8 | Gemini 3.7 Flash | 39.1 |
| Grok 4.6 | 44.3 | Grok 4.5 | 38.8 |
| **Step 5 Preview** | **43.7** | **Mistral Large 4** | **38.4** |
| Kimi K3 | 43.6 | MiMo V2.6 Flash | 37.9 |
| GPT-6 Luna / GPT-5.6 Luna | 37.3 / 37.3 | DeepSeek V4 Pro (latest) | 36.0 |
| DeepSeek V4 Flash Vision (exp) | 34.8 | DeepSeek V4 Flash (latest) | 34 |
| Qwen 3.8 27B | 33.7 | GLM-5.2 | 33.7 |
| MiniMax M3 | 29.2 | Qwen 3.7 Max | 29.5 |
| Qwen 3.6 Max Preview | 28.4 | Inkling Small | 27.8 |
| GLM-5 | 27.9 | GLM-5.1 | 26.1 |
| Qwen 3.6 Plus / Kimi K2.6 | 27.0 / 27.0 | MiMo V2.5 Pro | 26.0 |
| MiMo V2.5 | 25.2 | Tencent Hy3 | 25.3 |
| Kimi K2.7 Code | 25.8 | Inkling | 25.0 |
| Kimi K2.5 | 23.5 | Nemotron 3 Ultra | 22.9 |
| MiniMax M2.7 / M2.5 | 22.8 / 22.8 | LongCat 2.0 | 19.1 |
| Step 3.7 Flash / 3.5 Flash | 19.5 / 17.0 | Qwen 3.7 Plus | 25.2 |

> **`not yet scored`**：Beam 1.0 / Beam Contributor、MiniMax M4、GLM-5.4、Inkling 2 Small、SubQ Savant 1.4、Ergo 1.0、Qwen 4 35B A3B、Tinsel、Qwen 3.8 Max Prime、GLM-5.3 FlashX、Qwen 3.8 Omni Flash、Qwen 3.8 Flash、MiMo V2.6 Pro UltraSpeed、Tencent Hy4 Preview、GLM-5.2 Fast、Kimi K2.7 Code HighSpeed、Qwen 3.7 Flash、DeepSeek V4 Flash Fast、DeepSeek V4.1 Flash Fast、Muse Spark 1.3/1.2 Contributor、Laguna S 2.1、Inkling 2 Mini、Muse Ember。
> 🔑 本列仅用于**横向排序参考**与"AA 未收录模型的唯一可得评分"，**不得写入性价比结论作为定量依据**。

## 模型调用量排名（2026-12-23 快照）

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面顶部更新 **12月23日, UTC 04:15（GMT+8 12:15）**。完整榜见 [OpenCode 模型调用量排名](/model-intel/opencode-model-usage-ranking/)。

**周榜 Top 5（滚动 7 日，截至 2026-12-23）**

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比 |
| :--: | :--- | :--- | :----------: | :----: |
| 1 | **deepseek-v4.1-flash** | DeepSeek | **249.1T** | **+12%** |
| 2 | **subq-savant-1.4** | Subquadratic | **47.6T** | **+33%** |
| 3 | **muse-ember-1.1** | Meta | **14.7T** | **-67%** |
| 4 | hy4-flash | Tencent | 9.2T | +2% |
| 5 | **deepseek-v4.1-flash-fast** | DeepSeek | 3.9T | **+609%** |

**要点**：
- **`deepseek-v4.1-flash` 249.1T（+12%）**，作者周份额 **74.9%**。
- **`subq-savant-1.4` 47.6T（+33%）稳居第 2**；`muse-ember-1.1` 14.7T（-67%）第 3。
- **`deepseek-v4.1-flash-fast` 3.9T（+609%）升至第 5**，新快照放量。
- **日榜（DEC 23）**：`deepseek-v4.1-flash` **46.7T（+1%）**、`subq-savant-1.4` 9.4T、`muse-ember-1.1` 2.5T。
- **国家份额（前 5）**：中国 **21.0%（465.7T）**、美国 11.6%（257.0T）、印度 4.3%（94.9T）、德国 4.2%（92.5T）、巴西 4.0%（89.0T）。
- **缓存比例**：`deepseek-v4.1-flash` 行 **96.5%**（已缓存 241.3T / 未缓存 8.7T）；最高 `muse-ember-1.1` 97.8%。

### OpenCode Zen 网关与免费模型

**Zen**（[opencode.ai/zen](https://opencode.ai/zen)）是 OpenCode 按量付费精选模型网关：$20 起充（余额低于 $5 自动充 $20）、按请求付费**零加价**、可设月度限额、美区托管；信用卡手续费按成本转嫁（**4.4% + $0.30/笔**）。**Go 订阅管理已并入 Zen 控制台**。**免费模型是 Zen 的独立 `-free` 端点，不会从 Go 自动回落**——Zen 下模型 ID 为 `opencode/<model-id>`，与 Go 的 `opencode-go/<model-id>` **名称不同**，达限额后需手动切换。
**清单规模**：`/zen/v1/models` 于 **2026-12-23 实测 146 款 = 10 款 `-free` + Big Pickle + 135 付费**，**以 API 清单为准**：

| 免费模型（模型 ID） | 说明 |
|---|---|
| **`muse-ember-1.1-free`** | **Meta Muse Ember 1.1 限时免费（12-08 上架）**，1M 上下文 |
| **`subq-savant-1.4-free`** | Subquadratic，4.2M 上下文 |
| `deepseek-v4.1-flash-free` | V4.1 Flash 免费端点 |
| `flint-v1.1-free` | 对应 OpenRouter `recursive/flint-v1.1:free`，262K（原 `flint-40b-free` 改名） |
| `hy4-flash-free` | 腾讯 Hy4 轻量免费档，1.05M、ZDR ✅ |
| `iceman-free` | Contributor 免费档，**训练数据用于改进** |
| `jev-1.13-free` | TypeSafe AI System One 决策模型免费端点（`/v1/systemone`） |
| `mimo-v2.6-flash-free` | 小米 MiMo 轻量档免费端点 |
| `nemotron-3.5-lightning-free` | NVIDIA 免费试用端点，**请勿提交机密数据** |
| `nemotron-3.5-super-vl-free` | NVIDIA 多模态免费端点 |
| Big Pickle（`big-pickle`） | **隐身模型**，限时免费 |

> ⚠️ **Zen `-free` 独立端点现行共 10 款**（另有 Big Pickle）：`muse-ember-1.1-free`、`subq-savant-1.4-free`、`deepseek-v4.1-flash-free`、`flint-v1.1-free`、`hy4-flash-free`、`iceman-free`、`jev-1.13-free`、`mimo-v2.6-flash-free`、`nemotron-3.5-lightning-free`、`nemotron-3.5-super-vl-free`。**已退出**：`seaglass-alpha-free`、`tinsel-alpha-free`、`beam-free`、`longcat-2.5-free`、`tidepool-alpha-free`、`glm-5.3-flash-free`、`minimax-m3.1-flash-free`、`crouton-alpha-free`、`pulse-alpha-free`、`space-bunny-free`、`cat-jam-free`、`muse-spark-1.2/1.3-contributor-free`、`mimo-v2.5-free`、`ling-3.0-flash-fin-free`、`ling-3.1-flash-free`、`fledge-alpha-free`、`nemotron-3-ultra-free`、`deepseek-v4-flash-free`、`longcat-2.5-preview-free`。

> **付费区**含闭源旗舰：**GPT-6.3 Astra / GPT-6.2 Astra / Sol**、GPT 5.6 Sol/Terra、**Grok Build 0.1**、Claude Fable 5/**5.1/5.2**、Claude Opus **4.5–4.8/5/5.5**、Claude Sonnet **5 / 5.5**、Gemini **4 Carbon / Hydrogen / Neon / Argon**、Gemini 3.5–3.8 Flash、**GLM-5.4**、**MiniMax M4 / M2.7**、**Qwen3.8 Omni Flash**、**Ergo 1.0** 等。配置 ID 格式 `opencode/<model-id>`。

**Go 套餐 API 端点**：全部为 **`https://opencode.ai/inference/go/{openai,anthropic,google,systemone}/v1*`**（旧 `https://opencode.ai/zen/go/v1/*` 仍返回 200，属兼容别名，**新配置一律写新路径**），以 Go 订阅的同一 API key 认证。
> 🔑 **协议映射由清单 API 逐模型给出**：**33 款文本 + 8 款非文本**。实测 **Chat Completions 21 款（含 `minimax-m4` 双协议）、Responses 5 款、Messages 7 款（含 M4）、Google 1 款（双路径）、System One 5 款、Embeddings 3 款**；`minimax-m4` 同时支持 Chat 与 Messages。

- **Chat Completions** `…/go/openai/v1`（21 款）：`glm-5.3`、`glm-5.3-fast`、`glm-5.3-flash`、`glm-5.4`、`kimi-k3`、`kimi-k3.1-pro`、`kimi-k3.1-pro-fast`、`kimi-k3.2-flash`、`longcat-2.5`、`step-5`、`beam-contributor`、`iceman-contributor-free`、`hy4`、`hy4-flash`、`deepseek-v4.1-flash`、`deepseek-v4.1-flash-fast`、`deepseek-v4-pro`、`mimo-v2.6-flash`、`mimo-v2.6-pro`、`minimax-m3.1-flash`、`minimax-m4`（双协议）
- **Responses** `…/go/openai/v1`（5 款）：`grok-4.7`、`gpt-6-luna`、`gpt-5.6-luna`、`subq-savant-1.4-free`、`muse-ember-1.1`
- **Messages** `…/go/anthropic/v1`（7 款）：`claude-haiku-5-5`、`minimax-m3`、`qwen3.8-max`、`qwen4-max`、`qwen3.8-flash`、`qwen3.7-plus`、`minimax-m4`（双协议）
- **Google** `…/go/google/v1beta`（1 款、双路径）：`gemini-4-argon`
- **System One（decision）** `…/go/systemone/v1`（5 款）：`jev-1.14`、`jev-1.16`、`gemini-decision-1`、`gemini-decision-2`、`gpt-6-luna-decision`
- **Embeddings** `…/go/openai/v1/embeddings`（3 款）：`text-embedding-3-small`、`qwen3-embedding-8b`、`gemini-embedding-2`

模型 ID 短格式（`kimi-k3`），配置中写 `opencode-go/kimi-k3`。
**客户端要求**：发送"典型 coding agent 流量"；**自带 user agent**；**每个会话发送稳定的 `x-opencode-session`**。
- **已验证**：Hermes（v0.21.6+）、Claude Code、Codex、ZCode、Pi、jcode（v0.81.6+）、OpenClaw（浏览器登录 2026.11.7+）、MiMo Code（v0.1.16+）、Kilo Code CLI（PR #13752，不覆盖 VS Code 扩展）。
- **已知有问题**：DeepSeek Harness、GitHub Copilot Chat（#334186）、Kimi Code（#3506）。

**隐私与留存**（`go.zdr` / `go.training` / `go.limited_regions`，41 款全覆盖）：
- **ZDR ✅（27 款）**：`glm-5.3`、`glm-5.3-flash`、`glm-5.3-fast`、`glm-5.4`、`kimi-k3`、`kimi-k3.1-pro`、`kimi-k3.1-pro-fast`、`kimi-k3.2-flash`、`longcat-2.5`、`mimo-v2.6-flash`、`mimo-v2.6-pro`、`minimax-m3`、`minimax-m3.1-flash`、`minimax-m4`、`qwen3.8-max`、`qwen4-max`、`qwen3.8-flash`、`qwen3.7-plus`、`hy4`、`hy4-flash`、`step-5`、`deepseek-v4.1-flash`、`deepseek-v4.1-flash-fast`、`deepseek-v4-pro`、`jev-1.14`、`jev-1.16`、`qwen3-embedding-8b`。
- **DeepSeek ZDR 为「0 days\*」**：协议按月续签；ZDR 会关闭 stateful Responses API、Files and Collections、Batch API。
- **非 ZDR（14 款）**：`grok-4.7`、`gpt-6-luna`、`gpt-5.6-luna`、`claude-haiku-5-5`、`gemini-4-argon`（55 天）、`beam-contributor`（30 天）、`iceman-contributor-free`、`subq-savant-1.4-free`、`muse-ember-1.1`、3 款 decision、2 款 embedding（`text-embedding-3-small`、`gemini-embedding-2`）——其中 `grok-4.7` / `gpt-*` / `claude-haiku-5-5` 为 30 天留存。
- **🔺 训练 Yes（2 款）**：`iceman-contributor-free`、`beam-contributor`——**提示与补全用于训练，敏感/商业代码项目禁用**。
- **🌍 地区限制（8 款）**：`grok-4.7`、`jev-1.14`、`jev-1.16`、`gpt-6-luna-decision`、`text-embedding-3-small`、`beam-contributor`、`subq-savant-1.4-free`、`muse-ember-1.1`。`longcat-2.5` **Hosted in China**，需在 workspace privacy 选 **Global regions**。

### 新模型查询与核实要求（每次更新文档前必做）

> **教训**：Go/Zen 与 CommandCode 曾同日各上架 5-8 款新模型，仅靠新闻检索会全部漏掉——**必须走 API 清单 diff**。
> **stealth 模型"来去无踪"**：`tidepool-alpha-free` 已退出，`seaglass-alpha-free` / `tinsel-alpha-free` 先后出现；**上架与下架只能靠高频 API diff 捕捉**。

```bash
curl -sL https://opencode.ai/inference/go/v1/models | jq -r '.data[].id' | sort   # Go（12-23 实测 41 ID）
curl -s https://opencode.ai/zen/v1/models     | jq -r '.data[].id' | sort   # Zen（146 款 = 10 `-free` + big-pickle + 135 付费）
curl -s https://api.commandcode.ai/provider/v1/models | jq -r '.data[].id' | sort   # CommandCode（12-23 实测 118；CLI 1.100.1 目录 115，分叉 3 款）
curl -s https://openrouter.ai/api/v1/models   | jq -r '.data | sort_by(.created) | reverse | .[:15][] | [.created|todate, .id] | @tsv'   # 12-23 目录 488 款（:free 14 / :batch 94 / ~ 别名 30）
curl -s https://openrouter.ai/api/v1/models/{slug}/endpoints   # 逐渠道价；下架返回空数组 []
```

**核实规则**：
1. **created 时间戳仅 OpenRouter 可信**；Go/Zen/CommandCode 每日整表重打。
2. **Go 侧 API 41 ID、Console 33 行**：两源逐款一致，无滞留。
3. **请求数/额度首选清单 API**；Console 的 Est. requests 可能滞后（`step-5` 已回 $15 档/426 次；`kimi-k3.1-pro` 588 次）。
4. 新模型确认后同步五处：本指南、定价对比、GOAT 对比、价格对比、调用量排名。
5. **CommandCode 已出现 CLI 与网关分叉**：网关 **118**、CLI **1.100.1** 目录 **115**——**3 款仅网关可见**（`claude-opus-5-6`、`claude-sonnet-5-6`、`subquadratic/subq-savant-1.5`），CLI 无独有模型。
6. **额度口径每次查"表述方式"**：官方现为「All Go models draw on the same limits」+ 逐模型分母；decision / embedding 为 $10 档。
7. **官方下线计划会撤销**，每期回查。
8. **OpenRouter 价格必须读 `pricing.discount`**：折后价才是实付；原价 = 折后 ÷ (1 − discount)。

## 模型选择原则

### 额度分层

| 额度 | 性价比 | 模型（款数） | 使用策略 |
| :---: | :---: | :--- | :--- |
| **$200** | **20.0x** | **`glm-5.3`（1 款）** | **Go 侧性价比第一**；Agentic 最强 |
| **$100** | **10.0x** | **`deepseek-v4.1-flash` · `hy4-flash`（2 款）** | DeepSeek 错峰；Hy4 Flash 请求量最高（60,700/5h） |
| $60 | **6.0x** | `glm-5.3-flash` · `kimi-k3.1-pro` · `mimo-v2.6-flash` · `longcat-2.5` · `minimax-m3` · `qwen3.7-plus` · `hy4` · `muse-ember-1.1`（**8 款**） | **主力密集区**；Muse Ember 限地区 |
| **$30** | 3.0x | `qwen3.8-flash`（**1 款**） | 可用 |
| **$20** | 2.0x | **`minimax-m3.1-flash`（1 款）** | 512K 输出 |
| $15 | 1.5x | `gpt-6-luna` · `gpt-5.6-luna` · `claude-haiku-5-5` · `kimi-k3` · `qwen4-max` · `qwen3.8-max` · `grok-4.7` · `deepseek-v4-pro` · `mimo-v2.6-pro` · **`glm-5.4`** · **`minimax-m4`** · **`gemini-4-argon`**（**12 款，均 4x**） | 谨慎；`glm-5.3` 仍优先 |
| **$10** | 1.0x | 3 款 decision + 3 款 embedding | RAG / 结构化决策按需 |
| **免费** | Unlimited | `beam-contributor`（训练/限地区）· `iceman-contributor-free`（训练）· `subq-savant-1.4-free`（4.19M）· **3 款** | 达额度后手动切换 |

### 上下文优先级

| 场景 | 推荐上下文 | 适用模型 |
| :--- | :---: | :--- |
| 超长项目重构 | **4,194,304** | `subq-savant-1.4-free`（4.19M） |
| 超长项目重构 | **1,050,000** | `gpt-5.6-luna`、`gpt-6-luna`、`gpt-6-luna-decision` |
| 大型项目重构 | **1,048,576** | `glm-5.3`、`glm-5.3-flash`、`glm-5.4`、`qwen4-max`、`qwen3.8-max`、`qwen3.8-flash`、`qwen3.7-plus`、`hy4`、`hy4-flash`、`longcat-2.5`、`minimax-m3`、`minimax-m3.1-flash`、`minimax-m4`、`step-5`、`kimi-k3`、`kimi-k3.1-pro`、`kimi-k3.2-flash`、`mimo-v2.6-flash/pro`、`gemini-4-argon`、`muse-ember-1.1`（**23 款**） |
| 长输出场景 | 输出上限 **1,048,576** | `kimi-k3`、`kimi-k3.1-pro` |
| 日常开发 | **262,144** | `iceman-contributor-free`（262K） |
| 中长上下文 | **500,000** | `grok-4.7`（双档计价） |
| 截图/图像理解 | 1M | `glm-5.3-flash`、`glm-5.4`（多模态）、`deepseek-v4.1-flash`、`longcat-2.5`、`mimo-v2.6-flash/pro`、`subq-savant-1.4-free`（PDF/图像） |
| 结构化决策 | 64K–1.05M | `jev-1.14`（64K）、`gemini-decision-1`（262K）、`gpt-6-luna-decision`（1.05M） |
| 向量检索 | 8K–32K | `text-embedding-3-small`、`gemini-embedding-2`（8K）、`qwen3-embedding-8b`（32K） |

## Claude Code 模式映射

Claude Code 采用四层工作流：**Fable → Opus → Sonnet → Haiku**

### Fable（总规划）
职责：总规划 · 长任务执行 · 多 Agent 协调 · 架构设计
- **推荐：`glm-5.3-flash`**（1M，6.0x，智能 57.5，多模态）
- 备选：`glm-5.3`（59.51/59.10，20.0x）· `glm-5.4`（新旗舰，$15）· `kimi-k3`（智能第一）

### Opus（深度推理）
职责：深度推理 · 架构决策 · 疑难分析 · 高级 Debug
- **推荐：`glm-5.3`**（59.51/59.10 双高，**$200 → 13,200 次/月**）
- 备选：`glm-5.4`（新一代旗舰，198 次/5h）· `kimi-k3`（智能第一，490 次/月）· `qwen3.8-max`（Agentic 第二）· `minimax-m4`（$15）

### Sonnet（主力开发）
职责：主力开发 · 编写代码 · 修改代码 · 重构 · 测试
- **推荐：`kimi-k3.1-pro`**（1M，6.0x，588 次/5h）
- 备选：`minimax-m4`（1M / 262K 输出，$15）· `glm-5.3-flash` · `minimax-m3` · `qwen3.7-plus`

### Haiku（快速辅助）
职责：搜索 · 总结 · 代码浏览 · 日志分析
- **推荐：`hy4-flash`**（**$100，60,700 次/5h，1M**）
- 备选：`mimo-v2.6-flash`（$60，30,100 次/5h）· `longcat-2.5`（$60，11,400 次/5h，图片理解）· `glm-5.3-flash`（多模态）· `claude-haiku-5-5`（$15）· `subq-savant-1.4-free`（4.19M）

### Claude Code 最终推荐

> **Fable** → `glm-5.3-flash`（1M，6.0x）｜**Opus** → `glm-5.3`（1M，20.0x）｜**Sonnet** → `kimi-k3.1-pro`（1M，6.0x）｜**Haiku** → `hy4-flash`（1M，10.0x，60,700 次/5h）

## oh-my-opencode-slim Agent 模型配置

### Orchestrator（编排者）
- **推荐：`glm-5.3-flash`** ｜ 备选：`glm-5.4` · `kimi-k3` · `step-5`

### Oracle（神谕者）
- **推荐：`glm-5.3`** ｜ 备选：`glm-5.4` · `kimi-k3` · `qwen3.8-max` · `minimax-m4`

### Librarian（图书管理员）
- **推荐：`hy4-flash`（$100，60,700 次/5h）** ｜ 备选：`mimo-v2.6-flash` · `glm-5.3-flash` · `minimax-m3`

### Explorer（探索者）
- **推荐：`hy4-flash`** ｜ 备选：`mimo-v2.6-flash` · `longcat-2.5` · `glm-5.3-flash`

### Designer（设计师）
- **推荐：`kimi-k3.1-pro`** ｜ 备选：`minimax-m4` · `glm-5.3-flash` · `minimax-m3`

### Fixer（修复者）
- **推荐：`kimi-k3.1-pro`** ｜ 备选：`minimax-m4` · `minimax-m3` · `glm-5.3-flash`

### Council（评议会）

**质量优先**
> `kimi-k3` ＋ `glm-5.3` ＋ `kimi-k3.1-pro`

**平衡模式**
> `glm-5.3-flash` ＋ `kimi-k3.1-pro` ＋ `glm-5.4`

**省额度模式**
> `hy4-flash` ＋ `mimo-v2.6-flash` ＋ `glm-5.3-flash`

### oh-my-opencode-slim 最终推荐

**质量优先**
> **Orchestrator** → `glm-5.3-flash`｜**Oracle** → `glm-5.3`｜**Librarian** → `hy4-flash`｜**Explorer** → `hy4-flash`｜**Designer** → `kimi-k3.1-pro`｜**Fixer** → `kimi-k3.1-pro`
> **Council**：`kimi-k3` ＋ `glm-5.3` ＋ `kimi-k3.1-pro`

**平衡模式**
> **Orchestrator** → `glm-5.3-flash`｜**Oracle** → `glm-5.3`｜**Librarian** → `hy4-flash`｜**Explorer** → `hy4-flash`｜**Designer** → `minimax-m4`｜**Fixer** → `minimax-m4`
> **Council**：`glm-5.3-flash` ＋ `kimi-k3.1-pro` ＋ `minimax-m3`

## FreeBSD / Linux / Docker / Rust 推荐方案

**Claude Code**
> **Fable** → `glm-5.3-flash`｜**Opus** → `glm-5.3`｜**Sonnet** → `kimi-k3.1-pro`｜**Haiku** → `hy4-flash`

**oh-my-opencode-slim**
> **Orchestrator** → `glm-5.3-flash`｜**Oracle** → `glm-5.3`｜**Librarian** → `hy4-flash`｜**Explorer** → `hy4-flash`｜**Designer** → `kimi-k3.1-pro`｜**Fixer** → `kimi-k3.1-pro`
> **Council**：`kimi-k3` ＋ `glm-5.3` ＋ `kimi-k3.1-pro`

## 使用原则

- **70% 日常开发**：`kimi-k3.1-pro`（6.0x，$60，1M）/ `minimax-m4`（1.5x，$15，262K 输出）；复杂任务切 `glm-5.3-flash`
- **15% 架构设计与推理**：`glm-5.3-flash`（57.5，6.0x）；`glm-5.3`（59.51/59.10）/ `glm-5.4` 留作关键决策
- **10% 搜索与日志分析**：`hy4-flash`（$100，60,700 次/5h）/ `mimo-v2.6-flash`（$60）/ `longcat-2.5`（图片理解）/ `claude-haiku-5-5`
- **5% 疑难问题（谨慎）**：`kimi-k3`（490 次/月）/ `glm-5.3`（Agentic 第一）/ `qwen3.8-max`
  - **DeepSeek 注意错峰**：工作日 UTC 01:00–04:00、06:00–10:00 单价 ×2；**周末全天空闲价**。
- **结构化决策 / 向量检索**：decision / embedding 按量等价（$10 档），无需会话头。

## 最终结论

**Claude Code**
> **Fable** → `glm-5.3-flash`｜**Opus** → `glm-5.3`｜**Sonnet** → `kimi-k3.1-pro`｜**Haiku** → `hy4-flash`

**oh-my-opencode-slim**
> **Orchestrator** → `glm-5.3-flash`｜**Oracle** → `glm-5.3`｜**Librarian** → `hy4-flash`｜**Explorer** → `hy4-flash`｜**Designer** → `kimi-k3.1-pro`｜**Fixer** → `kimi-k3.1-pro`
> **Council**：`kimi-k3` ＋ `glm-5.3` ＋ `kimi-k3.1-pro`

## Command Code GOAT 套餐（竞品参考）

> 竞品逐模型对比详见 [$10 / $20 档订阅横向对比](/model-intel/ai-subscription-tiers/)。

### 套餐与额度

| 维度 | OpenCode Go | Command Code GOAT |
|---|---|---|
| 月费 | $10 | $10 |
| 每 5 小时限额 | **逐模型 20%**（$15 → $3；$200 → $40） | **Up to $20** |
| 每周限额 | **逐模型 50%** | **Up to $50** |
| 每月限额 | **文本 6 档 $15 / $20 / $30 / $60 / $100 / $200**（+ 8 款 $10 decision/embedding + 3 款免费） | **按模型分档 $10 ~ $100**（套餐级 Up to $100） |
| 模型数 | **33 款文本 + 8 款 decision/embedding = 41 ID** | **GOAT 88 款**（All plans 121；**网关 API 118 / CLI 1.100.1 目录 115**；Deals 5 / Free 4） |
| 免费模型 | 无内置（不自动回落；Zen `-free` 10 款 + Big Pickle） | **4 款**：`glyph-cluster:free`（1,000 次/日）、`flint-v1.1:free`（1,000 次/日）、`beam-contributor:free`（1,000 次/日）、`crux-alpha:free`（至 2027-01-05 00:00 UTC） |
| 套餐档位 | **Go $10**（Teams $20·成员 / Plus $40） | **Go $1 / GOAT $10 / Pro $20 / Provider $15 / Max 10× $100 / Max 20× $200 / Team Pro $40 / Enterprise $5,000+** |
| 独占模型 | **无**（含 decision/embedding） | **Ergo 1.0 / Inkling 2 Small / GLM-5.3 FlashX / Qwen 3.8 Omni Flash / Qwen 3.8 Max Prime / Qwen 3.8 27B / DS V4 Flash Fast / V4.1 Flash Fast / Step 3.x Flash / Jev / Ling 3.1 / Muse Ember（付费）/ SubQ Savant 1.4（付费）** 等 |

### 两平台额度取向

| 方向 | 模型 |
|---|---|
| **GOAT 更大方** | GLM-5.3 Flash（$100 vs Go $60）、GLM-5.3（$60 vs Go $200）、DeepSeek V4.1 Flash Fast（$45 vs Go $20）、Ergo、Mistral 5、Gemini Helium；$15→$20 档：Kimi K3、Grok 4.7、DS V4 Pro、GPT-5.6/6 Luna、Claude Haiku 5.5、MiMo Pro、GLM-5.4 |
| **Go 更大方** | **GLM-5.3 额度（$200 vs $60）**、**Hy4 Flash（$100 vs $15）**、**Step 5（$15 vs $20，额度接近）**、Hy4（$60 vs $20）、Qwen3.7 Plus（$60 vs $33）、MiMo V2.6 Flash（$60 vs $20）、Qwen3.8 27B（Go 未上架则 GOAT） |
| **持平** | DeepSeek V4.1 Flash（$100）、MiniMax M3.1 Flash（$20）、GLM-5.4（$15） |
| **GOAT 略高** | MiniMax M4（$20 vs Go $15）、Qwen3.8 Max（$20 vs $15）、Grok 4.7（$20 vs $15）、DeepSeek V4 Pro（$20 vs $15）、Step 5 已转为 Go $60 领先 |

### GOAT 特色功能

- **思考强度调节**：`/effort [level]` + 全局 `effort` / 逐模型 `reasoningEffort`。
- **Provider API**：Chat Completions + Responses + Messages；模型命名 `provider/model-slug`；403 `upgrade_required` / 422 `cmd_zdr_no_providers`。
- **Deals（5 条徽章，Pricing & Limits 实列 11 条）**：免费/折扣 5 条（`minimax-m3` 2×、`glyph-cluster:free`、`crux-alpha:free` 至 2027-01-05、`flint-v1.1:free`、`beam-contributor:free`）+ 提额 6 条（`deepseek-v4.1-flash`、`glm-5.3-flash`、`glm-5.3`、`ling-3.1-flash`、`ling-3.1-flash-1019`、`kimi-k3.1-pro`）。
- **地理限制**：GPT-5.6 Luna、Gemini 3.7 / 3.8 Flash 在中国大陆不可用。
- **额度共享单池**，逐模型额度不可相加。

### 用 GOAT 模型替代 Go 角色

| 层 | Go 方案 | GOAT 替代 |
|---|---|---|
| Fable | `glm-5.3-flash`（$60） | GPT-5.6 Sol（$20）或 GLM-5.4（$15） |
| Opus | `glm-5.3`（$200） | GPT-5.6 Sol / Grok 4.7 |
| Sonnet | `kimi-k3.1-pro`（$60） | Kimi K3.1 Pro（$20）或 GLM-5.4 |
| Haiku | `hy4-flash`（$100） | Tencent Hy4 Flash（$15）或 DeepSeek V4 Flash（$60） |

### 一句话建议

> 需要**国产大额度**（Hy4 Flash / GLM-5.3 / Muse Ember）留 Go；需要**独占模型**（Ergo / Ling / Qwen3.8 27B / Inkling 2 Small / Jev / GLM-5.3 FlashX / Mistral 5 / Gemini Helium）选 GOAT。

---

> **附注**：Go 文本 6 档 **$15 / $20 / $30 / $60 / $100 / $200**，decision / embedding **$10**（Plus $40 / Teams $15）；**Plus 放大 2x / 3x / 4x，上限 4x**；**Teams = Go + $5**。数据更新至 **2026-12-23**；完整榜见 [OpenCode 模型调用量排名](/model-intel/opencode-model-usage-ranking/)；价格见 [OpenCode Go 定价与性价比测算](/model-intel/opencode-go-pricing-comparison/) 与 [国产大模型官方 API vs OpenRouter 价格对比](/model-intel/china-llm-api-vs-openrouter-pricing/)；行业动态见 [AI 大模型一周汇总](/model-intel/ai-weekly-roundup/)；竞品对比见 [$10 / $20 档订阅横向对比](/model-intel/ai-subscription-tiers/)。