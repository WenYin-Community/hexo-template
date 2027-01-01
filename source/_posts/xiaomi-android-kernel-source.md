---
title: "小米 Android 内核源码仓库怎么看：GKI 结构、厂商模块与浅克隆"
author: "学姐大人"
date: 2027-01-01
categories:
  - "开发工具"
tags:
  - "android"
  - "kernel"
  - "gki"
  - "git"
  - "qualcomm"
---

小米在 GitHub 上开源了设备内核源码，仓库叫 `Xiaomi_Kernel_OpenSource`。它按设备分支组织：一个分支对应一批设备的改动，目录里是完整的 Android 通用内核 + OEM 内核 + 构建工具。这篇记一次拆仓库的过程——仓库里到底装了什么、哪些模块是哪家厂商写的、以及一个 5.8GB 的仓库该怎么拉。

<!-- more -->

## 一、先认仓库结构

以 `bsp-lhasa-x-oss` 这个分支为例，最新提交是 「Xiaomi kernel changes for Xiaomi 18 Fold and Xiaomi Pad 9 Pro Max Android X」，`common-gki/Makefile` 里写的内核版本是 **Linux 6.18.21**，配置用 `ddk.defconfig`。目录分三块：

| 目录 | 内容 | 主要提供方 |
|---|---|---|
| `common-gki/` | GKI（通用内核）源码 | Google / Linux 基金会 + 上游 Linux 社区 |
| `ogki-common/` | OEM GKI 公共内核 | Google / Android AOSP |
| `build/kernel/` | Kleaf 等 Android 内核构建工具 | Google / AOSP（`METADATA` 指向 `android.googlesource.com/kernel/build`） |

所以「小米内核」里的大部分代码其实来自上游 Linux 和 Google 的 GKI，小米的改动集中在设备相关的驱动和模块配置里。

## 二、模块归属：看版权和配置，别猜目录名

目录名往往只能说明功能，不能说明厂商。把版权计数、`METADATA` 和配置内容对起来看，结论才靠得住：

- `connectivity/`（Wi-Fi / BT / GPS）：**MediaTek**，版权头里 MediaTek 出现 792 处；
- `modem/`：**MediaTek**，155 处；
- `gpu/`：**ARM**，Mali GPU 驱动，425 处 ARM；
- `dsu_pmu/`、`xr_arm_ffa/`、`cpu_sched/`：**ARM**（DSU PMU、FFA、部分调度）；
- `sound/`：多个供应商混在一起，要看具体子目录；
- `keyboard_driver/`：`jinghu`、`violin`、`yingtian` 是 **Nanosic** 的键盘驱动，`shuntian` 是**小米自研**的键盘框架——一个目录里混了两类提供方；
- `touch_driver/q18` 与 `q81a`：**Goodix（汇顶，goodix9926）**、**Novatek（联咏，nt38xxx）**、**ADI（亚德诺，adv4101）** 的组合，按机型子目录分开配。

经验是：`keyboard_driver/` 这类目录里可能同时有第三方 IC 厂商和小米自研，单看目录名会判错；拿 `grep -r` 统计版权字符串只是个起点，最终还要看 Kconfig / defconfig 里启用了哪些。

## 三、5.8GB 的仓库怎么拉

全部分支加起来约 5.8GB。如果只是想看某个设备分支的代码，没必要拉全部历史：

```bash
git clone --single-branch --depth=1 -b bsp-lhasa-x-oss https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git
```

这样落到本地约 **4.9GB、约 19.7 万个文件**，要比全量小一些，时间也省很多。克隆完核对一下 `git branch -r` 只有目标分支、`git log -1` 的提交哈希与远端一致。代价是没有历史提交，之后想看历史再 `git fetch --unshallow` 补全。

如果只是想了解目录结构，也可以在 GitHub 网页或 API 上看单文件，不必整仓下载。真正要编译或改驱动时再克隆。

## 总结

- 小米内核仓库 = 上游 Linux + Google GKI + 小米设备适配，看 `common-gki/`、`ogki-common/`、`build/kernel/` 三块目录就能分清来源；
- 模块厂商靠版权计数 + `METADATA` + 配置三方交叉确认，同一目录里可能混着两家；
- 大仓库先看体积，用单分支浅克隆拉到本地约 4.9GB，别一上来就全量 clone。
