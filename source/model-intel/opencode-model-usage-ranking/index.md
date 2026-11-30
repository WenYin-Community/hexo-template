---
title: OpenCode 模型调用量排名（2026-11-30 快照）
date: 2026-11-30
---

> 官方调用量周榜、日榜、地理分布与作者份额快照。数据抓取日 **2026-11-30**。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-11-30T11:06:33Z**，即「**已更新 11月30日, UTC 11:06**」（GMT+8 19:06），抓取 2026-11-30。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项加总推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（NOV 29 单日）；国家与作者份额 = 页面「NOV 30」当日口径。页面另有「New Models / 独立用户 / 会话成本 / 缓存比例」等区块，按本工作区口径不纳入本文档。
> 🔑 **数据获取方式**：周榜、国家与作者份额可由 SSR HTML 直接解析；**日榜需点击「昨天」后读取**（本轮用浏览器点击取得）。字段单位 = **B（十亿 token）**，故 169T = 169,000B。

---

## 一、周榜（滚动 7 日，截至 2026-11-30）

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比（页面口径） |
| :--: | :--- | :--- | :----------: | :--------: |
| 01 | **deepseek-v4.1-flash** | DeepSeek | **169T** | **-9%** |
| 02 | **hy4-flash** | Tencent | **69T** | **+31%** |
| 03 | **hungerg** | — | **8.8T** | **新** |
| 04 | beam-1.0-501b-a23b | Reflection | 4.5T | -14% |
| 05 | muse-spark-1.3-contributor | Meta | 4.1T | -16% |
| 06 | glm-5.3-flash | Zhipu | 3.5T | -35% |
| 07 | mimo-v2.6-flash | Xiaomi | 2.5T | -19% |
| 08 | glm-5.3 | Zhipu | 2.3T | -56% |
| 09 | **seaglass-alpha** | — | 1.7T | **新** |
| 10 | iceman | — | 1.6T | +8% |
| 11 | gpt-6-luna | OpenAI | 1.1T | -6% |
| 12 | deepseek-v4-pro | DeepSeek | 860B | -16% |
| 13 | tidepool-alpha | — | 846B | -57% |
| 14 | nemotron-3.5-lightning | NVIDIA | 729B | -9% |
| 15 | nemotron-3.5-super-vl | NVIDIA | 651B | -30% |
| 16 | flint-40b | Recursive | 434B | -11% |
| 17 | **kimi-k3.1-pro** | Moonshot | 434B | **+132%** |
| 18 | qwen3.8-flash | Qwen | 403B | -4% |

- **`deepseek-v4.1-flash` 169T 继续居首（-9%）**；`hy4-flash` 69T 稳居第 2（+31%），两者合计占周榜绝大部分。
- **`hungerg` 升至第 3（8.8T）**，页面未标厂商；Go 侧对应 `hungerg-free` 免费档。
- **`seaglass-alpha` 新上榜第 9（1.7T）**，对应 Zen 新免费档 `seaglass-alpha-free`；`tidepool-alpha` 同期 -57%。
- **`kimi-k3.1-pro` +132% 至第 17**，与 Go 侧额度上调至 $60 同步；`glm-5.3` -56%，与额度回落 $200 同步。
- **`minimax-m3.1-flash` 已跌出前 18**，免费档转付费后的退潮完成。

## 二、日榜（NOV 29，单日）

| 排名 | 模型 | 厂商 | 当日 Token |
| :--: | :--- | :--- | :----------: |
| 01 | deepseek-v4.1-flash | DeepSeek | **23T** |
| 02 | **hy4-flash** | Tencent | **11T** |
| 03 | **hungerg** | — | 1.4T |
| 04 | beam-1.0-501b-a23b | Reflection | 693B |
| 05 | muse-spark-1.3-contributor | Meta | 505B |
| 06 | **seaglass-alpha** | — | 460B |
| 07 | glm-5.3-flash | Zhipu | 409B |
| 08 | mimo-v2.6-flash | Xiaomi | 336B |
| 09 | iceman | — | 272B |
| 10 | glm-5.3 | Zhipu | 264B |
| 11 | gpt-6-luna | OpenAI | 130B |
| 12 | deepseek-v4-pro | DeepSeek | 115B |
| 13 | nemotron-3.5-lightning | NVIDIA | 109B |
| 14 | nemotron-3.5-super-vl | NVIDIA | 93B |
| 15 | kimi-k3.1-pro | Moonshot | 75B |
| 16 | flint-40b | Recursive | 66B |
| 17 | claude-haiku-5-5 | Anthropic | 46B |
| 18 | qwen3.8-flash | Qwen | 45B |

> 日榜仍由 **DeepSeek 领跑（23T）**，`hy4-flash` 11T 居次；第 3 名 `hungerg` 1.4T。页面切换「昨天」后**不显示日环比**，故本表不填该列。

## 三、前 5 国家每日市场份额（页面「地理分布」，NOV 30 2026）

| 排名 | 国家 / 地区 | Token | 份额 |
| :--: | :--- | ------: | :----: |
| 01 | 中国 | **348T** | **20%** |
| 02 | 美国 | 189T | **11%** |
| 03 | 印度 | 79T | 5% |
| 04 | 德国 | 71T | 4% |
| 05 | 巴西 | 69T | 4% |

> 第 6 位起：日本 67T 4%、俄罗斯 57T 3%、印度尼西亚 45T 3%、新加坡 41T 2%。
> 页面按国家/地区列示，**中国港澳台分别统计**；本表只取前 5，不合并、不推算总量。

## 四、市场份额统计（按模型作者，NOV 30 2026）

> 来源区块：[opencode.ai/zh/data#market-share](https://opencode.ai/zh/data#market-share)（"按模型作者比较 token 份额"）。

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **64.2%** |
| 2 | **Tencent（腾讯）** | **23.6%** |
| 3 | Other（未归类 / stealth） | 5.8% |
| 4 | Zhipu（智谱） | 2.0% |
| 5 | Reflection | 1.5% |
| 6 | Meta | 1.3% |
| 7 | Xiaomi | 0.9% |
| 8 | NVIDIA | 0.4% |
| 9 | **MiniMax** | **0.2%** |

- **DeepSeek 64.2% + Tencent 23.6% 合计 87.8%**；`hy4-flash` 仍是 Tencent 份额的唯一驱动力。
- **MiniMax 0.2%**，`minimax-m3.1-flash` 已跌出周榜前 18。
- 页面「缓存比例」区块：**全站 97%**（已缓存 1.6T / 未缓存 56.6B）。

---

> 引用须署名 **OpenCode Data（opencode.ai/data）**，并抄录页面顶部更新时间 **2026-11-30 UTC 11:06（GMT+8 19:06）**。
