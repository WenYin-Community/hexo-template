---
title: "导出 30 道开源练习时，我给 JSON 多塞了三个字段"
author: "kongwen686（Codex 协助）"
date: 2026-12-26
categories:
  - "开发工具"
tags:
  - "nodejs"
  - "testing"
  - "open-source"
  - "json"
---

在导出脚本里删掉一条记录的 review 字段，然后把结果写成 JSON。打开文件，搜一下 review，居然还能找到两处。这个现象用三行模拟数据就能重现，也恰好能回答一个实际问题。下周给编辑表单加一个字段，已经发布的开源数据格式会不会跟着变？

<!-- more -->

## 三十道练习是怎么选出来的

我维护一个双语图像提示词站点。2026 年 12 月 26 日的公开目录有 448 条记录，其中 107 条可免费阅读。给开源仓库准备材料时，我另外整理了 30 道练习，覆盖七个类别。每道题有中英文的场景和观察任务。

这里有两次选择。先看练习引用的作品是否还在公开免费清单里，再看这一道练习允许写出哪些字段。前者用作品编号关联。后者得深入对象内部，因为 subject 和 exercise 本身都是对象。

下面拿公开版本重做这个实验。原始数据未包含这三个测试字段，所有标记都在内存中的副本里加入。测试环境为 macOS、Node.js 22.16.0，仓库提交为 dd5dae7。只需标准库。

```sh
git clone https://github.com/kongwen686/awesome-visual-prompts.git
cd awesome-visual-prompts
git checkout --detach dd5dae7
```

在 prompt-examples.json 旁边新建 check-export.mjs，保存以下代码。

```js
import assert from 'node:assert/strict'
import { readFileSync } from 'node:fs'

const rows = JSON.parse(readFileSync('prompt-examples.json', 'utf8'))
const input = structuredClone(rows)
input[0].review = 'PROBE_TOP'
input[0].subject.review = 'PROBE_SUBJECT'
input[0].exercise.review = 'PROBE_EXERCISE'

const shallow = input.map(({review, ...rest}) => rest)
const wire = data => JSON.stringify(data)
const probes = data => wire(data).match(/PROBE_[A-Z]+/g) ?? []
console.log('shallow', probes(shallow))

function pair({zh, en}) {
  if (![zh, en].every(s => typeof s === 'string' && s.trim())) {
    throw new Error('Incomplete translation')
  }
  return {zh, en}
}

function project({id, medium, composition, light, palette,
                  ratio, subject, exercise}) {
  return {id, medium, composition, light, palette, ratio,
          subject: pair(subject), exercise: pair(exercise)}
}

const output = input.map(project)
console.log('project', probes(output))
assert.deepEqual(probes(shallow), ['PROBE_SUBJECT', 'PROBE_EXERCISE'])
assert.equal(wire(output), wire(rows))
assert.throws(() => pair({zh: '示例', en: ' '}), /Incomplete translation/)
console.log(output.length, 'rows unchanged')
```

运行结果如下。

```text
$ node check-export.mjs
shallow [ 'PROBE_SUBJECT', 'PROBE_EXERCISE' ]
project []
30 rows unchanged
```

## 深拷贝也会带走你没打算导出的字段

这里很容易怀疑是对象共用引用。实际上，实验一开始就用 structuredClone 复制了整份数据。它解决了修改副本会不会影响原件的问题。副本中一旦有了编辑备注，复制得再彻底，备注也会跟着走。

第一种写法解构了外层对象，把 review 留在外面。rest 仍然持有完整的 subject 和 exercise。JSON.stringify 会继续遍历这两个对象，于是两个内部标记都出现在结果里。

第二种写法从空白处开始列字段。最外层列八个字段，遇到双语对象就交给 pair，只取 zh 和 en。将来即使编辑器往 subject 里加一列校对意见，已有的导出格式也会保持原样。

有意把“只包含空格的翻译”当成错误，是为了让样例能指出具体问题。这里的 pair 是教学用的小函数，实际项目的校验范围与它有差别。

## 检查文件，别只看函数返回值

我又在项目副本中给第一条练习加上同样的三个标记，运行站点的导出脚本，把它写出的 JSON、中文版 Markdown、英文版 Markdown，与未加标记时的三份文件分别做字节比较。三份结果都相同。读者能在公开仓库复现上面的 JSON 实验，完整站点的导出脚本没有随练习库发布。

为什么还要比两份 Markdown？比如生成练习目录时，写 JSON 的代码用到了 project，写 Markdown 的代码却重新遍历了原始输入。即使 JSON 检查全过，也没覆盖这条路径。测试应该沿着读者最终会下载的文件走一遍。

反过来，按字节比较也有代价。如果生成器换了缩进或字段顺序，它就会报警。只关心字段和值时，可以先解析 JSON 再用 assert.deepEqual。必须保证发布文件可重复生成时，才有必要再对照原始字节。

## 两种失败，为什么报了同一类错

我在四份独立副本上各做了一次改动。删掉最后一道题，或把第二道题的编号改成第一道，都会得到同一条错误。

```text
Error: Expected 30 distinct exercise IDs
```

另两次更有意思。把第二道题的编号改成不存在的 example-no-record，和保留原编号、只把英文场景清空，分别得到了下面两行。

```text
Error: Missing or non-free study example-no-record
Error: Missing or non-free study botanical-study
```

第二条看起来像是作品下架了。检查目录，作品仍在。原因是脚本把“找不到作品”和“练习字段校验失败”写在同一个判断里，共用了错误文案。

如果你也在写这样的导出器，可以让错误消息带上记录编号和字段路径。比如英文场景缺失时，输出 botanical-study.subject.en。这样编辑可以直接回到对应的输入框，也不用把整段原始内容写进日志。

## 给发布前的测试留一道反例

我会保留一份预期能通过的样本，再塞入一个不应被发布的字段。先用故意漏掉嵌套检查的写法跑一次，确认测试真能抓住它，再换回正式写法。最后删掉一个必填项，确认流程停在写文件之前。

字段清单只管结构。如果有人把编辑备注直接写进允许公开的英文正文，结构检查照样会通过。发布前还得抽读导出后的文字。

复现数据见 [30 道双语练习的固定版本](https://github.com/kongwen686/awesome-visual-prompts/tree/dd5dae7ba37119b235742b8609c2e5151150e289)。要核对样本与读者实际看到的内容，可以从[免费作品目录](https://visualprompts.ai/free-prompts)找到「纸上山亭」，对照场景描述和练习要求。站点及配套仓库由作者维护，本文由 Codex 协助写作和执行测试。
