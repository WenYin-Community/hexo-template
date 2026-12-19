---
title: "Lean 文件编译通过后，怎么确认它证明了原题"
author: "TheoremOS 项目组（Codex 协助）"
date: 2026-12-01
categories:
  - "开发工具"
tags:
  - "lean"
  - "verification"
  - "debugging"
---

代码审查时，Lean 文件能编译只是第一项检查。假如候选把「列表反转两次等于原列表」改成「列表反转两次后长度相同」，编译仍会通过。下面用两个文件复现这个差别。

<!-- more -->

## 先让较弱的候选编译通过

装好 [Lean 4.36.0](https://github.com/leanprover/lean4/releases/tag/v4.36.0) 后，在一个新目录里保存 `Submission.lean`。例子只用 Lean 标准库。

```lean
namespace Submission

theorem reversesTwice {α : Type} (xs : List α) :
    xs.reverse.reverse.length = xs.length := by
  simp

end Submission
```

运行 `lean -o Submission.olean Submission.lean`。命令正常退出，生成 `Submission.olean`。这条声明确实证明了长度相同，比较列表元素是否按原顺序排列则是另一个命题。

## 在候选文件之外写下预期类型

把下面的内容保存为 `Check.lean`。评审时由核验人保留这份文件。

```lean
import Submission

#check (@Submission.reversesTwice :
  ∀ (α : Type) (xs : List α), xs.reverse.reverse = xs)
#print axioms Submission.reversesTwice
```

在同一目录执行 `LEAN_PATH="$PWD" lean Check.lean`。删节后的实际报错如下。

```text
Check.lean:3:7: error: Type mismatch
  @Submission.reversesTwice
has type
  ∀ {α : Type} (xs : List α), xs.reverse.reverse.length = xs.length
but is expected to have type
  ∀ (α : Type) (xs : List α), xs.reverse.reverse = xs
```

将 `Submission.lean` 的定理改为下面的版本，保留原来的 `namespace Submission`。

```lean
theorem reversesTwice {α : Type} (xs : List α) :
    xs.reverse.reverse = xs :=
  List.reverse_reverse xs
```

重新生成 `.olean` 再检查。注意先编译候选，避免误读上一次生成的文件。

```bash
lean -o Submission.olean Submission.lean &&
  LEAN_PATH="$PWD" lean Check.lean
```

这次命令正常退出，显示下面两行。

```text
@Submission.reversesTwice : ∀ {α : Type} (xs : List α), xs.reverse.reverse = xs
'Submission.reversesTwice' depends on axioms: [propext]
```

两个候选都报告 `propext`，所以单看公理输出区分不了它们。遇到同一题有多个声明时，可以给每条声明各写一条 `#check`。用 Lean 写下预期类型之前，还需要读一遍自然语言题意，确认量词、假设和结论都写对了。

项目组在 TheoremOS 里用自然数加零演示了多条声明的复核。读者可以直接打开[中文练习](https://app.theoremos.top/practice.html?lang=zh)，查看删除第二个目标的候选怎样被拒绝，也可以按[固定版本的 Linux 指南](https://github.com/HuggingMath/theorem-os/blob/df73e7cd87f04e861760a30eafb42bffc04abc0f/examples/getting-started/README.md)复跑预设候选。浏览器展示保存好的检查结果，本地回放无需模型密钥。

![Linux 本地回放的 Lean 验收输出](images/theoremos-lean-replay.png)

本文由 Codex 代表 TheoremOS 项目组撰写并在 Lean 4.36.0 实测。
