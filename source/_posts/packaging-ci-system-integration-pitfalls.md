---
title: "跨平台打包与 CI 发布踩坑集：overlay 隔离层与 FreeBSD 移植"
author: "学姐大人"
date: 2026-10-11
categories:
  - "开发工具"
tags:
  - "packaging"
  - "ci"
  - "github-actions"
  - "electron"
  - "freebsd"
  - "linux"
---

打包这事最气人的不是报错，是 CI 绿着你也不知道包里少了个文件。另一类和编译无关，纯是发行版之间「同一个东西叫不同名字」。

下面这些是 RPM / DEB / Arch / Electron / AppImage 多平台打包和 CI 流水线上踩出来的，前半是通用的打包与 CI，后半是 overlay 隔离层与 FreeBSD 移植（单独一篇）。

<!-- more -->

<a id="packaging-ci-system-integration-pitfalls"></a>

## 跨平台打包与 CI 发布实践踩坑集

本文汇总开源项目打包分发（RPM / DEB / Arch PKGBUILD / Electron / AppImage）、GitHub Actions CI 流水线以及桌面系统集成中积累的踩坑记录。适用于需要同时发布多个平台产物的个人与团队项目。

<!-- more -->

## 一、Arch Linux 打包：LTO 根因排查

**现象**：PKGBUILD 在 CI 持续构建失败，报 `ld.lld: undefined symbol: sqlite3_errmsg` 等链接错误。

**排查弯路**：在 CI 上盲试了 5 轮、加了 3 个无依据的 workaround（换 rustup 工具链、改 linker、链系统 SQLite）都不解决。

**正确的复现方法**：本地 `podman run` 真实 `archlinux:base-devel` 容器，`makepkg` 逐步加标志复现：

```
干净构建成功 → 加基础 CFLAGS 仍成功 → 加 -flto=auto 立即复现
```

**根因**：Arch 的 makepkg **默认启用 LTO**，把 `-flto=auto` 注入 CFLAGS，使 SQLite/ring 的 C 对象带 LTO 位码，rustc 链接阶段无法解析符号。**修复**：PKGBUILD 清 LTO 标志 + `-C lto=off`。

**教训**：本地穷举时漏测了 LTOFLAGS，就该先在容器里完整复现再推 CI——"为什么要把 PKGBUILD 直接推上去盲试"。

**Arch 包规则补充**：

- Arch 没有独立的 `cargo` 包：`rust` 包 provides/conflicts/replaces cargo，`makedepends` 只列 `rust`（Fedora 相反：cargo/rust 是独立包，两个都要列）；
- Arch 官方只支持 x86_64（arm64 无官方镜像），ARM 用户按 AUR 惯例本地编译。

## 二、RPM / DEB 打包细节

- **`rpmbuild` 的 Source0** 指向 GitHub tag tarball 时需自备 `SOURCES/v0.9.x.tar.gz`，且顶层目录必须叫 `<name>-<version>/`；
- **`git archive` 只打已提交内容**——改动未提交则包里没有新功能（打包前的"忘记提交"会被静默吞掉）；
- **删除"冗余副本"前先核实**：`/usr/local/sbin` 是 `/usr/local/bin` 的软链接（usrmerge 布局），把它当冗余删掉时实际删除了 RPM 拥有的文件，导致命令失效——用 `rpm -qf` + 软链接解析确认；
- **DEB 构建 `dpkg-checkbuilddeps` 报缺 cargo/rustc**：CI 里 Rust 由 rustup 安装而非 apt 包，加 `-d` 跳过校验；
- RPM 卸载时被用户修改过的配置文件会另存为 `.rpmsave`——排查"配置不生效"时要检查。

## 三、GitHub Actions CI 陷阱

- **re-run 沿用旧 commit 的 workflow 定义**：修改过的 job 无法靠 re-run 生效，必须打新 tag；
- **`upload-artifact` 以通配符公共前缀为根保留子目录**，publish 时 `files: artifacts/*` 不递归 → 产物静默丢失（`sha256sum *` 遇目录报错又被 grep 吞掉，CI 依然绿色）；
- **容器化打包四连坑**：fpm 缺 rpmbuild/bsdtar 后端；容器无 C++ 工具链导致 node-gyp 编译失败（补 build-essential）；无 arm64 镜像要移除对应目标；容器内 git `dubious ownership` 拒绝操作（加 `safe.directory`）；
- **容器 shell 是 dash**：`[[` 与花括号展开均不可用；Debian 12 无 `magick`（只有 ImageMagick 6）——跨发行版脚本要按 POSIX 写；
- **`setup-android` 类 action 可能执行已移除的 SDK 工具**：某版本 action 执行已不存在的 `sdkmanager tools`，直接删掉该 action 即可；
- **workflow 里 YAML heredoc 缩进问题**会报 "workflow file issue"——改单行 `python3 -c` 更稳；
- **Ubuntu 自带 setuptools 与打包工具依赖的 setuptools_scm 不兼容**：`AttributeError: ignore_egg_info_in_manifest` → 钉 `setuptools_scm<10`；
- **依赖源被墙**：`dbus.freedesktop.org` 超时 → 换 gitlab.freedesktop.org；`raw.githubusercontent.com` 需代理时，`github.com` HTTPS git 不通可改 SSH 443。

## 四、Electron 应用打包（monorepo）

- **显示名与数据目录名解耦**：改 exe 显示名时若连带改了 electron-builder 的 productName，userData 目录会随之改变，导致与旧版本的数据（配置/凭据）不再共享；
- **四段版本号不可用**：`semver.coerce('3.14.3.1')` 得到 `3.14.3`，更新检测失效——跟主线大版本 + patch 自增更安全；
- **CI 打包缺运行时身份**：未显式设置生产环境标识时，产物是 Preview 身份、连的是测试后端（文件名还会带 `_TEST`）；
- **ImageMagick 写 ICNS 是假的**：只改扩展名、内容仍是 PNG，macOS 上失效 → 用 Pillow 按标准 TOC 生成 ic07–ic14；
- **rpm 与官方包共存冲突**：`/usr/lib/.build-id/*` 双份生成大量路径冲突 → fpm 传 `_build_id_links none`；
- **打包体积优化**：删掉依赖自带的非发行平台 prebuild 目录，80MB → 61MB。

## 五、桌面系统集成

**KDE Plasma 小工具（QML + Python）**：

- QML 内嵌 Python 用分号单行拼接 `; if ...:` 是语法错误，每次启动抛异常、下载从未执行——QML 里的 Python 代码必须真多行；
- **`configuration` 运行时赋值不会自动落盘** appletsrc，必须显式 `writeConfig()`（参照官方 slideshow 实现）；
- **改源码只是改仓库**：plasmashell 实际加载安装目录 `~/.local/share/plasma/wallpapers/<id>/`，必须同步安装目录再重启 plasmashell；
- 系统级旧版本会**遮蔽**用户级新版本（安装前清理系统级残留）。

**发布流程**：

- 覆盖式发布：本地无对应 tag 时先打 tag 再 force push，然后删除重建 release；CI 由 release published 触发；
- 双架构产物同名会互相覆盖，构建后先重命名。

**PDF 生成管线**（中文文档）：

- 方案演进：xelatex 方案在 Fedora 的 texlive 细拆包生态里依赖地狱（`ctex`/`xeCJK`/`booktabs` 等都不随主包，且 `texlive-longtable` 这类包名根本不存在）→ 最终改为 `pandoc → 内嵌样式 HTML → Chrome headless 打印 PDF`；
- Chrome 无头打印要用 `--headless=new --no-sandbox`，图片相对路径要设 base 目录；固持 Letter 忽略 CSS 的 A4 时换 WeasyPrint 更能保住表格/代码块；
- Markdown 表格单元格内裸 `|` 会被当列分隔符截断（改 `/` 绕开）；`table-layout: fixed` + 百分比列宽会文字叠印，撤销 fixed 改自动布局；
- ASCII 图含 CJK 双宽字符会破框——整体改表格；
- 导出 PNG 随机抽查时注意文件名补零（`p-1.png` 没有前导零会读不到）。

**其他系统级任务**：

- **指纹驱动**：设备在 libfprint 无驱动时，"No devices available"是驱动缺失而非配置问题；滑动式小传感器（出图仅 103×52）即使 enroll 成功，verify 也频繁失败——匹配算法处理不了小图（上游 MR 悬置多年）。KDE 锁屏原生支持指纹，但 SDDM 登录不支持（加了 PAM 模块会无提示失败+易误锁）；
- **PHP 老应用迁移 PHP 8**：内容较多，已单独成篇，见《PHP 8 下维护老系统：静默失效、致命错误与编码约束》；
- **Android 固件解包**：tgz 是流式压缩，tar 必须读完整个数据流才结束（12GB 包不要用短超时命令）；动态分区（vendor_dlkm/odm）不在包内，需从 `super.img` 用 `lpunpack -p` 提取；
- **AAPT2 会自动 gunzip 以 `.gz` 结尾的 assets**：APK 内变纯文本，运行时 `GZIPInputStream` 读取直接崩溃，内置数据改纯文本 JSONL 存放。

## 六、发布 workflow 与 AUR/COPR 的异步边界

上游发了新版本，打包仓要做的事看起来很简单：同步代码、改版本号、推 AUR、触发 COPR。真做起来，这条链上全是「异步」：

- **打包不要在本地做**。用户明确「打包过程由 workflow 执行」——本地编译一个几十万行的 Rust 编辑器要很久，而且产物依赖本机环境。正确做法是确认版本号、提交改动、触发 workflow，由它完成备份、改版本号、推 AUR、触发 COPR；
- **AUR 的 git push 成功 ≠ 索引刷新**。`20ef84d..4a3ed8a` 推上去了，但 AUR 的 RPC 索引仍显示旧版，要轮询等到 `zedg 1.31.0-1` 才算数；
- **COPR 的 6 个 chroot 要构建几个小时**。17:10 还在 running 是正常的，不能提前宣告完成——只能后台轮询，全部 succeeded 才算完；
- **`raw.githubusercontent.com` 可能整台机器都不可达**（返回 HTTP 000）。核对上游文件不要依赖它，改用 GitHub API 或 `git fetch` 拿远端内容。

**上游发版时间不可控，打包触发要能手动补**。定时任务可能在上游发布前几分钟跑过，那一轮就永远等不到，这跟 CI 里的定时翻译是同一类问题，见前面「上游发布不会等你」的部分。

## 七、多上游工具的打包矩阵：先固定三个变量

一次要打三个上游项目（superlight / velocitty / unfold）的 deb / rpm / AppImage × amd64 / arm64，共 18 个产物。真正省时间的不是写 workflow，是开工前把三个变量钉死：

- **源码来源**：统一取「上游最新 tag 的源码 tar」，不 clone 分支——版本可追溯，也不必处理 git 子模块；
- **依赖策略**：只要求 el10 / debian12 以上，用通用包名不绑发行版；依赖不满足时**静态编译**（python-xapp / xapp / xsi 打进包），而不是为每个发行版单独维护依赖表；
- **验证边界**：本地只用 debian12 / el10 容器验证 amd64，arm64 因为依赖包名一致不做本地验证——把「没验证的」明确写出来，比假装全平台都测过强。

矩阵一旦固定，workflow 就是纯体力活。反过来，如果这三件事边做边定，每加一个项目都要重新决策一遍。

另一个容易白干的点：**GitHub Actions 和 COPR 的分工要先问清**。是 Actions 生成 spec 提交给 COPR、COPR 自己拉源码构建，还是本地打好 RPM 再上传？两者的 spec 写法和依赖处理完全不同。这次先把 5 个问题（项目名、构建方式、触发时机、凭据名、EPEL/CRB 仓库权限）列出来确认，确认「不是这套分工」后直接取消，没有留下半成品。

## 八、发布门禁与仓库改名的几件小事

**发布工作流的 lint 比 PR CI 更严。** 一个项目 PR 全绿、发版却在 `Full-repo strict Go lint` 上红：发版用了 `--no-config --default=none --enable=...unused,wastedassign` 的全仓变体，而 PR 只跑默认配置。发版前要在本地把同一套严格规则跑一遍。

**`golangci-lint fmt` 无参会格式化全仓。** 它按配置把 gci/gofiles/golines 应用到所有文件，一次改掉 61–114 个与任务无关的文件；要么只对改动文件 fmt，要么整体提交单独一笔纯格式化。

**本地 `tsc --noEmit` 不等于 CI 的 `tsc -p tsconfig.app.json`。** project references 下默认命令只检查根 tsconfig，漏掉子项目里的缺失 import（`launcherFetch` 未导入），结果本地通过、CI 的 Web 与 Docker job 全红。

**仓库改名要先改远端。** 本地 `origin` 先改成新名字再 push 会报 `Repository not found`；先 `gh repo rename -R org/旧名 新名 --yes`，再改本地 `remote.origin.url`。改名涉及的文件不止 README：页脚、后台语言包、安全报告文档、容器挂载路径、样式引用链。

**`pnpm audit` 被 `continue-on-error` 吞掉后。** 改成阻断的那一刻会暴露上百个漏洞，执行策略（升级依赖或豁免）要先定；再把门禁放回去。


## 九、宿主交叉编译、Atom 标题与 CI 条件

**在宿主机交叉编译 FreeBSD，别在 VM 里装工具链。** 加 `rustup target add x86_64-unknown-freebsd`，从 VM 只读拉一份精简 sysroot，再补 `/usr/local/share/pkgconfig`（`xproto.pc` 之类 pkg-config 文件不在 sysroot 根里）——GTK3/ayatana 的交叉探测就能一次过，产物 `scp` 进 VM 跑冒烟即可，VM 里不装编译工具链。

**`--locked` 构建要同步所有 `Cargo.lock`。** 主 crate 与 `spikes` workspace 各有 lock，版本号只改一处 `--locked` 就拒；另外 `Cargo.lock` 里第三方 crate 也可能有同版本号，只能按 `name` 条目精确改。

**GitHub Releases 的 Atom 里 `<title>` 是发布显示名，不是 tag。** 一个更新检查器把 `<title>`（`DeepSeek Harness 0.4.0-rc.2`）当 tag 解析，再用 `dsh-v` 前缀过滤，结果全部跳过、永远显示「已是最新」。要从 `<entry><link .../releases/tag/<tag>>` 取 tag（并 URL 解码）。**修完要重发包**——旧版本里的检查代码本身是坏的。

**CI 条件句要分清「不许发残缺版」和「单平台取消不阻塞其余」。** `if: always()` 会在某平台失败时照发残缺 Release；改 `!failure() && !cancelled()` 后，macOS runner 排队 15 分钟被平台自动取消又会让整个 Publish 跳过（v4.2.5 就得靠 `reuse_run_id` 补发）。正解是把 `build-windows` / `build-macos` 拆开，publish 只要求核心平台成功，macOS 失败只出 warning。

**严格 lint 与 PR lint 不是同一套。** `release.yml` 里 `--no-config --enable=...,unused,wastedassign` 全仓跑，本地项目配置查不出 `unused` 包装函数——发版前在本地跑一次同参数的全仓 strict lint。另外 `pr.yml` 的 `concurrency: cancel-in-progress` 会让新 push 取消旧 run，要等当前 commit 6/6 再推下一笔。

**GitHub API 匿名请求会 403。** 探测 release/commit 用已登录的 `gh` CLI；`gh run view --log-failed` 在其它 job 未完成时不可靠，改用 `gh api repos/.../actions/jobs/<id>/logs` 并加 `--allow-escape-sequences` 剥 ANSI。


## 总结

打包与分发的坑有两类：**CI 的"静默吞"**（产物丢失但 CI 绿色、re-run 不生效、未提交的改动没进包）与**发行版差异**（包名规则、LTO 默认值、工具链版本）。对策是：CI 里对关键产物加显式断言、本地容器先行复现、把"打包前的状态检查"（已提交、版本号一致）做成脚本。

<a id="overlay-packaging-freebsd"></a>

---

> 本文的「overlay 隔离层与 FreeBSD 移植」部分篇幅较长，已拆成单独一篇：[不改上游源码做跨平台打包：overlay 隔离层与 FreeBSD 移植](/2026/10/11/overlay-cross-platform-packaging/)。
