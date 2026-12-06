---
title: OpenCode 模型调用量排名（2026-12-06 快照）
date: 2026-12-06
---

> 官方调用量周榜、日榜、地理分布与作者份额快照。数据抓取日 **2026-12-06**。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-12-06T10:16:29Z**，即「**已更新 12月6日, UTC 10:16**」（GMT+8 18:16），抓取 2026-12-06。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项加总推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（DEC 5 单日）；作者份额 = 页面 `#market-share` 的 DEC 5 行。
> 🔑 周榜、国家与作者份额可由 SSR HTML 直接解析；**日榜 RSC 数据已内嵌完整数组（2026-12-06 实测），无需浏览器点击即可解析**。字段单位 = **B（十亿 token）**。

---

## 一、周榜（滚动 7 日，截至 2026-12-06）

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比（页面口径） |
| :--: | :--- | :--- | :----------: | :--------: |
| 01 | **deepseek-v4.1-flash** | DeepSeek | **190T** | **+3%** |
| 02 | **hy4-flash** | Tencent | **19T** | **-74%** |
| 03 | **seaglass-alpha** | — | **5.9T** | **+296%** |
| 04 | muse-spark-1.3-contributor | Meta | 4.2T | -10% |
| 05 | glm-5.3-flash | Zhipu | 3.6T | -8% |
| 06 | mimo-v2.6-flash | Xiaomi | 3.1T | +13% |
| 07 | iceman | — | 2.5T | +34% |
| 08 | beam-1.0-501b-a23b | Reflection | 2.5T | -51% |
| 09 | glm-5.3 | Zhipu | 2.0T | -29% |
| 10 | **subq-savant-1.4** | Subquadratic | 1.7T | **新** |
| 11 | gpt-6-luna | OpenAI | 1.2T | 0% |
| 12 | nemotron-3.5-super-vl | NVIDIA | 1.2T | +63% |
| 13 | nemotron-3.5-lightning | NVIDIA | 1.1T | +35% |
| 14 | step-5 | StepFun | 858B | -90% |
| 15 | deepseek-v4-pro | DeepSeek | 850B | -13% |
| 16 | flint-40b | Recursive | 724B | +50% |
| 17 | kimi-k3.1-pro | Moonshot | 530B | +25% |
| 18 | qwen3.8-flash | Qwen | 466B | +4% |

- **`deepseek-v4.1-flash` 190T 继续居首（+3%）**，作者份额 **79.3%**（DEC 5）。
- **`hy4-flash` 19T（-74%）**：免费档退出、转付费后量级继续回落；但 Go 侧直接给 **$100 额度 / 60,700 次/5h**。
- **`seaglass-alpha` 5.9T（+296%）稳居第 3**，对应 Zen 免费档。
- **`subq-savant-1.4` 新上榜即第 10（1.7T）**：Go / CommandCode 网关 / OpenRouter 同步在售，日榜已升至第 3。
- **`step-5` 858B（-90%）** 大幅回落；**`claude-haiku-5-5` 已跌出前 18**。

## 二、日榜（DEC 5，单日）

| 排名 | 模型 | 厂商 | 当日 Token |
| :--: | :--- | :--- | :----------: |
| 01 | deepseek-v4.1-flash | DeepSeek | **26T** |
| 02 | **hy4-flash** | Tencent | **1.5T** |
| 03 | **subq-savant-1.4** | Subquadratic | **894B** |
| 04 | **seaglass-alpha** | — | 880B |
| 05 | muse-spark-1.3-contributor | Meta | 545B |
| 06 | mimo-v2.6-flash | Xiaomi | 449B |
| 07 | iceman | — | 433B |
| 08 | glm-5.3-flash | Zhipu | 412B |
| 09 | **tinsel-alpha** | — | 247B |
| 10 | glm-5.3 | Zhipu | 206B |
| 11 | nemotron-3.5-super-vl | NVIDIA | 184B |
| 12 | nemotron-3.5-lightning | NVIDIA | 168B |
| 13 | beam-1.0-501b-a23b | Reflection | 158B |
| 14 | gpt-6-luna | OpenAI | 148B |
| 15 | flint-40b | Recursive | 102B |
| 16 | deepseek-v4-pro | DeepSeek | 95B |
| 17 | iceman-contributor | — | 83B |
| 18 | kimi-k3.1-pro | Moonshot | 70B |

> 日榜由 **DeepSeek 领跑（26T）**，`hy4-flash` 1.5T 居次；**`subq-savant-1.4` 894B 升至第 3**、`tinsel-alpha` 247B 第 9（12-04 上架）。页面日榜视图不显示日环比，故本表不填该列。

## 三、前 5 国家每日市场份额（页面「地理分布」）

| 排名 | 国家 / 地区 | Token | 份额 |
| :--: | :--- | ------: | :----: |
| 01 | 中国 | **379T** | **21%** |
| 02 | 美国 | 198T | **11%** |
| 03 | 印度 | 80T | 4% |
| 04 | 德国 | 74T | 4% |
| 05 | 巴西 | 73T | 4% |

> 第 6 位起：日本 71T 4%、俄罗斯 64T 3%、印度尼西亚 47T 3%。
> 页面按国家/地区列示，**中国港澳台分别统计**；本表只取前 5，不合并、不推算总量。

## 四、市场份额统计（按模型作者，DEC 5 2026）

> 来源区块：[opencode.ai/zh/data#market-share](https://opencode.ai/zh/data#market-share)（"按模型作者比较 token 份额"）。页面原表为「日期 × 作者」网格（列序 DeepSeek / Tencent / 其他 / Meta / MiniMax / Zhipu / Xiaomi / Reflection / NVIDIA），本表取 DEC 5 行、按份额降序呈现。

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **79.3%** |
| 2 | Other（未归类 / stealth） | 9.1% |
| 3 | **Tencent（腾讯）** | **4.7%** |
| 4 | Zhipu（智谱） | 1.9% |
| 5 | Meta | 1.7% |
| 6 | Xiaomi | 1.5% |
| 7 | NVIDIA | 1.1% |
| 8 | Reflection | 0.5% |
| 9 | **MiniMax** | **0.4%** |

- **DeepSeek 79.3%**（前一周 78.0%）；Tencent 随 `hy4-flash` 免费档退出回落至 **4.7%**。
- **Other 9.1%**（含 `seaglass-alpha` / `iceman` / `tinsel-alpha` 等未归类端点）。
- 页面「缓存比例」区块（默认选中 `deepseek-v4.1-flash` 行）：**96%**（已缓存 182T / 未缓存 6.7T）；榜首 `seaglass-alpha` 97.7%。

---

> 引用须署名 **OpenCode Data（opencode.ai/data）**，并抄录页面顶部更新时间 **2026-12-06 UTC 10:16（GMT+8 18:16）**。

