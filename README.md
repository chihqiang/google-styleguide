# Google Style Guide

Google 开源项目风格规范的中文速查本，按语言与主题拆成独立文件，
并打包为 Skill。写代码、做评审、配格式化工具或写文档时，
按需定位具体条目即可，不必通读上游长篇规范。

## 目录结构

- `SKILL.md`：Skill 入口与总索引，内含各语言行宽、缩进与工具对照表。
- `references/`：28 个速查文件，覆盖 24 类语言/技术以及文档、提交信息、
    Markdown 排版与工具配置；一个主题一个文件，按需单独读取。

## 索引

行宽、缩进、格式化与检查工具的完整对照见 [SKILL.md](SKILL.md)。

### 语言与技术

- 系统与后端：[C++](references/cpp.md)、[Java](references/java.md)、
    [Python](references/python.md)、[Go](references/go.md)、
    [Rust](references/rust.md)、[C#](references/csharp.md)、
    [Objective-C](references/objective-c.md)、[R](references/r.md)
- 前端与移动：[JavaScript](references/javascript.md)、
    [TypeScript](references/typescript.md)、[Angular](references/angular.md)、
    [Kotlin](references/kotlin.md)、[Swift](references/swift.md)、
    [Dart](references/dart.md)、[HTML/CSS](references/html-css.md)
- 脚本与数据：[Shell](references/shell.md)、[JSON](references/json.md)、
    [XML](references/xml.md)、[Markdown](references/markdown.md)、
    [Vim script](references/vimscript.md)、[Tcl/Tk](references/tcl.md)
- 其他：[Common Lisp 格式](references/common-lisp.md)、
    [Common Lisp 选型与性能](references/common-lisp-programming.md)、
    [Haskell](references/haskell.md)、
    [Verilog/SystemVerilog](references/verilog.md)

### 通用主题

- [文档与 README](references/docs.md)：写什么、放哪、什么时候删。
- [提交信息](references/commits.md)：标题、正文，讲 why 不讲 how。
- [Markdown 排版](references/markdown.md)：标题、列表、代码块、链接。
- [工具与编辑器配置](references/tools.md)：该跑什么工具、官方配置在哪。

## 安装与使用

安装后在支持的 agent（如 GitHub Copilot、OpenCode 等）中通过
`@google-styleguide` 触发，或直接描述任务，由 agent 按需加载 `SKILL.md` 与对应
速查文件；例如「按 Google 规范评审这段 Go 代码」。

**方式一：`npx skills add`（推荐，需 Node.js >= 22.20）**：本地克隆后在仓库根
目录执行，或直接从 GitHub 安装：

```bash
# 本地仓库
npx skills add . -g -a github-copilot -y
# 远程仓库
npx skills add chihqiang/google-styleguide -g -a github-copilot -y
```

`-g` 表示全局安装到 `~/.agents/skills/google-styleguide`，支持的 agent 会自动
发现；`-a` 指定目标 agent（如 `github-copilot`、`opencode`，完整列表见
`npx skills add --help`）；`-y` 跳过交互确认。去掉 `-g` 则装到当前项目的
`.agents/skills/google-styleguide`（该命令可能改动 `.gitignore`，加
`--no-gitignore` 可阻止）。

**方式二：手动复制**：不依赖 npm，把 Skill 文件放到通用的 skills 目录：

```bash
mkdir -p ~/.agents/skills/google-styleguide
cp -R SKILL.md references ~/.agents/skills/google-styleguide/
```

项目级目录为 `.agents/skills/google-styleguide/`；GitHub Copilot 另支持
`.github/skills/`，OpenCode 另支持 `~/.config/opencode/skills/` 与
`.opencode/skills/`；其他 agent 按其约定放置即可，同 ID 重复时项目级优先。

## 使用原则

1. 先定位语言或主题，只取与当前改动相关的条目；跨语言场景（如 Angular 中
   写 TypeScript）两个文件都看。
1. 数字类约束（行宽、缩进、连续行缩进）以文件里的表为准；有格式化工具的
   语言一律以工具输出为准。
1. 本仓库是摘要与索引，规则冲突时以上游官方原文为准。
1. 生成代码通常豁免，但生成器本身（脚本、模板、输入文件）按手写代码标准评审。

## 状态与维护

- **状态**：持续维护的中文速查本，非 Google 官方规范；上游更新后按原文同步修订。
- **维护者**：zhìqiáng（见 `LICENSE`）；修订建议与勘误欢迎提 Issue 或 PR。
- **许可**：MIT，详见 [LICENSE](LICENSE)。
- **更新方式**：对照上游修改 `references/` 下对应文件；涉及行宽、缩进、工具或
    新增语言时，同步更新 `SKILL.md` 索引与本文。

## See also

- [Google Style Guides（官方站点）](https://google.github.io/styleguide/)
- [google/styleguide（上游仓库）](https://github.com/google/styleguide)
- [SKILL.md](SKILL.md)（Skill 入口与完整索引）
