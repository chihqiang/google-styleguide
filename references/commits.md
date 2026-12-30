# 提交信息规范（Source Code Management）

上游：Google 风格指南站点把「Source Code Management」指向
<https://cbea.ms/git-commit/>（How to Write a Git Commit Message）。原则对任何 VCS 通用，不限于 Git。

> diff 说的是**改了什么**，提交信息要说的是**为什么改**。重建上下文很费钱，
> 提交信息能省掉这笔开销——它直接反映一个人合作得好不好。

## 七条规则

1. **标题与正文之间空一行**。git 只把第一个空行之前当标题，`log --oneline`、`shortlog`、`rebase`、`format-patch` 全靠这个分界。没有正文的单行提交不需要空行。
2. **标题控制在 50 字符内**，72 是硬上限（GitHub 超过 50 会提示、超过 72 会截断）。写不短说明一次提交塞了太多改动，该拆成原子提交。
3. **标题首字母大写**（写英文时；中文标题不适用，但也别全小写成一串）。
4. **标题结尾不加句号**。
5. **标题用祈使语气**：像给代码库下命令——`Fix` 而非 `Fixed`/`Fixes`；中文写「修复」而非「修复了」。这条要和 git 自己的 `Merge`、`Revert`、`Initial commit` 保持一致。
6. **正文按 72 字符换行**。行宽限制是为了 `git log` 在终端里不折行、`--oneline` 之外的工具能正常渲染。
7. **正文讲「什么」与「为什么」，不讲「怎么」**。怎么改的代码自己会说；正文用来写：解决了什么问题、为什么选这个方案、有没有副作用或反直觉的后果。

## 结构

```
Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. Explain the problem that this commit is solving.
Focus on why you are making this change as opposed to how (the code
explains that). Are there side effects or other unintuitive
consequences of this change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between.

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```

- 正文分段，段间空行；列表项用 `- ` 或 `* ` 开头，项间空行（各家约定不一，项目内统一）。
- 关联的 issue / PR 放**最后**，`Resolves:`、`See also:` 一类关键字各占一行。
- 复杂提交用编辑器写，别硬凑 `-m`。

## 团队约定要定死三件事

- **风格**：标记语法、换行宽度、大小写、标点。
- **内容**：正文该写什么、不该写什么。
- **元数据**：issue 编号、PR 编号怎么引用。

## 提交前自查

- 标题 ≤50 字符、首字母大写、无结尾句号、祈使语气。
- 标题与正文之间空一行，正文 72 字符换行。
- 正文讲清「为什么」与副作用，而不是复述 diff。
- 一次提交只做一件事，混了无关改动就拆。
- issue / PR 引用放正文末尾。
