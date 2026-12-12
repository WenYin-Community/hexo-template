---
title: OpenCode 模型调用量排名（2026-12-12 快照）
date: 2026-12-12
---

官方调用量周榜、日榜、地理分布与作者份额快照。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-12-12T13:23:08Z**，即「**已更新 12月12日, UTC 13:23**」（GMT+8 21:23），抓取 2026-12-12。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项加总推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（DEC 12 单日）；作者份额取页面 `#market-share` 的 **DEC 12 日行**与 **DEC 7–12 周行**。
> 🔑 周榜、日榜、国家与作者份额可由 SSR HTML 直接解析；**日榜 RSC 数据已内嵌完整数组（2026-12-12 实测）**。字段单位 = **B（十亿 token）**，表中 T = 1,000B。

---

## 一、周榜（滚动 7 日，截至 2026-12-12）

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比（页面口径） |
| :--: | :--- | :--- | :----------: | :--------: |
| 01 | **deepseek-v4.1-flash** | DeepSeek | **198.9T** | **-2%** |
| 02 | **subq-savant-1.4** | Subquadratic | **25.1T** | **新** |
| 03 | **muse-ember-1.1** | Meta | **20.4T** | **新** |
| 04 | hy4-flash | Tencent | 9.1T | -69% |
| 05 | seaglass-alpha | — | 6.0T | -1% |
| 06 | muse-spark-1.3-contributor | Meta | 3.7T | -17% |
| 07 | glm-5.3-flash | Zhipu | 3.4T | -12% |
| 08 | iceman | — | 3.1T | +21% |
| 09 | mimo-v2.6-flash | Xiaomi | 3.1T | -6% |
| 10 | glm-5.3 | Zhipu | 1.7T | -24% |
| 11 | tinsel-alpha | — | 1.3T | +435% |
| 12 | nemotron-3.5-super-vl | NVIDIA | 1.3T | +9% |
| 13 | gpt-6-luna | OpenAI | 1.3T | -1% |
| 14 | nemotron-3.5-lightning | NVIDIA | 1.1T | -8% |
| 15 | beam-1.0-501b-a23b | Reflection | 838B | -73% |
| 16 | deepseek-v4-pro | DeepSeek | 763B | -18% |
| 17 | kimi-k3.1-pro | Moonshot | 567B | -3% |
| 18 | qwen3.8-flash | Qwen | 447B | -9% |

- **`deepseek-v4.1-flash` 198.9T 继续居首（-2%）**，作者份额 **69.0%**（DEC 7–12 周）。
- **`subq-savant-1.4` 25.1T 升至第 2**：12-06 上架，本期为首个完整 7 天窗口。
- **`muse-ember-1.1` 20.4T 第 3**：Meta 新模型，12-08 上架 OpenRouter / Zen 免费端点、12-09 进入 Go。
- **`hy4-flash` 9.1T（-69%）** 退居第 4；`seaglass-alpha` 6.0T 第 5。
- **`tinsel-alpha` 1.3T（+435%）** 升至第 11，尽管已从 Go / Zen / 网关移除，CLI 与 OpenRouter 历史流量仍在。
- **`step-5` 已跌出前 18**；`claude-haiku-5-5` 亦未上榜。

## 二、日榜（DEC 12，单日）

| 排名 | 模型 | 厂商 | 当日 Token |
| :--: | :--- | :--- | :----------: |
| 01 | deepseek-v4.1-flash | DeepSeek | **29.9T** |
| 02 | **muse-ember-1.1** | Meta | **6.9T** |
| 03 | **subq-savant-1.4** | Subquadratic | **4.1T** |
| 04 | hy4-flash | Tencent | 1.2T |
| 05 | seaglass-alpha | — | 881B |
| 06 | muse-spark-1.3-contributor | Meta | 496B |
| 07 | glm-5.3-flash | Zhipu | 477B |
| 08 | mimo-v2.6-flash | Xiaomi | 472B |
| 09 | iceman | — | 453B |
| 10 | glm-5.3 | Zhipu | 234B |
| 11 | nemotron-3.5-super-vl | NVIDIA | 175B |
| 12 | gpt-6-luna | OpenAI | 172B |
| 13 | nemotron-3.5-lightning | NVIDIA | 165B |
| 14 | beam-1.0-501b-a23b | Reflection | 103B |
| 15 | deepseek-v4-pro | DeepSeek | 102B |
| 16 | kimi-k3.1-pro | Moonshot | 86B |
| 17 | flint-1.1 | Recursive | 61B |
| 18 | qwen3.8-flash | Qwen | 61B |

> 日榜由 **DeepSeek 领跑（29.9T，-7%）**；**`muse-ember-1.1` 6.9T（+19%）升至第 2**、`subq-savant-1.4` 4.1T 第 3。页面日榜视图不显示日环比列，括号内为 RSC 数组的 `change` 字段。

## 三、前 5 国家每日市场份额（页面「地理分布」）

| 排名 | 国家 / 地区 | Token | 份额 |
| :--: | :--- | ------: | :----: |
| 01 | 中国 | **408.9T** | **21.2%** |
| 02 | 美国 | 211.9T | **11.0%** |
| 03 | 印度 | 84.5T | 4.4% |
| 04 | 德国 | 78.8T | 4.1% |
| 05 | 巴西 | 78.2T | 4.1% |

> 第 6 位起：日本 75.6T 3.9%、俄罗斯 71.7T 3.7%、印度尼西亚 49.2T 2.5%。
> 页面按国家/地区列示，**中国港澳台分别统计**；本表只取前 5，不合并、不推算总量。

## 四、市场份额统计（按模型作者）

### 4.1 DEC 12 日份额

> 来源区块：[opencode.ai/zh/data#market-share](https://opencode.ai/zh/data#market-share)（"按模型作者比较 token 份额"）。页面原表为「日期 × 作者」网格，本表取 **DEC 12** 行、按份额降序呈现。

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **62.8%** |
| 2 | **Meta** | **16.6%** |
| 3 | **Subquadratic** | **10.9%** |
| 4 | **Tencent（腾讯）** | **2.7%** |
| 5 | Zhipu（智谱） | 1.3% |
| 6 | Xiaomi | 1.1% |
| 7 | MiniMax | 0.2% |
| 8 | Reflection | 0.2% |
| 9 | Other（未归类 / stealth） | 4.1% |

### 4.2 DEC 7–12 周份额

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **69.0%** |
| 2 | **Meta** | **9.4%** |
| 3 | **Tencent（腾讯）** | **3.2%** |
| 4 | Zhipu（智谱） | 1.8% |
| 5 | Xiaomi | 1.2% |
| 6 | NVIDIA | 0.8% |
| 7 | MiniMax | 0.3% |
| 8 | Reflection | 0.3% |
| 9 | Other（未归类 / stealth） | 14.0% |

- **DeepSeek 周份额 69.0%、日份额 62.8%**；Meta 因 `muse-ember-1.1` 放量升至 **日 16.6% / 周 9.4%**。
- **Subquadratic 日份额 10.9%**（`subq-savant-1.4` 单模型），周份额并入 Other（页面周表未单列）。
- 页面「缓存比例」区块：`deepseek-v4.1-flash` 行 **96.9%**（已缓存 191.7T / 未缓存 6.2T）；全表最高 `seaglass-alpha` **98.2%**、`muse-ember-1.1` 97.8%。

---

> 引用须署名 **OpenCode Data（opencode.ai/data）**，并抄录页面顶部更新时间 **2026-12-12 UTC 13:23（GMT+8 21:23）**。
