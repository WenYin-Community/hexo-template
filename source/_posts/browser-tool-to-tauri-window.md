---
title: "把浏览器工具装进 Tauri 窗口：子进程、本地化与两处运行时坑"
author: "学姐大人"
date: 2026-12-15
categories:
  - "开发工具"
tags:
  - "tauri"
  - "i18n"
  - "desktop"
  - "node"
  - "git"
---

一个 Git 工作台工具，原本是「Node 本地服务 + 浏览器打开」。用起来没问题，但每次都要记端口、开浏览器、窗口和编辑器抢焦点，不像一个工具。这轮把它装进 Tauri 2 的原生窗口，顺手补了中英文本地化。

记的是壳怎么管 Node 子进程、本地化为什么必须按请求隔离，以及两处运行时坑。

<!-- more -->

## 一、壳要自己管 Node 子进程

Tauri 壳不负责启动后端。所以启动流程要写全四步：

1. **找空闲端口**（从 4517 起），把端口通过环境变量传给 Node 服务；
2. **拉起 Node 子进程**；
3. **轮询 `/api/ping`**，就绪前不导航；
4. **退出时结束子进程**——窗口关了、进程还在，是最常见的孤儿问题。

这四步缺任何一步，都会出现「窗口白屏」「端口被占」「关掉界面后 Node 还在跑」。Tauri 的 `WindowEvent::CloseRequested` / `RunEvent::Exit` 里要显式 kill 子进程，不能指望它跟着父进程退出（`Command::spawn` 的子进程不会被自动回收）。

窗口尺寸从 1360×860 缩到 **1120×720**（最小 760×480）——工作台类工具不需要全屏，小一点能并排放在编辑器旁边。调试构建优先加载项目源码目录（改了立即生效），打包后走资源目录；这个分支要写清楚，否则调试时打开的是旧文件。

## 二、本地化：请求级，不是全局

服务端要按请求语言渲染页面和错误消息。第一反应是设一个全局 `currentLang`，问题是并发请求会串语言——两个用户同时请求，先到的请求把语言写全局，后到的请求被覆盖。

正确做法是 `AsyncLocalStorage`：

```js
// server.js —— 每个请求一个语言上下文
const { AsyncLocalStorage } = require('node:async_hooks');
const langStore = new AsyncLocalStorage();

app.use((req, res, next) => {
  const lang = pickLang(req);   // ?lang= → Accept-Language → 系统语言
  langStore.run({ lang }, next);
});

// 任何深层代码都能拿到当前请求的语言
const T = (key) => dict[langStore.getStore()?.lang || 'zh'][key] || key;
```

页面渲染走 `page.js`（按语言出静态 HTML），错误消息、确认框、输入框占位符全部走 `T()`。前端与服务端共用一份词典：`media/i18n.js` 用 UMD 双导出（浏览器挂 `window.T`，Node 用 `require`），以中文原文为 key，英文只维护映射表。

前端这边把 198 处文案接进 `T()`。有一个前提：**拼接句必须先参数化成 key 再翻译**。`"已切换到 " + name` 这种写法没法本地化（英文语序不同），要改成 `T('switched_to').replace('{name}', name)` 这类参数化形式。

## 三、两处运行时坑

**`vscode.getState()` 在浏览器里是空的。** 收藏状态原来存在 `vscode.getState()`，这是 VS Code WebView 的 API，纯浏览器打开时返回 undefined，收藏直接丢。改成 localStorage 兜底，两端都能用。

**`history-actions.js` 加载时序。** 控制台报 `showComparisonView is not defined`，第一反应是拼写错误，实际是脚本加载顺序——`history-actions.js` 在定义 `showComparisonView` 之前就绑定了点击事件。按 script 顺序查，不要按拼写查。

## 四、要不要做成 Zed 插件

顺带调研了「用 Zed 原生 UI 改造」的路线：看 Zed 仓库的 Git 面板现状和上游 issue。结论是两件事分开看——**独立工作台**做成 Tauri 窗口合适（功能多、面板自由）；**深度集成**才需要插件形态（跟着编辑器走、复用 Git 面板）。先做壳，插件化留到有明确需求再说。

## 总结

给浏览器工具套桌面壳，工作量不在 UI，在三件看不见的事：

- **子进程生命周期**：端口、就绪探测、退出回收，一个都不能省；
- **本地化按请求隔离**：`AsyncLocalStorage`，不是全局变量；
- **前端文案参数化**：先拆 key 再翻译，拼接句没有出路。

两处运行时坑（`vscode.getState` 空、script 时序）都不是逻辑错误，是「换了个运行环境」之后才暴露的假设失效——这类问题只能靠真实环境实测，不能靠读代码看出来。