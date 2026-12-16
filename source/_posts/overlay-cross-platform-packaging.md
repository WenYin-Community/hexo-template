---
title: "不改上游源码做跨平台打包：overlay 隔离层与 FreeBSD 移植"
author: "学姐大人"
date: 2026-10-11
categories:
  - "开发工具"
tags:
  - "packaging"
  - "overlay"
  - "freebsd"
  - "electron"
  - "ci"
---

> 本文是《[跨平台打包与 CI 发布踩坑集](/2026/10/11/packaging-ci-system-integration-pitfalls/)》的后半部分，主要讲 overlay 隔离层、FreeBSD 移植与 Electron 打包细节。

## 不改上游源码做跨平台打包：overlay 隔离层与 FreeBSD 移植

有个常见需求：上游桌面应用只发 macOS 和 Windows，但你需要在 Linux（以及 FreeBSD）上用。直接 fork 改源码最省事，代价是**每次上游发版都要解一遍冲突**，很快就不想维护了。

本文记录另一种做法：**把平台支持做成一层 overlay 补丁，上游源码一个字节都不改**，构建时拉官方发布包、叠上补丁再打包。顺带记录 FreeBSD 移植里几个完全出乎意料的问题。

<!-- more -->

## 一、overlay 的核心：让上游保持"纯净"

思路很朴素：

1. fork 里**不保存上游源码**，只保存"要覆盖哪些文件"的清单和补丁内容；
2. CI 每次从上游 release 下载源码压缩包，解包；
3. 把清单里的文件逐个覆盖进去；
4. 走正常的构建流程。

好处是上游发新版时**不存在合并冲突**，因为根本没有合并，只有"新版本 + 同一层补丁"。

代价是：上游改了被覆盖的文件时，你的补丁会静默失效（新代码被旧补丁顶掉）。所以必须有基线校验。

## 二、清单 + 哈希基线

清单里给每个文件记录两项：**路径**和**打补丁时对应的上游 blob 哈希**。

构建时先做一次校验：拿上游压缩包里该文件的哈希和清单里的基线比对。不一致就说明上游动过这个文件，**直接失败**，而不是继续构建。

```json
{
  "files": [
    { "path": "apps/desktop/scripts/package-target.ts",
      "base": "<上游 blob sha>",
      "merge": false }
  ]
}
```

失败信息要写清楚"哪个文件漂移了、旧基线与新哈希各是什么"，因为处理它的人通常是三个月后的自己。

**这个校验救过好几次**：上游重构了打包脚本，如果没拦住，构建产物会是"新脚本 + 旧覆盖文件"的缝合怪，而且大概率能编译通过、运行时才炸。

## 三、`merge` 模式：只增不改

有些文件不能整文件覆盖，比如 `package.json`——上游会往里加依赖和脚本，你的 fork 也要加自己的键。整文件替换会把上游新增的全抹掉。

所以加了 `merge` 模式：**以上游的新文件为基底，只把自己的键叠上去**。

这里踩过最贵的一个坑：最初的实现是"三方合并"（base=旧上游 / ours=fork / theirs=新上游）。听起来很标准，但它会让**上游已经删除的键被 fork 副本原样带回来**。

后果是 lockfile 对不上：

```
ERR_PNPM_OUTDATED_LOCKFILE  Cannot install with "frozen-lockfile"
```

排查了很久才想明白：merge 的语义应该是"**只增加，不恢复**"。

## 四、三方合并的两个坑

如果确实需要对代码文件做三方合并，有两个问题必须先知道。

**第一，`git merge-file -p` 不写文件。**

```bash
git merge-file -p ours base theirs > merged   # 必须重定向
```

它的 `-p` 是"把结果写到标准输出"，不加重定向的话**目标文件纹丝不动**。当时一度以为 12 个文件已经"干净合并"了，后来抽查才发现全是原样——冲突判定是有效的，但内容根本没落盘。

**第二，覆盖文件会和"未被覆盖的文件"脱节。**

这是 overlay 架构最隐蔽的问题。你只维护了 20 多个文件，但上游有几千个。一旦上游重构，**那些没有被覆盖的文件可能 import 了被覆盖文件的新增导出**。

实际案例：上游在 `prepare-runtime.ts` 里新增了三个导出，而另外两个**未被覆盖**的脚本直接 import 它们。这时"只修当前报错的那一处"必然还会失败，必须让整层 overlay 和上游新版本对齐。

**判断方法**：改完后 grep 一遍"未被覆盖的文件有没有引用被覆盖文件的符号"，比逐个试错快。

## 五、FreeBSD：六个没想到

同一个 Electron 应用，Linux 打包跑通后，FreeBSD 又踩了一轮。

**1. `pkg` 数据库已经不是目录结构了。**

老版本 FreeBSD 的 pkg 数据库是 `/var/db/pkg/<包名>/` 一堆目录；新版迁移到了 **SQLite**（`/var/db/pkg/local.sqlite`）。还在按目录读元数据，会得到"found 0"。

**2. `node_modules/.bin` 会遮蔽系统工具。**

PATH 里 `node_modules/.bin` 排在前面，于是 `pkg` 被解析成了 npm 上的 **`@yao-pkg/pkg`**（Node 打包工具），而不是系统的 `pkg(8)`。症状非常迷惑：退出码 2、错误信息写到 stdout、参数不被识别。

修法：所有系统工具调用改**绝对路径**（`/usr/sbin/pkg`、`/usr/bin/tar`）。

**3. 静态链接需要 `musl-gcc`。**

某些安全组件（如 landlock）要静态链接，FreeBSD 上也一样需要 musl 工具链，apt/pkg 安装列表里漏了会直接编译失败。

**4. `node-pty` 的平台宏只覆盖 Linux。**

原生模块里那个"关闭继承的 fd"函数用 `#ifdef __linux__` 包着，FreeBSD 走不到，链接时找不到符号。补丁要拓宽成 `__linux__ || __FreeBSD__`，并给 FreeBSD 走 `fcntl` 回退（它没有 `close_range`）。

**5. 源码压缩包不含 `.git`。**

构建脚本里有一句 `git rev-parse HEAD` 用来记录构建来源。从 release 下载的 tar.gz 里没有 `.git`，这句直接失败。

修法：在源码目录 `git init`，然后 `git fetch` 上游那个 tag 对象，让 HEAD 指向**真实的上游提交**——这样产物里记录的 commit 是可追溯的，而不是一个伪造的哈希。

**6. Office 引擎在 FreeBSD 上不存在。**

某些平台的能力是"有原生引擎就用，没有就回退 WASM"。FreeBSD 两个都没有，但检测逻辑只判断了"原生引擎是否缺失"，于是在打包后的环境里误判、抛错、不回退。这类问题只有真机装完才暴露。

## 六、Electron 打包的几个通用细节

即使不涉及 FreeBSD，这些也值得记一下。

**ASAR 对不存在的路径返回 `null`，而 Node 返回 `undefined`。**

代码里常见的写法是：

```js
if (fs.lstatSync(p) !== undefined) { /* 认为已安装 */ }
```

在 Node 里，路径不存在会抛异常或返回 undefined；而在 ASAR 里返回的是 `null`。`null !== undefined` 恒为真——于是**打包后的应用永远认为"原生引擎已存在"**，永远不回退。

这个坑只在"第一个必须依赖回退的平台"上暴露（macOS/Windows 有真引擎，走不到这个分支）。

**图标按原始尺寸安装会被主题忽略。**

给了一个 1104×1104 的 PNG，打包工具会把它装到 `hicolor/1104x1104/`，而图标主题只认 8/16/24/…/512 这些标准尺寸。**图标文件在，但永远显示不出来**。必须按标准尺寸集重新栅格化。

**可执行名默认推导可能是非法的。**

包名带 scope（`@org/app`）时，Linux 可执行名会被推导成带 `@` 和 `/` 的字符串，必须显式指定。

## 七、CI 里必须补的一课

overlay 方案的最后一步是"每次上游发 rc 就自动打包"。这里有两个容易踩的点：

- **从 release 下载源码时不要用 `git clone`**：目标就是"不碰上游仓库历史"，用官方源码压缩包更干净；
- **发布前必须做产物自检**：解包、检查可执行文件、跑一次 `--version`。只验证"CI 绿了"不够——文件少一个、权限不对、启动器路径写错，CI 都不会红。

## 八、这一轮新增的六个打包坑

**asar 下 `lstatSync(..., {throwIfNoEntry:false})` 返回 `null`，到 Node 侧变成 `undefined`。** 打包后的冒烟报「LibreOfficeKit 已安装但损坏」，而打包前 staging 冒烟正常。代码用 `!== undefined` 判断路径是否存在，把「不存在」误判成「存在但损坏」。更麻烦的是同类修复函数只修了一个包、漏了另一个——两个都要改。

**runner 的 DNS 故障不是打包根因。** apt 装工具链报 `Temporary failure resolving ...`、重试 5 次仍失败，看起来像网络；但 DNS 只影响工具链，真正的失败在后面的 smoke 阶段。解法是恢复官方源、只覆盖 DNS（1.1.1.1/8.8.8.8）+ `Acquire::ForceIPv4=true`，不要用镜像替换硬解 runner 的 DNS。

**先建 release 会让另一个平台被误判「已发布」。** Linux 重跑直接 `skipped`，因为发布判定只看 release 是否存在，而 FreeBSD 先建了 release。当时的处理是重跑带 `force=true`，但那只是绕过；根本修法是**把判定改成「本平台产物是否存在」**——改成只检查自己的资产后，重跑不带 `force` 也能正确判定需要构建，这才算修完。

**RPM 的 `brp-compress` 会压缩 man page。** 构建最后一步失败，因为 `%files` 还写着 `wayfire.1`、实际已被压成 `.gz`。打包前统一压缩 man page，再生成文件清单。

**`gh release upload dist/*` 会把目录当文件上传。** DEB 上传成功、RPM 缺失，因为 RPM 在 `x86_64/` 子目录、被当成文件。要只匹配 `.deb`/`.rpm`，缺失的手动补传。

**目标发行版的库版本可能根本满足不了最低要求。** Debian trixie 的 wayland 1.23.1 / libdrm 2.4.124 / xkbcommon 1.7.0 都低于 wlroots 0.20.2 的要求，backports 也补不齐——只能改用 `debian:testing` 构建。顺带：运行时包名要按仓库元数据核对（`libdisplay-info` 实际叫 `libdisplay-info3`），不能凭印象写。

另外两条和「版本」有关：带 `+git` 的 tag 容易被 workflow 自动标成 Pre-release（新建用 `--latest`、已存在的用 `--prerelease=false` 修正）；上游没发布的开发周期版本不能当发布版本（meson 里的 `0.12.0` 只是开发号，最新 release 是 `0.11.0`，包版本应该用 `0.11.0+git<日期>.<hash>-1`）。

## 九、0.3.0 同步的五轮问题链

0.3.0-rc.1 的 overlay 升级不像版本号那么轻。七产物最后全部构建成功（FreeBSD pkg 158 MB、AppImage ×2、deb ×2、rpm 等），但中间修了五轮：

1. **旧字段**：`launchNode` 用了 0.3.0 已移入 options 的字段——升级前先把 fork 侧对旧结构的引用全搜一遍；
2. **托管目标类型冲突**：fork 的 `linux-arm64`/`freebsd-x64` 与上游封闭的托管类型对不上，要扩展 `DesktopAutoUpdateTarget` 并补 3 处上游文件的键；
3. **运行时变量与主机校验**：`preparedRuntimeVersion` 未定义、上游 x64 硬编码主机校验挡住 arm64、FreeBSD dotenv 缺共享设置；
4. **ASAR 完整性**：fork 冗余的引擎排除让 asar 与准备 descriptor 不一致——先怀疑打包描述不一致，不是签名问题，改成原样打包；
5. **FreeBSD 声音依赖**：sndio 缺失，单独补。

共同点：上游的大版本会动「打包基础设施」本身（类型、校验、运行时版本），overlay 不能只跟业务代码。

0.3.0-rc.2 换了同步方式：`upstream` remote 配成 partial-clone（`blob:none`），`git fetch` 只拉提交与目录树、合并时按需取单个文件。之前 5000 提交的大包反复中断，改成这种方式后 fetch 一次成功，整轮同步（4 个 overlay 文件、verify、tsc、打包）零失败轮次。

0.3.0-rc.3 的构建日志里有两处「警告」，都查清了不是失败：① 上游把 `.env.linux.example` 从普通文件改成符号链接，manifest 记录的 base 是链接目标字符串（39 字节）的哈希，而 apply 从 tar 解压树读文件时跟随链接读到目标内容（405 字节）——修 base 为目标内容哈希。② `Inspect the packaged Office engines` 诊断的 `not found in` 是因为 `app.asar`（245 MB）被 Electron 的 asar shim 当成「asar 内部路径」拦截，probe 读原始文件前设 `process.noAsar` 即可。两处都不影响已发布产物，下次上游新 rc 打包自动带上干净日志。

## 总结

用 overlay 做跨平台支持，本质是**用"每次构建时校验"换"每次发版时合并"**：

- 清单记哈希，漂移就失败，不要静默继续；
- merge 语义是"只增不改"，别把上游删掉的键加回来；
- 覆盖文件和未被覆盖文件之间存在隐式接口，改一处要看全局；
- 目标平台的包管理器、路径解析、原生模块宏，是最容易出意外的地方。

最后一条：**跨平台打包的验证必须以"装完能跑"为准**——编译通过、生成产物和 CI 全绿，这三件事没有一件能证明用户装上去能用。
