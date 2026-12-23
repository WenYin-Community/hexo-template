---
title: OpenCode 模型调用量排名（2026-12-23 快照）
date: 2026-12-23
---

官方调用量周榜、日榜、地理分布与作者份额快照。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-12-23T04:15:28Z**，即「**已更新 12月23日, UTC 04:15**」（GMT+8 12:15），抓取 2026-12-23。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项相加推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（DEC 23 单日）；作者份额取页面 `#market-share` 的 **DEC 23 日行**与 **DEC 21–23 周行**。
> 🔑 周榜、日榜、国家与作者份额可由 SSR HTML 直接解析；日榜 RSC 数据已内嵌完整数组。字段单位 = **B（十亿 token）**，表中 T = 1,000B。

---

## 一、周榜（滚动 7 日，截至 2026-12-23）

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比（页面口径） |
| :--: | :--- | :--- | :----------: | :--------: |
| 01 | **deepseek-v4.1-flash** | DeepSeek | **249.1T** | **+12%** |
| 02 | **subq-savant-1.4** | Subquadratic | **47.6T** | **+33%** |
| 03 | **muse-ember-1.1** | Meta | **14.7T** | **-67%** |
| 04 | hy4-flash | Tencent | 9.2T | +2% |
| 05 | **deepseek-v4.1-flash-fast** | DeepSeek | 3.9T | **+609%** |
| 06 | iceman | — | 3.4T | +2% |
| 07 | mimo-v2.6-flash | Xiaomi | 2.5T | -21% |
| 08 | glm-5.3-flash | Zhipu | 2.0T | -36% |
| 09 | nemotron-3.5-lightning | NVIDIA | 1.1T | -3% |
| 10 | glm-5.3 | Zhipu | 1.1T | -31% |
| 11 | gpt-6-luna | OpenAI | 975B | -28% |
| 12 | nemotron-3.5-super-vl | NVIDIA | 917B | -30% |
| 13 | beam-1.0-501b-a23b | Reflection | 726B | -1% |
| 14 | deepseek-v4-pro | DeepSeek | 528B | -29% |
| 15 | flint-1.1 | Recursive | 498B | +3% |
| 16 | kimi-k3.1-pro | Moonshot | 462B | -25% |
| 17 | iceman-contributor | — | 407B | +41% |
| 18 | claude-haiku-5.5 | Anthropic | 290B | -29% |

- **`deepseek-v4.1-flash` 249.1T（+12%）继续居首**，作者周份额 **74.9%**。
- **`subq-savant-1.4` 47.6T（+33%）稳居第 2**；`muse-ember-1.1` 14.7T（-67%）第 3。
- **`deepseek-v4.1-flash-fast` 3.9T（+609%）升至第 5**，新快照放量。
- **`seaglass-alpha` 已跌出前 18**；`tinsel-alpha` 亦未上榜。

## 二、日榜（DEC 23，单日）

| 排名 | 模型 | 厂商 | 当日 Token |
| :--: | :--- | :--- | :----------: |
| 01 | deepseek-v4.1-flash | DeepSeek | **46.7T** |
| 02 | subq-savant-1.4 | Subquadratic | **9.4T** |
| 03 | muse-ember-1.1 | Meta | **2.5T** |
| 04 | hy4-flash | Tencent | 1.75T |
| 05 | deepseek-v4.1-flash-fast | DeepSeek | 639B |
| 06 | iceman | — | 554B |
| 07 | mimo-v2.6-flash | Xiaomi | 425B |
| 08 | glm-5.3-flash | Zhipu | 380B |
| 09 | glm-5.3 | Zhipu | 200B |
| 10 | nemotron-3.5-lightning | NVIDIA | 181B |
| 11 | gpt-6-luna | OpenAI | 179B |
| 12 | nemotron-3.5-super-vl | NVIDIA | 137B |
| 13 | beam-1.0-501b-a23b | Reflection | 108B |
| 14 | deepseek-v4-pro | DeepSeek | 88B |
| 15 | flint-1.1 | Recursive | 83B |
| 16 | kimi-k3.1-pro | Moonshot | 80B |
| 17 | iceman-contributor | — | 66B |
| 18 | claude-haiku-5.5 | Anthropic | 52B |

> 日榜 **DeepSeek 46.7T（+1%）** 领跑，`subq-savant-1.4` 9.4T（+15%）第 2，`muse-ember-1.1` 2.5T 第 3。页面日榜视图不显示日环比列，括号内为 RSC 数组 `change` 字段。

## 三、前 5 国家每日市场份额（页面「地理分布」）

| 排名 | 国家 / 地区 | Token | 份额 |
| :--: | :--- | ------: | :----: |
| 01 | 中国 | **465.7T** | **21.0%** |
| 02 | 美国 | 257.0T | **11.6%** |
| 03 | 印度 | 94.9T | 4.3% |
| 04 | 德国 | 92.5T | 4.2% |
| 05 | 巴西 | 89.0T | 4.0% |

> 第 6 位起：日本 86.7T 3.9%、俄罗斯 83.7T 3.8%、印度尼西亚 55.1T 2.5%。
> 页面按国家/地区列示，**中国港澳台分别统计**；本表只取前 5，不合并、不推算总量。

## 四、市场份额统计（按模型作者）

### 4.1 DEC 23 日份额

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **74.6%** |
| 2 | **Subquadratic** | **15.2%** |
| 3 | **Meta** | **3.8%** |
| 4 | **Tencent（腾讯）** | **2.2%** |
| 5 | Zhipu（智谱） | 0.8% |
| 6 | Xiaomi | 0.7% |
| 7 | NVIDIA | 0.4% |
| 8 | Reflection | 0.2% |
| 9 | Other（未归类 / stealth） | 2.2% |

### 4.2 DEC 21–23 周份额

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **74.9%** |
| 2 | **Subquadratic** | **14.0%** |
| 3 | **Meta** | **4.0%** |
| 4 | **Tencent（腾讯）** | **2.7%** |
| 5 | Zhipu（智谱） | 1.0% |
| 6 | Xiaomi | 0.7% |
| 7 | NVIDIA | 0.5% |
| 8 | MiniMax | 0.1% |
| 9 | Other（未归类 / stealth） | 2.1% |

- **DeepSeek 日份额 74.6%、周份额 74.9%**；Subquadratic 日 15.2% / 周 14.0%（`subq-savant-1.4` 单模型）。
- **Meta 日 3.8% / 周 4.0%**（`muse-ember-1.1` 回落）；Tencent 2.2% / 2.7%。
- 页面「缓存比例」区块：`deepseek-v4.1-flash` 行 **96.5%**（已缓存 241.3T / 未缓存 8.7T）；最高 `muse-ember-1.1` 97.8%、`subq-savant-1.4` 96.8%。

---

> 引用须署名 **OpenCode Data（opencode.ai/data）**，并抄录页面顶部更新时间 **2026-12-23 UTC 04:15（GMT+8 12:15）**。
