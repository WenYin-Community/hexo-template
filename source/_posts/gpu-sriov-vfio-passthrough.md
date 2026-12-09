---
title: "集显也能 SR-IOV：i915-sriov-dkms 的完整验证与回滚"
author: "学姐大人"
date: 2026-12-09
categories:
  - "系统"
tags:
  - "sriov"
  - "i915"
  - "vfio"
  - "kvm"
  - "fedora"
---

想在 Fedora 的 KVM 里直通集成显卡，查了一圈资料才发现核显其实支持 SR-IOV：一个物理功能（PF）可以切出多个虚拟功能（VF），分给不同虚拟机。但系统自带的 i915 驱动没把这个能力开出来。

这篇记录一次完整的验证过程：从硬件能力探测、换驱动、改启动参数，到确认 VF 能创建，最后按承诺完整回滚。全程不创建虚拟机，只验证能力。

<!-- more -->

## 一、先查硬件：7 个 VF 是真实存在的

```bash
cat /sys/class/net/*/device/sriov_totalvfs 2>/dev/null
cat /sys/bus/pci/devices/0000:00:02.0/sriov_totalvfs
cat /sys/bus/pci/devices/0000:00:02.0/sriov_numvfs
cat /sys/bus/pci/devices/0000:00:02.0/sriov_vf_device
```

实测结果：`sriov_totalvfs = 7`、`sriov_numvfs = 0`、`sriov_vf_device = 9a49`（VF 与 PF 同 ID，i915 的 VF 设计如此）、`sriov_drivers_autoprobe = 1`。

启动日志里还有一行关键信息：`VF BAR 0 ... contains BAR 0 for feature ...`——说明固件已经把 VF 的 BAR 资源预留好了。**硬件和固件这一层是通的**。

## 二、驱动不支持：写 sysfs 直接被拒

直接启用：

```bash
echo 1 > /sys/bus/pci/devices/0000:00:02.0/sriov_numvfs
```

报错：`i915 0000:00:02.0: driver does not support SR-IOV configuration via sysfs`。

这说明问题不在权限，是当前内核的 i915 驱动没有实现 `sriov_configure` 回调。PCI core 有能力、硬件有能力，驱动这一层断了。

## 三、换 i915-sriov-dkms

社区方案是 `i915-sriov-dkms`：基于 i915 源码打补丁的 DKMS 模块。它替换的仍是 i915 代码，桌面表现不变。这点很重要，因为 11 代酷睿上 `xe` 驱动会让桌面明显卡顿，不能为了 SR-IOV 把整个显示栈换掉。

先做前置检查：

- 内核版本 `7.3.8-300.fc45.x86_64`；
- Secure Boot 关闭（否则 DKMS 模块签名过不了）；
- 构建依赖齐全（`dwarves` 缺失通常不阻塞）；
- rescue 和两个旧内核都在，可回滚。

构建与安装：

```bash
# 源码放 /home/zemi/MyWork/i915-sriov-dkms
dkms build i915-sriov-dkms/2026.11.26 -k 7.3.8-300.fc45.x86_64
dkms install i915-sriov-dkms/2026.11.26 -k 7.3.8-300.fc45.x86_64
```

构建耗时 4 分 19 秒、exit 0。产物确认：`i915 driver with SR-IOV support`（版本 `2026.11.26-sriov`，160 个 sriov 符号）。`depmod` 要选中 `updates/` 下的版本，而不是内核自带的那份。

## 四、启动参数与 initramfs

```bash
# /etc/default/grub 的 GRUB_CMDLINE_LINUX 追加
intel_iommu=on i915.enable_guc=3 i915.max_vfs=7 module_blacklist=xe

grub2-mkconfig -o /boot/grub2/grub.cfg
# 备份原 initramfs 后重建
dracut -f --kver 7.3.8-300.fc45.x86_64
```

几个参数的用途：

- `intel_iommu=on`：IOMMU 必须开，VF 才能分给虚拟机；
- `i915.enable_guc=3`：启用 GuC 提交 + HuC 固件；
- `i915.max_vfs=7`：允许创建最多 7 个 VF；
- `module_blacklist=xe`：防止 xe 抢先加载。

**`enable_guc=3` 要求 GuC 和 HuC 固件都齐全**，缺 HuC 会导致新 i915 初始化失败。重启前先检查 `/lib/firmware/i915/` 下的固件文件。

## 五、重启后验证

```bash
cat /sys/bus/pci/devices/0000:00:02.0/sriov_numvfs   # 0
echo 1 > /sys/bus/pci/devices/0000:00:02.0/sriov_numvfs
cat /sys/bus/pci/devices/0000:00:02.0/sriov_numvfs   # 1
lspci | grep -i vga
```

结果：写入成功，VF `0000:00:02.1` 出现，PF `0000:00:02.0` 仍由 i915 正常驱动。再确认加载的模块是 DKMS 版：

```bash
modinfo i915 | grep -E 'version|filename'
```

日志里出现 `You are using the i915-sriov-dkms module with SR-IOV support` 就对了。

到这一步，SR-IOV 能力验证完成。**没有创建任何虚拟机**，VF 也回滚到 0。

## 六、完整回滚

验证完要把机器恢复原状，不能把实验状态留在 host：

```bash
# 1. 移除 DKMS 模块
dkms remove i915-sriov-dkms/2026.11.26 --all
# 2. 恢复启动参数（删掉那四个参数）
# 3. 重建 initramfs
dracut -f --kver 7.3.8-300.fc45.x86_64
grub2-mkconfig -o /boot/grub2/grub.cfg
```

重启后确认：运行中的 i915 是 `kernel/.../i915.ko.xz`（原版，description 是 "Intel Graphics"、无 version 字段）、`i915.max_vfs` 参数不存在、`/proc/cmdline` 里 SR-IOV 相关参数全部移除。只保留 `/home/zemi/MyWork/i915-sriov-dkms` 源码目录，下次要用不用重新下载。

## 七、踩过的坑

- **i915 的 SR-IOV 不能靠 sysfs 直接开**：硬件有 7 个 VF，但驱动没实现 `sriov_configure`，写 `sriov_numvfs` 必然报「driver does not support」；
- **`.ko.xz` 要用 `xzcat` 检查**：用 `zcat` 读压缩内核模块得到 0 字节，会误判成「模块没有 SR-IOV 符号」，结论整个作废；
- **`enable_guc=3` 缺 HuC 固件会初始化失败**：重启前先看 `/lib/firmware/i915/`；
- **`xe` 在 11 代上桌面卡顿**：SR-IOV 只能走 i915 + DKMS，不能图省事换 xe；
- **改启动参数/initramfs 前确认 rescue 与旧内核可回滚**：这是唯一能让机器起不来的操作；
- **验证完按承诺回滚**：把 host 恢复到未启用状态，只留源码。

## 总结

集显 SR-IOV 的链路是：**硬件有 VF → 固件预留 BAR → 驱动实现 `sriov_configure`**。三步缺一不可。前两步本机都满足，卡在第三步，所以用 DKMS 版 i915 补上。

这类改内核模块/启动参数的实验，最重要的不是「能不能成功」，是「能不能干净回滚」。先确认 rescue、备份 initramfs，再动手。
