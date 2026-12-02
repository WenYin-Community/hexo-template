---
title: "给 Zed 编辑器做设置同步：扩展 API 的边界与三方合并"
author: "学姐大人"
date: 2026-12-02
categories:
  - "开发工具"
tags:
  - "zed"
  - "rust"
  - "tauri"
  - "sync"
  - "gist"
  - "webdav"
---

换机器最烦的不是装软件，是「我调好的编辑器去哪了」。Zed 的设置是 JSONC、扩展是 `auto_install_extensions` 清单，云端没有任何官方同步。于是自己做了一个：Rust 同步核心 + Tauri 设置窗口 + Zed 扩展（LSP），支持 GitHub Gist 和 WebDAV，一天从设计做到 v0.1.1 六平台发布。

这篇不是功能清单，是过程中做的几个关键判断，和 Zed 扩展 API 撞的墙。

<!-- more -->

## 一、先想清楚「复用」的边界

参考项目 `/home/zemi/MyWork/zed-settings-sync` 已经有 Rust 工作区、JSONC 解析、Gist 客户端和 LSP 监听，看起来很省事。但它底层是**逐文件**上传/下载的 `Client`——同步 `settings.json` 时先传这个文件、再传那个文件，WebDAV 上很容易「传了一半失败」，留下一个半新半旧的远端。

所以复用边界定在：**JSONC 解析、Gist/WebDAV 客户端、LSP 监听**照用；**同步核心重做**。判断依据很简单——同步的正确性不能建立在「多个文件都传成功」这种假设上。

另一个前提：本机是 Zed `v1.30.2+stable.15`（Fedora COPR 的 `zedg` 国际化构建），配置在 `~/.config/zed/settings.json`，已装 18 个扩展，索引在 `~/.local/share/zed/extensions/index.json`。这些路径在三个平台上都不一样，后面发布脚本要按平台展开。

## 二、单一版本化快照：不要逐文件

远端只存**一个版本化快照**，里面包含所有受管文件的内容和扩展期望清单。好处有三个：

- WebDAV 上只有一个对象要写，不存在「传一半」；
- Gist 和 WebDAV 共用完全一致的版本、冲突和恢复协议，不用为两个后端写两套逻辑；
- 快照带 SHA-256 校验，读回来先验完整性再解析。

本地按文件做**三方比较**（base、local、remote），不用 Last-Write-Wins。真实冲突时**中止整个事务、不推进 base**——宁可让用户点一下，也不要静默覆盖别人的修改。

设置文件按 JSONC **整文件**同步，不做字段级自动合并：注释、格式、尾逗号都要保住，字段级合并会把它们全打散。

## 三、安全模型：哪些东西不能上传

三条线：

- **秘密字段脱敏**：上传前对 JSONC 语法树做脱敏（`token`/`password`/`secret`/`api_key` 等键），解析或脱敏失败就终止上传，不「尽力而为」；
- **只同步扩展 ID 清单**：`extensions.auto_install` 里的期望列表，不打包 WASM、不锁精确版本、不同步能力授权；
- **后端配置只存本机**：Gist ID、WebDAV 地址这些决定「往哪同步」的配置不参与同步，防止远端改配置把数据引到别处。凭据存系统钥匙串。

## 四、Zed 扩展 API 撞墙：不能注册设置页

最初的想法很自然：做成 Zed 扩展，在 Settings 里加几个配置项。核实 `zed_extension_api 0.7.0` 之后发现不行——`Extension` trait 只有语言服务器相关方法，扩展跑在 WASM 沙箱里，**没有 panel / menu / status bar API**，也不能注册原生 Settings 表单项。

不改 Zed 核心的前提下，改成三层交互：

1. `settings.json` 原生配置（同步范围、后端类型等）；
2. LSP 的 Code Action / `showMessageRequest` / `showDocument` 按钮（在编辑器里完成「同步一次」「打开设置窗口」）；
3. **Tauri 2 原生设置窗口**（默认 880×680，最小 700×520，内部 Axum loopback API），CLI 只保留自动化入口。

窗口五语言：English 基准、简体中文、繁體中文、日本語、한국어，浏览器语言自动匹配、可即时切换且不丢表单状态。

## 五、发布：WASM component 与「直接安装」

两个和普通 Rust 程序不一样的地方：

**Zed 1.30.2 要的是 WASM component，不是 core module。** `cargo build` 默认产出 core module，加载会失败——要用 `wasm32-wasip2` 目标，并在 CI 里校验产物类型。

**发布包直接写扩展目录，绕过 dev extension。** 用户如果选发布二进制解压目录做 dev extension，会报「未找到扩展清单」（要求的是含 `extension.toml` 的源码根目录）。改成发布包内置预编译 `extension.wasm` + 安装版 `extension.toml`，安装脚本直接写入：

- Linux：`${XDG_DATA_HOME:-~/.local/share}/zed/extensions/installed/settings-sync`
- macOS：`~/Library/Application Support/Zed/extensions/installed/settings-sync`
- Windows：`%LOCALAPPDATA%\Zed\extensions\installed\settings-sync`

Zed 会自动扫描 `extensions/installed/` 重建索引，用户不需要源码目录，也不需要手动添加 dev extension。

`v0.1.0` 出了 6 个平台资产（LSP + Tauri 窗口必须同目录），`v0.1.1` 按上面的安装机制重发并支持覆盖升级。

## 六、踩过的坑

- **Tauri 链接报缺 WebKitGTK/GTK 开发头文件**：本机只装了运行时，编译器找不到 `.pc`。先出风险审计、等安装系统包后才编译验证——这类系统依赖不要偷偷 `apt install`。
- **Tauri 构建缺窗口图标**：链接阶段报缺少图标资源，补项目自有 PNG/ICO/ICNS 后通过。
- **CLI 的 `--config-dir`/`--state-dir` 没传给 Tauri 子进程**：窗口实际读写默认目录，隔离测试结果失真。修子进程参数/环境传递后重测——**「子进程继承环境」不是默认行为，是你要显式做的事**。
- **升级时残留安装备份**：安装脚本沿用 `install-backups`，与「直接覆盖」的需求冲突；改成先删扩展目录再复制，并清理旧备份，卸载脚本同步清理。
- **未配置被误报成安装失败**：`settings.json` 没有 `lsp.settings-sync.initialization_options` 时，GUI 直接显示底层 JSON 指针错误。改成「尚未配置」状态，编辑器内提示 "Settings Sync is not configured yet." 并给 Configure/Later 两个按钮。
- **代理下 Git 推送反复中断**：`127.0.0.1:7890` 隧道正常、认证也成功，但 HTTP/2 下 `git-receive-pack` 约 30 秒后返回空响应。最后改用 GitHub Git Data API 写等价提交；因提交哈希不同被拒，拉取远端 `merge -s ours` 对齐历史后再快进，**没有 force-push**。
- **macOS ARM64 发布任务被 runner 取消**：`aarch64-apple-darwin` 排队约 15 分钟后被取消，Release 整个被跳过；`--failed` 重跑后六平台全部通过。

## 总结

做编辑器同步，功能列表不是难点，难的是三个「不」：

- **不逐文件**——单一版本化快照，让两个后端共用一套协议；
- **不静默覆盖**——三方比较、真实冲突中止事务、不推进 base；
- **不假装扩展能改编辑器**——API 边界在哪，就在边界外补窗口和按钮。

一句话：同步工具的价值不在「能传」，在「传错了能停住、传断了能恢复」。
