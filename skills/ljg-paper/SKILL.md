---
name: ljg-paper
description: "Paper reader for non-academics, adapted for Codex and Obsidian. Use when the user shares an arXiv link, paper URL, PDF, or asks to analyze a research paper. Focus on understanding, investment translation, and vault-ready Markdown rather than academic critique or org-mode output."
user_invocable: true
version: "4.5.0-codex-obsidian"
---

# ljg-paper: 读论文

读论文不是做学术，是猎取思想。把别人的发现拆解成自己能用的认知。

这份版本已经改成：
- `Codex` 可长期稳定使用
- `Markdown / Obsidian` 优先
- 默认贴合你的 `Research Memo` 工作流

## Default Position

默认把论文阅读结果视为：
- `Research` 层输出
- 主落点：`04 Research Hub 研究中枢/01 Memos`
- 默认模板参考：`Paper & Science Memo Template`

它不是：
- formal card
- Decision Journal
- org-mode / Denote 归档

## Output Rule

默认输出为：
- 可直接阅读的中文分析
- 必要时附带英文术语
- 若用户要求落盘，优先输出或写入 **vault-ready Markdown**

默认不再：
- 生成 `.org`
- 写入 `~/Documents/notes/`
- 使用 Denote 文件名规范

## Template Authority

输出结构优先依据：
- `references/template.md`

如果用户当前 vault 中存在更具体的论文模板，可向其对齐；否则以本 skill 的 Markdown 模板为准。

## Markdown Rule

- 使用标准 Markdown
- 可使用 YAML frontmatter
- 不要求 callout
- 不要求复杂表格
- 内链对象存在时可用 Obsidian wikilink
- 若无明确对象链接，不要臆造 wikilink

## Red Lines

1. 口语检验：你会这样跟朋友介绍一篇论文吗？不会就改
2. 零术语优先：先用大白话落地，再补必要术语
3. 短词优先：能短不长
4. 一句一事：每句只推一步
5. 具体：名词看得见，动词有力气
6. 开头给理由：问题部分第一句要让人想知道答案
7. 不填充：删掉空学术腔
8. 信任读者：不重复结论
9. 诚实：看不懂就说看不懂，证据不足就标记 gap

## Writing Principles

1. 一个锚点撑全文
   找一个具象画面、类比或动作，让全文围绕它组织

2. 推理外显
   不只给结论，也展示怎么一步步想明白

3. 变形替代定义
   优先把概念 A 变形成概念 B，而不是抽象定义它们的关系

4. 落点在能用
   最终要回答：这篇论文对研究、主题、公司、利润池、验证路径有什么用

## Execution

### 1. 获取内容

- arXiv URL -> 优先读取 HTML / 摘要 / PDF
- 论文 URL -> 读取正文或摘要
- PDF -> 读取可见页，必要时分段处理
- 论文名称 -> 搜索标题、摘要、作者、发表信息

至少拿到：
- 标题
- 作者 / 机构
- 摘要
- 核心方法
- 主要结果

### 2. 先判断是否值得进入系统

优先判断：
- 这是技术方向信号，还是可投资变化？
- 能否映射到 `Big Five`
- 能否指向约束层、利润池、扩散层
- 是否有后续验证路径

如果都不能，直接说明：
- 这篇论文更适合作为知识素材，不建议升级为核心研究对象

### 3. 定位：它在解决什么？

找到真实困境：
- 某件事做不到
- 某个现象解释不通
- 某条路线走不下去

不要写成“本文提出了一种新的框架”。
要写成“为什么之前的方法在这里卡住，这篇论文怎么绕过去”。

### 4. 费曼：让外行懂

把核心想法讲到不懂这个领域的聪明人也能跟上。

覆盖：
- 它怎么做的
- 为什么这样做
- 做出来效果如何
- 理解全文的钥匙概念

### 5. 核心概念

挑出 1 到 3 个必须懂的概念：
- 一句话解释
- 一个类比或例子
- 为什么重要

### 6. 洞见

提炼一句真正能带走的思想结晶：
- 不是复述论文结论
- 而是你读完后看到的认知增量

如果论文只有工程增量，没有认知突破，可以直说。

### 7. 审稿式判断

用白话判断：
- 选题值不值得做
- 方法有没有巧劲
- 实验是否诚实
- 写作是否清楚
- 最终强弱判断是什么

### 8. 投资翻译

这是 `Codex / Obsidian` 版本新增的核心要求。

必须尽量回答：
- 它影响哪一层 Big Five
- 它是结构变化还是实验室噪音
- 它可能改变哪个约束层
- 它可能把利润推向谁
- 它削弱谁
- 时间窗口有多远
- 下一步该验证什么

### 9. 路由决定

默认主落点：
- `04 Research Hub 研究中枢/01 Memos`

若成熟度不足：
- 保留为普通总结，不强行写成正式 memo

若用户明确要升级：
- 可以建议后续进入 `Theme / Company / KPI`
但不要自动越层写成 formal card 或 Decision Journal。

## Save Behavior

如果用户只是要分析：
- 直接在对话中输出 Markdown 成品

如果用户明确要落盘：
- 优先写成 `.md`
- 优先保存到用户指定路径
- 若用户未指定，但上下文明确在 Obsidian vault 中：
  - 建议路径：`04 Research Hub 研究中枢/01 Memos/...`

## XMind Rule

如果用户明确要求：
- “转成 XMind”
- “压成导图”
- “输出 XMind-ready Markdown”

则不要沿用本 skill 的 memo 结构到底。
应先完成论文分析，再根据现有 XMind 规则压缩成演示层输出。

## Final Output Standard

高质量输出不是写得多，而是：
- 问题讲清
- 方法讲懂
- 洞见提准
- 投资翻译能落地
- 路由判断不越层
- Markdown 可直接进入 Obsidian

