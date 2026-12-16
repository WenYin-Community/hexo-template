---
title: "GitHub Release 有记录，为什么按标签拼出来的安装包却不存在？"
author: "ColunTina"
date: 2026-12-09
categories:
  - "开发工具"
tags:
  - "packaging"
  - "ci"
  - "github"
---

给桌面应用写发布说明时，容易把 Git 的 Release 标签当成安装包版本。用开源桌面 AI 工作区 [Orkas](https://orkas.ai/download/?lang=zh&source=gh_wenyin) 的一个公开版本作样本，这个假设在下载前就能推翻：标签是 `v2026.11.26`，而三个安装包的文件名里用的是 `2.8.0`。如果脚本拿标签直接拼文件名，检查的就是三个不存在的资产。

<!-- more -->

## 用固定标签复现

需要 GitHub CLI 和 Python 3。在当前目录保存 Release 的公开元数据。这个命令只下载 JSON。

```sh
gh api repos/Orkas-AI/Orkas/releases/tags/v2026.11.26 > release.json
```

拿 Apple Silicon 安装包举例。下面先按标签猜一次，再读发布方给出的实际资产。资产名称取自[固定版本发布页](https://github.com/Orkas-AI/Orkas/releases/tag/v2026.11.26)，平台映射仅适用于该样本。

```python
import json
from pathlib import Path

release = json.loads(Path("release.json").read_text())
assets = {asset["name"]: asset for asset in release["assets"]}

guessed = f'Orkas-{release["tag_name"].removeprefix("v")}-arm64.dmg'
print("标签:", release["tag_name"])
print("按标签拼接:", guessed, "存在" if guessed in assets else "不存在")

expected = {
    "macOS Apple Silicon": "Orkas-2.8.0-arm64.dmg",
    "macOS Intel": "Orkas-2.8.0.dmg",
    "Windows x64": "Orkas.Setup.2.8.0.exe",
}
for platform, name in expected.items():
    asset = assets[name]
    digest = asset.get("digest") or ""
    has_sha256 = digest.startswith("sha256:") and len(digest) == 71
    print(f"{platform}: {name} | {asset['size']} bytes | SHA-256 字段 {'有' if has_sha256 else '无'}")
```

实际读取该固定 Release 后的输出如下。

```text
标签: v2026.11.26
按标签拼接: Orkas-2026.11.26-arm64.dmg 不存在
macOS Apple Silicon: Orkas-2.8.0-arm64.dmg | 474712857 bytes | SHA-256 字段 有
macOS Intel: Orkas-2.8.0.dmg | 516839646 bytes | SHA-256 字段 有
Windows x64: Orkas.Setup.2.8.0.exe | 405822136 bytes | SHA-256 字段 有
```

这里核对的是 Release 里已经登记的文件和摘要字段。脚本没有下载或安装这些包，也没有验证本机取得的文件哈希、签名或架构。需要从 API 生成下载表时，按明确的平台清单匹配资产，再从匹配项里取 `browser_download_url`。缺一项就让检查失败，避免用 “latest” 的另一个版本补空格。

## 把结果变成一张发布核对单

如果正在用 Orkas 协同整理发布材料，可以把 `release.json` 和平台清单放进同一个项目，由 Commander 根据已有资料整理核对单。给它的任务可以写成：

> 对照平台清单与 release.json，列出标签、实际文件名、字节大小和摘要字段。找不到任何预期文件就停在资料核对。单独列出需要人工验证的包签名、安装结果及更新结果。只生成核对单，不下载或发布。

用上面的固定样本，交付可以直接写成这样：

| 核对项 | 结果 |
| --- | --- |
| Release 标签 | `v2026.11.26` |
| Apple Silicon | `Orkas-2.8.0-arm64.dmg`，已列在 Release |
| Intel Mac | `Orkas-2.8.0.dmg`，已列在 Release |
| Windows x64 | `Orkas.Setup.2.8.0.exe`，已列在 Release |
| 文件哈希、包签名、实际安装与更新 | 审核人另验，当前未执行 |

表格是根据脚本输出整理的示例，未将它当成一次 Orkas 运行结果。日常发布时可把同样的检查放在生成下载页之前。文案可以解释变更，下载按钮的地址仍然以当前固定 Release 的资产记录为准。

本文由 Orkas 推广任务提交，写作使用了 AI 辅助。命令示例用公开的固定版本元数据实际核对。
