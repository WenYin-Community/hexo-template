---
title: OpenCode 模型调用量排名（2026-12-29 快照）
date: 2026-12-29
---

官方调用量周榜、日榜、地理分布与作者份额快照。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据来源：**OpenCode Data（[opencode.ai/data](https://opencode.ai/data)）**，页面内嵌 `updatedAt` = **2026-12-29T10:10:17Z**，即「**已更新 12月29日, UTC 10:10**」（GMT+8 18:10），抓取 2026-12-29。
> 口径：本文档**只保留周榜、日榜、前 5 国家每日市场份额、按作者市场份额四项**，均为页面原值；**不做累计用量计算**（不由日榜推周量、不由分项相加推总量、不计算名次间差值）。
> ⚠️ 周榜 = 页面「7 天」口径（滚动 7 日）；日榜 = 页面「昨天」口径（DEC 28–29 单日）；作者份额取页面 `#market-share` 的 **DEC 29 日行（进行中）**、**DEC 28 完整日行**与 **DEC 28–29 / DEC 21–27 周行**。
> 🔑 周榜、日榜、国家与作者份额均由 SSR HTML 内嵌 RSC 数据完整解析。周/日榜字段单位 = **B（十亿 token）**，表中 T = 1,000B；国家与作者份额表原值单位为 **T**。

---

## 一、周榜（滚动 7 日 Top 18）

| 排名 | 模型 | 模型 ID | 作者 | 调用量 | 环比变化 |
|---:|---|---|---|---:|---:|
| 1 | DeepSeek V4.1 Flash | `deepseek-v4.1-flash` | DeepSeek | 269.6T (269,575B) | -4% |
| 2 | Muse Ember 1.1 | `muse-ember-1.1` | Meta | 15.9T (15,940B) | -13% |
| 3 | Hy4.1 flash | `hy4.1-flash` | Tencent | 13.1T (13,087B) | — |
| 4 | SubQ Savant 1.4 | `subq-savant-1.4` | Subquadratic | 9.3T (9,284B) | -82% |
| 5 | deepseek-v4.1-flash-fast | `deepseek-v4.1-flash-fast` | DeepSeek | 3.8T (3,806B) | -11% |
| 6 | iceman | `iceman` | Unknown | 3.0T (2,973B) | -25% |
| 7 | MiMo-V2.6-Flash | `mimo-v2.6-flash` | Xiaomi | 2.1T (2,135B) | -27% |
| 8 | Hy4 flash | `hy4-flash` | Tencent | 2.0T (2,002B) | -81% |
| 9 | GLM-5.3-Flash | `glm-5.3-flash` | Zhipu | 1.9T (1,869B) | -22% |
| 10 | Kimi K3.2 Flash | `kimi-k3.2-flash` | Moonshot | 1.5T (1,540B) | — |
| 11 | Nemotron 3.5 Lightning 30B A3B | `nemotron-3.5-lightning` | NVIDIA | 1.4T (1,353B) | +8% |
| 12 | Beam 1.0 501B A23B | `beam-1.0-501b-a23b` | Reflection | 1.3T (1,321B) | +60% |
| 13 | nemotron-3.5-super-vl | `nemotron-3.5-super-vl` | NVIDIA | 1.1T (1,124B) | +4% |
| 14 | SubQ Savant 1.5 | `subq-savant-1.5` | Subquadratic | 1.1T (1,088B) | — |
| 15 | GLM-5.3 | `glm-5.3` | Zhipu | 1.0T (989B) | -21% |
| 16 | GPT-6 Luna | `gpt-6-luna` | OpenAI | 0.8T (840B) | -27% |
| 17 | iceman-contributor | `iceman-contributor` | Unknown | 0.8T (789B) | +78% |
| 18 | Flint 1.1 | `flint-v1.1` | Recursive | 0.8T (758B) | +34% |

---

## 二、日榜（单日 Top 18）

| 排名 | 模型 | 模型 ID | 作者 | 调用量 | 环比变化 |
|---:|---|---|---|---:|---:|
| 1 | DeepSeek V4.1 Flash | `deepseek-v4.1-flash` | DeepSeek | 49.1T (49,139B) | +30% |
| 2 | Muse Ember 1.1 | `muse-ember-1.1` | Meta | 2.7T (2,728B) | +16% |
| 3 | Hy4.1 flash | `hy4.1-flash` | Tencent | 2.7T (2,701B) | +19% |
| 4 | deepseek-v4.1-flash-fast | `deepseek-v4.1-flash-fast` | DeepSeek | 0.7T (695B) | +10% |
| 5 | iceman | `iceman` | Unknown | 0.5T (478B) | -2% |
| 6 | Kimi K3.2 Flash | `kimi-k3.2-flash` | Moonshot | 0.5T (464B) | +181% |
| 7 | MiMo-V2.6-Flash | `mimo-v2.6-flash` | Xiaomi | 0.4T (364B) | +17% |
| 8 | GLM-5.3-Flash | `glm-5.3-flash` | Zhipu | 0.3T (341B) | +56% |
| 9 | SubQ Savant 1.5 | `subq-savant-1.5` | Subquadratic | 0.2T (232B) | +61% |
| 10 | Beam 1.0 501B A23B | `beam-1.0-501b-a23b` | Reflection | 0.2T (215B) | +2% |
| 11 | Nemotron 3.5 Lightning 30B A3B | `nemotron-3.5-lightning` | NVIDIA | 0.2T (211B) | -1% |
| 12 | GLM-5.3 | `glm-5.3` | Zhipu | 0.2T (205B) | +59% |
| 13 | nemotron-3.5-super-vl | `nemotron-3.5-super-vl` | NVIDIA | 0.2T (199B) | +6% |
| 14 | GPT-6 Luna | `gpt-6-luna` | OpenAI | 0.2T (151B) | +51% |
| 15 | iceman-contributor | `iceman-contributor` | Unknown | 0.1T (136B) | -3% |
| 16 | Flint 1.1 | `flint-v1.1` | Recursive | 0.1T (123B) | +7% |
| 17 | DeepSeek V4 Pro | `deepseek-v4-pro` | DeepSeek | 0.1T (85B) | +31% |
| 18 | Kimi K3.1 Pro | `kimi-k3.1-pro` | Moonshot | 0.1T (78B) | +54% |

---

## 三、前 5 国家每日市场份额（#geo-breakdown）

| 排名 | 国家 / 地区 | 代码 | 大洲 | Token 调用量 | 份额 |
|---:|---|---|---|---:|---:|
| 1 | 中国 | `CN` | 亚洲 (AS) | 505.2T | 21.2% |
| 2 | 美国 | `US` | 北美 (NA) | 279.5T | 11.7% |
| 3 | 印度 | `IN` | 亚洲 (AS) | 101.7T | 4.3% |
| 4 | 德国 | `DE` | 欧洲 (EU) | 99.7T | 4.2% |
| 5 | 巴西 | `BR` | 南美 (SA) | 94.3T | 4.0% |

---

## 四、按作者市场份额（#market-share）

### 4.1 日行对比（DEC 28 完整日 vs DEC 29 截至 UTC 10:10）

| 作者 | DEC 28 完整日份额 | DEC 28 Token | DEC 29 当日份额（进行中） | DEC 29 Token |
|---|---:|---:|---:|---:|
| **DeepSeek** | **84.7%** | 49.92T | **85.3%** | 21.48T |
| **Tencent** | 4.6% | 2.73T | 4.4% | 1.11T |
| **Meta** | 4.6% | 2.73T | 4.4% | 1.12T |
| **Zhipu** | 1.0% | 0.57T | 1.0% | 0.24T |
| **Xiaomi** | 0.7% | 0.41T | 0.6% | 0.16T |
| **NVIDIA** | 0.7% | 0.41T | 0.6% | 0.15T |
| **Subquadratic** | 0.5% | 0.28T | 0.5% | 0.13T |
| **Reflection** | 0.4% | 0.21T | 0.4% | 0.09T |
| **Other** | 2.8% | 1.68T | 2.8% | 0.71T |
| **页面总计（原值）** | — | **58.94T** | — | **25.18T** |

### 4.2 周行对比（DEC 21–27 完整周 vs DEC 28–29 本周进行中）

| 作者 | DEC 21–27 完整周份额 | DEC 21–27 Token | DEC 28–29 本周份额 | DEC 28–29 Token |
|---|---:|---:|---:|---:|
| **DeepSeek** | **79.1%** | 296.74T | **84.9%** | 71.40T |
| **Subquadratic** | 7.3% | 27.48T | 0.5% | 0.40T |
| **Meta** | 4.6% | 17.13T | 4.6% | 3.85T |
| **Tencent** | 4.0% | 14.87T | 4.6% | 3.84T |
| **Zhipu** | 0.9% | 3.41T | 1.0% | 0.81T |
| **Xiaomi** | 0.7% | 2.74T | 0.7% | 0.58T |
| **NVIDIA** | 0.7% | 2.56T | 0.7% | 0.56T |
| **MiniMax** | 0.1% | 0.43T | 0.1% | 0.09T |
| **Other** | 2.5% | 9.56T | 3.1% | 2.60T |
| **页面总计（原值）** | — | **374.92T** | — | **84.11T** |
