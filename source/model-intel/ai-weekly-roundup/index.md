---
title: AI 大模型一周汇总：12-23 → 12-29
date: 2026-12-29
---

模型发布、平台清单、额度与渠道变化的滚动窗口综述。

[← 返回「模型情报」合集](/model-intel/)

---

> 数据窗口：**2026-12-23 → 2026-12-29**（6 天）。抓取时间：**2026-12-29**。
> 数据来源：OpenRouter / OpenCode Go / OpenCode Zen / CommandCode 清单 API、BeevR、LLM Gateway、36Kr、公开新闻检索。
> 口径：模型价格均为**每百万 token 美元价**（除注明人民币者）；折算汇率 **1 USD = 6.7002 CNY**（中国外汇交易中心 **2026-12-29** 中间价，较上一交易日 6.7017 上调 15 基点；第三方 ER-API 6.6916 / Frankfurter 6.6831）；涨跌配色**涨 = 红、跌 = 绿**。
> ⚠️ 平台侧数字均为 **2026-12-29 实测**；OpenRouter 渠道价为抓取时刻快照，**不可跨日沿用**。

---

## 一、本周核心发布与迭代

| 日期 | 厂商 | 模型 / 事件 | 关键参数与定价 | 生态上线状态 |
|---|---|---|---|---|
| 2026-12-25 | Moonshot AI | **Kimi K3.2 Flash** 上线 OpenRouter | 1M 上下文，支持图文视频输入；API **$0.30 / $1.20**（缓存读取 **$0.006**），OpenRouter 当前仅 Moonshot AI 官方渠道 | OpenCode Go 已收录（$15/月档）、CommandCode 网关已上线（CLI 未入表） |
| 2026-12-24 | 腾讯混元 | **Tencent Hy4.1 Flash** 开源权重与 API | MoE 220B 总参 / 12B 激活，图文输入，1M 上下文；OpenRouter Tencent fp8 **$0.0350 / $0.1405**（50% 折扣），SiliconFlow fp8 **$0.0700 / $0.2810** | OpenRouter（4 渠道）、CommandCode 网关已上线；OpenCode Data 升至周榜/日榜第 3 |
| 2026-12-24 | InclusionAI (蚂蚁) | **Ling-3.3 Flash** 发布 | 开源 MoE 模型，面向高吞吐推理场景 | 已公开评测，尚未进入 OpenCode Go / CommandCode 列表 |
| 2026-12-23 | 智谱 Z.ai | **GLM-5.4** 开放权重 | 旗舰 Loop Transformer 架构（28 层双循环），支持文本/图像/视频，1M 上下文 / 128K 输出；API **$1.40 / $4.40**（与 GLM-5.3 同价） | OpenCode Go 已收录（$15/月档），OpenRouter 25 渠道 |
| 2026-12-22 | NVIDIA / Zyphra | **Nemotron-Labs Dory2.0 4B** & **ZONOS3-Small** | Dory2.0 4B 支持每 token 1–4 次循环调节速度/精度；ZONOS3-Small Apache-2.0 统一语音 TTS/ASR/理解 | 开源权重已发布 |

---

## 二、平台清单快照（2026-12-29 实测）

| 平台 | 模型总数 | 核心变化与口径说明 |
|---|---:|---|
| **OpenCode Go** | **42 ID** | 重点核实：`kimi-k3.2-flash`（$0.30/$1.20，月额度 $15）、`subq-savant-1.5`（$0.10/$0.50，月额度 $60） |
| **OpenCode Zen** | **145 款** | `-free` 免费档共 **9 款**（`subq-savant-1.4-free` 已退出） |
| **CommandCode** | **网关 119 / CLI 118** | CLI 升至 **`1.100.3`**；网关独有 2 款（`moonshotai/Kimi-K3.2-Flash`、`tencent/hy4.1-flash`），CLI 独有 1 款（`moonshotai/Kimi-K2.6`） |
| **OpenRouter** | **491 款** | `:free` 14 款 / `:batch` 93 款 / `~` 别名 29 款；本周新增 `kimi-k3.2-flash`、`hy4.1-flash`、`hy4.1-flash:tee` |

---

## 三、行业观察与价格动态

- **国产 Flash 模型价格战白热化**：`Hy4.1 Flash`（OpenRouter 腾讯官方 fp8 折后 **$0.035 / $0.1405**）与 `Kimi K3.2 Flash`（缓存命中 **$0.006/M**）相继上线，直接拉动低价高并发编程与 Agent 流量迁移——OpenCode Data 显示 **Hy4.1 flash** 已快速跃居双榜第 3（周榜 13.1T / 日榜 2.7T），**Kimi K3.2 Flash** 日榜环比大增 **+181%** 至第 6。
- **Loop Transformer 成为新方向**：智谱 `GLM-5.4` 与 NVIDIA `Nemotron-Labs Dory2.0 4B` 均通过循环层复用在不显著增加参数量的前提下提升推理深度，成为 12 月底开源社区关注焦点。
- **汇率快照**：2026-12-29 人民币对美元中间价报 **6.7002**（较上一交易日 6.7017 上调 15 基点）。

---

## 四、关联文档

- [OpenCode Go 模型配置指南（2026-12-29 实测）](/model-intel/opencode-go-model-guide/)
- [OpenCode Go 定价、请求数与性价比测算](/model-intel/opencode-go-pricing-comparison/)
- [AI 订阅档位横向对比：$10 档三家 · $20 档四家](/model-intel/ai-subscription-tiers/)
- [OpenCode 模型调用量排名（2026-12-29 快照）](/model-intel/opencode-model-usage-ranking/)
- [国产大模型官方 API vs OpenRouter 各渠道价格对比](/model-intel/china-llm-api-vs-openrouter-pricing/)
