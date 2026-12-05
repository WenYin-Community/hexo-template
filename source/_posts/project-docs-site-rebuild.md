---
title: "把上游文档站从 0.2.x 重建到当前版：Docusaurus 与文档审计"
author: "学姐大人"
date: 2026-12-05
categories:
  - "开发工具"
tags:
  - "docs"
  - "docusaurus"
  - "github-pages"
  - "audit"
  - "picoclaw"
---

接手一个项目的文档站，最常见的错觉是「文档能打开就没问题」。实际打开一看：站点主体还是 0.2.x 的内容，changelog 只更新到 v0.2.8，中文页是逐行复制的英文错误——而代码已经跑到 0.7.x 了。

这篇记的是给 PicoClaw 重建文档站的过程：从只读的上游仓库搬出来、以代码为事实源重新定基线、把配置字段全部对齐，最后部署到 GitHub Pages。

<!-- more -->

## 一、先确认仓库权限，别急着改

`docs.picoclaw.io` 由 `sipeed/picoclaw_docs` 的 GitHub Pages + 自定义域名提供。看起来「改这个仓库就行」，实际上两个 GitHub 账号对它都只有 **pull 权限**——既不能 push，也改不了自定义域名。

硬改是没有出路的。可行的做法是：把站点复制到有写权限的仓库（这里是 `wenyinos/picoclaw` 的 `site/` 目录），用 Docusaurus 3.10 重建，部署到 `wenyinos.github.io/picoclaw/`，并在站点里保留上游署名。**fork 不了就镜像，别在别人的只读仓库上耗。**

一个容易忽略的配置：`baseUrl`。部署在子路径下必须写 `baseUrl=/picoclaw/`，否则所有静态资源 404；`url` 用 `https://wenyinos.github.io`。另外上游站点带 pt-BR 语言包，这里只保留 `en` 和 `zh-Hans`，少一半翻译维护量。

## 二、定基线：以代码和 CHANGELOG 为事实源

文档滞后的项目，文档本身不能当参考。定基线用的是三样东西：

- `CHANGELOG.md`——版本演进和功能上线时间；
- 当前代码——`pkg/config/config.go:28 CurrentVersion=3` 这类硬事实；
- `config.example.json`——配置字段的唯一权威清单。

由此得出 0.7.26 基线的真实数字：主库 Schema v4、配置 Schema v3、**42 个 Provider ID**、**22 种渠道类型**、18 个 memory CLI 子命令、42 条 memory 路由。这些数字全部写进文档首页，后续每版按它核对。

## 三、全站修正：配置文档是重灾区

审计下来最严重的问题不是「缺页」，是**配置文档系统性错误**：

- **16 个文件仍写 `"version": 2`**：配置 Schema 已经 v3，按旧文档写的配置会触发严格 unknown-field 校验失败；
- **顶层 `channels` 已经改成 `channel_list`**，每项还要带 `type` 和 `settings`——旧写法直接启动失败；
- **`agents.defaults.model` 在 V2→V3 迁移里被删了**，新字段是 `model_name` / `model_fallbacks`，对应环境变量是 `PICOCLAW_AGENTS_DEFAULTS_MODEL_NAME`；
- 中文页是英文页的逐行复制，英文页本身就有错，等于错误翻倍。

修正方式是把所有页面的配置示例按 `config.example.json` 重写一遍，再逐页核对。新增三页：`memory`、`memory-schema-v4`、`memory-operations`——记忆系统是 0.7.x 的核心能力，之前文档里一个字都没有。

## 四、文档与代码的同步检查清单

重建后留了一份可复用的核对清单：

1. 配置 Schema 版本与 `CurrentVersion` 一致；
2. 每个渠道类型都有 en/zh 两页，逐一 `curl` 到 200（22 个渠道 × 2 = 44 个 URL）；
3. Provider 数量、CLI 子命令、API 路由数与代码里的常量对齐；
4. 首页版本徽标与实际 tag 一致；
5. 构建 0 warning / 0 error（`npm run build`）。

## 五、Launcher 的链接与构建产物

应用内（Launcher/托盘）的文档链接也要跟着改——3 处后台/托盘入口改指新站，并移除「该渠道无文档」的排除逻辑。

这里有个容易翻车的点：`web/backend/dist` 是**构建产物**，直接改源码不会生效，必须 `pnpm run build:backend` 或 `make build-launcher` 重新打包，否则用户点开的还是旧链接。

## 六、部署与验证

- 提交 `54d41624` 后 Pages run `46883722558` 成功，线上 HTTP 200；
- 本地 `npm run build` 0 warning / 0 error；
- 22 个渠道的 en/zh 文档逐一 200；
- Launcher 打包后从托盘点进文档，确认跳到新站。

## 总结

文档站重建的难点不在 Docusaurus，在**承认旧文档不可信**：

- 先确认写权限，只读就镜像；
- 以代码和 CHANGELOG 为事实源，重新列出所有数字；
- 配置示例全部按 `config.example.json` 重写，别信旧页面；
- 构建产物（`dist`）不进源码修改的账，要重新打包。

一句话：**文档的准确性不是写出来的，是拿代码核对出来的。**
