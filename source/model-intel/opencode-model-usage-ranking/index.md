---
title: OpenCode 模型调用量排名（2026-12-05 快照）
date: 2026-12-05
---

> 官方调用量周榜、日榜、地理分布与作者份额快照。数据抓取日 **2026-12-05**。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-12-05T09:13:00Z**，即「**已更新 12月5日, UTC 09:13**」（GMT+8 17:13），抓取 2026-12-05。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项加总推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（DEC 4 单日）；国家与作者份额 = 页面「DEC 5」当日口径。
> 🔑 周榜、国家与作者份额可由 SSR HTML 直接解析；**日榜需点击「昨天」后读取**（本轮用浏览器点击取得）。字段单位 = **B（十亿 token）**。

---

## 一、周榜（滚动 7 日，截至 2026-12-05）

| 排名 | 模型 | 厂商 | Token 调用量 | 周环比（页面口径） |
| :--: | :--- | :--- | :----------: | :--------: |
| 01 | **deepseek-v4.1-flash** | DeepSeek | **186T** | **+1%** |
| 02 | **hy4-flash** | Tencent | **28T** | **-60%** |
| 03 | **seaglass-alpha** | — | **5.5T** | **+436%** |
| 04 | muse-spark-1.3-contributor | Meta | 4.1T | -12% |
| 05 | glm-5.3-flash | Zhipu | 3.6T | -9% |
| 06 | beam-1.0-501b-a23b | Reflection | 3.0T | -41% |
| 07 | mimo-v2.6-flash | Xiaomi | 3.0T | +8% |
| 08 | iceman | — | 2.3T | +19% |
| 09 | **step-5** | StepFun | 2.3T | **-67%** |
| 10 | glm-5.3 | Zhipu | 2.0T | -37% |
| 11 | gpt-6-luna | OpenAI | 1.2T | -2% |
| 12 | nemotron-3.5-super-vl | NVIDIA | 1.1T | +49% |
| 13 | nemotron-3.5-lightning | NVIDIA | 1.0T | +27% |
| 14 | deepseek-v4-pro | DeepSeek | 870B | -11% |
| 15 | flint-40b | Recursive | 685B | +40% |
| 16 | kimi-k3.1-pro | Moonshot | 534B | +43% |
| 17 | qwen3.8-flash | Qwen | 456B | +2% |
| 18 | claude-haiku-5-5 | Anthropic | 420B | -4% |

- **`deepseek-v4.1-flash` 186T 继续居首（+1%）**，作者份额 **80.9%**。
- **`hy4-flash` 28T（-60%）**：免费档退出、转付费后量级回落；但 Go 侧直接给 **$100 额度 / 60,700 次/5h**。
- **`seaglass-alpha` 5.5T（+436%）升至第 3**，对应 Zen 免费档；`step-5` 2.3T（-67%）更名后回落。
- **`hungerg` 已跌出前 18**（Go 侧 `hungerg-free` 也已退出）。
- **`minimax-m4` 新上榜**：日榜第 15（80B），Go / GOAT / OpenDesign / OpenRouter 同步上架。

## 二、日榜（DEC 4，单日）

| 排名 | 模型 | 厂商 | 当日 Token |
| :--: | :--- | :--- | :----------: |
| 01 | deepseek-v4.1-flash | DeepSeek | **30T** |
| 02 | **hy4-flash** | Tencent | **1.8T** |
| 03 | **seaglass-alpha** | — | 1.1T |
| 04 | muse-spark-1.3-contributor | Meta | 656B |
| 05 | glm-5.3-flash | Zhipu | 531B |
| 06 | mimo-v2.6-flash | Xiaomi | 489B |
| 07 | iceman | — | 458B |
| 08 | glm-5.3 | Zhipu | 264B |
| 09 | nemotron-3.5-super-vl | NVIDIA | 204B |
| 10 | nemotron-3.5-lightning | NVIDIA | 186B |
| 11 | gpt-6-luna | OpenAI | 178B |
| 12 | beam-1.0-501b-a23b | Reflection | 150B |
| 13 | flint-40b | Recursive | 119B |
| 14 | deepseek-v4-pro | DeepSeek | 116B |
| 15 | **minimax-m4** | MiniMax | **80B** |
| 16 | iceman-contributor | — | 79B |
| 17 | kimi-k3.1-pro | Moonshot | 78B |
| 18 | qwen3.8-flash | Qwen | 68B |

> 日榜仍由 **DeepSeek 领跑（30T）**，`hy4-flash` 1.8T 居次；第 3 名 `seaglass-alpha` 1.1T。页面切换「昨天」后**不显示日环比**，故本表不填该列。

## 三、前 5 国家每日市场份额（页面「地理分布」，DEC 5 2026）

| 排名 | 国家 / 地区 | Token | 份额 |
| :--: | :--- | ------: | :----: |
| 01 | 中国 | **375T** | **21%** |
| 02 | 美国 | 196T | **11%** |
| 03 | 印度 | 80T | 4% |
| 04 | 德国 | 74T | 4% |
| 05 | 巴西 | 72T | 4% |

> 第 6 位起：日本 70T 4%、俄罗斯 63T 4%、印度尼西亚 46T 3%。
> 页面按国家/地区列示，**中国港澳台分别统计**；本表只取前 5，不合并、不推算总量。

## 四、市场份额统计（按模型作者，DEC 5 2026）

> 来源区块：[opencode.ai/zh/data#market-share](https://opencode.ai/zh/data#market-share)（"按模型作者比较 token 份额"）。

| 排名 | 厂商 | 份额 |
| :--: | :--- | :----: |
| 1 | **DeepSeek** | **80.9%** |
| 2 | **Tencent（腾讯）** | **4.9%** |
| 3 | Other（未归类 / stealth） | 7.5% |
| 4 | Zhipu（智谱） | 1.8% |
| 5 | Meta | 1.5% |
| 6 | Xiaomi | 1.4% |
| 7 | NVIDIA | 1.0% |
| 8 | Reflection | 0.5% |
| 9 | **MiniMax** | **0.4%** |

- **DeepSeek 份额跃升至 80.9%**（上周 64.2%）；Tencent 随 `hy4-flash` 免费档退出降至 4.9%。
- **Other 7.5%**（含 `seaglass-alpha` / `iceman` / `hungerg` 等未归类端点）。
- 页面「缓存比例」区块：**全站 97%**（已缓存 2.2T / 未缓存 68.4B）。

---

> 引用须署名 **OpenCode Data（opencode.ai/data）**，并抄录页面顶部更新时间 **2026-12-05 UTC 09:13（GMT+8 17:13）**。