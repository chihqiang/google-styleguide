---
name: google-styleguide
description: Google 风格规范速查，按语言拆分（C++/Java/Python/Go/JS/TS/Swift/Kotlin/Shell/CSS/XML 等 24 种），另含文档/README、Git 提交信息、Markdown 排版、格式化工具配置；写码、评审、格式争论、写文档或提交时按需查对应文件
---

# Google Style Guide

Google 开源项目风格规范的本地速查本。一个语言一个文件，落到具体条目时再读，别一次全读。

## 事实来源

上游是 <https://google.github.io/styleguide/>（对应 [google/styleguide](https://github.com/google/styleguide) 仓库）。
本 skill 是摘要与索引，**规则冲突时以官方原文为准**；上游改了、这里没跟上，按原文改本文件。

## 语言索引

| 语言 | 文件 | 行宽 | 缩进 | 工具 / 检查 |
|---|---|---|---|---|
| C++ | `references/cpp.md` | 80 | 2 空格 | clang-format、cpplint |
| Java | `references/java.md` | 100 | 2 空格 | google-java-format |
| Python | `references/python.md` | 80 | 4 空格 | Black / Pyink、pylint |
| Go | `references/go.md` | 无硬限制 | gofmt 决定 | gofmt -s、go vet |
| JavaScript | `references/javascript.md` | 80 | 2 空格 | clang-format |
| TypeScript | `references/typescript.md` | 同 JS | 同 JS | tsc、clang-format |
| Kotlin | `references/kotlin.md` | 100 | 4 空格 | ktfmt / IDE |
| Swift | `references/swift.md` | 100 | 2 空格 | swift-format |
| Objective-C | `references/objective-c.md` | 100 | 2 空格 | clang-format |
| C# | `references/csharp.md` | 100 | 2 空格 | dotnet format |
| Rust | `references/rust.md` | 100 | rustfmt 决定 | rustfmt |
| Dart | `references/dart.md` | 80 | dart format 决定 | dart format、dart analyze |
| Shell | `references/shell.md` | 80 | 2 空格 | ShellCheck |
| HTML/CSS | `references/html-css.md` | HTML 无建议 | 2 空格 | W3C validator |
| JSON | `references/json.md` | 无 | 2 空格 | — |
| XML | `references/xml.md` | 无 | 2 空格 | RELAX NG 校验 |
| Markdown | `references/markdown.md` | 80 | 4 空格（嵌套列表） | mdformat |
| Angular | `references/angular.md` | 随 TS | 随 TS | — |
| Common Lisp | `references/common-lisp.md`（格式）+ `references/common-lisp-programming.md`（选型/性能） | 100 | 4 空格 | Emacs cl-indent |
| Haskell | `references/haskell.md` | 80 | 4 空格 | GHC -Wall -Werror |
| R | `references/r.md` | 无官方 | 2 空格 | — |
| Verilog/SystemVerilog | `references/verilog.md` | 100 | 2 空格 | Verible |
| Vim script | `references/vimscript.md` | 80 | 2 空格 | — |
| Tcl/Tk | `references/tcl.md` | 无上游规范 | — | — |

## 非语言规范

上游站点还有几块不属于任何单一语言，单独成文：

| 主题 | 文件 | 管什么 |
|---|---|---|
| 文档 / README | `references/docs.md` | README 命名与位置、最小内容清单、文档策略（改码同步改文档、删死文档、别重复造通用指南） |
| 提交信息 | `references/commits.md` | 七条规则：标题 50 字符、祈使语气、空行分界、正文 72 字符换行、讲 why 不讲 how |
| Markdown 排版 | `references/markdown.md` | 标题、列表、代码块、链接、图片、表格的落笔细则 |
| 工具与编辑器配置 | `references/tools.md` | 每种语言该跑哪个格式化/检查工具，上游官方配置文件在哪 |

`docs.md` 管写什么、放哪、什么时候删；`markdown.md` 管怎么排版。要写 README 或文档时两个都看。

上游有规范但本仓库未单列的：Dart 的 Usage/Design 篇章见 `references/dart.md` 的链接指引；
Tcl 只有语法定义（Dodekalogue），风格部分已注明是通行做法而非官方规范；
Common Lisp 按「格式」与「选型/性能」拆成两个文件，对应上游 `lispguide` 与 `lispprogrammingguide`；
Vim script 的扩展部分（库分离、配置、依赖、statusline、vi 兼容模式）在 `references/vimscript.md` 的「扩展篇」。

## 通用原则

Google 各语言规范的共同前提，先记这几条，再看语言细节：

- **优化读者，不是写者**：命名和格式为下一个人省力，不为少敲几个字符。缩写只在项目外的人也认识时才用。
- **一致性压倒个人偏好**：规范没写的地方跟着周围代码走；已存在的风格不要顺手改。
- **规则要能落地**：能交给工具就别靠人记。有格式化工具的语言，格式一律以工具输出为准。
- **规范变更是独立改动**：全局格式化、重命名、风格迁移单独提一个 CL/PR，别混进功能改动里。
- **包容性语言**：命名与注释避免 `master`/`slave`、`blacklist`/`whitelist`、`redline` 一类词。

## 使用方式

1. 先定位语言，读对应 `references/<lang>.md`。跨语言（如 Angular 里写 TS）两个都读；写文档读 `docs.md` + `markdown.md`；写提交信息读 `commits.md`；配格式化或 CI 检查读 `tools.md`。
2. 只取与当前改动相关的条目，不要把整篇规范倒给用户。
3. 数字类约束（行宽、缩进、连续行缩进）一律以文件里的表为准，别凭印象。
4. 给出建议时带上「为什么」一句：多数规则的动机是读者效率、可自动化、或避免已知坑。

## 生成与第三方代码

各语言规范基本都豁免生成代码（protobuf、代码生成器产物），但**生成器本身要符合规范**：
生成脚本、模板、输入文件一样纳入评审。手写代码标准高于生成代码。
