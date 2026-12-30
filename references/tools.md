# 工具与编辑器配置

上游：<https://github.com/google/styleguide> 的 README「Editors & Tools」一节，
以及 <https://google.github.io/styleguide/> 站点根目录下的配置文件。

> 这些文件是规范的一部分：**有官方配置的地方就别自己调参数**。格式化工具的默认参数
> 往往就是上游规范的实现，改参数等于改规范。

## 官方配置与插件

| 语言 / 编辑器 | 文件 | 地址 |
|---|---|---|
| C++（Eclipse） | `eclipse-cpp-google-style.xml` | <https://google.github.io/styleguide/eclipse-cpp-google-style.xml> |
| C++（Emacs） | `google-c-style.el` | <https://raw.githubusercontent.com/google/styleguide/gh-pages/google-c-style.el> |
| Java | google-java-format | <https://github.com/google/google-java-format> |
| Python（pylint） | `pylintrc` | <https://google.github.io/styleguide/pylintrc> |
| Python（Vim） | `google_python_style.vim` | <https://google.github.io/styleguide/google_python_style.vim> |
| 多语言（Vim） | vim-codefmt | <https://github.com/google/vim-codefmt> |
| Kotlin | Android 官方风格（ktfmt 可对齐） | <https://developer.android.com/kotlin/style-guide> |
| Dart | `dart format` | <https://dart.dev/tools/dart-format> |
| R | styler 包（每个提交文件都跑） | <https://github.com/r-lib/styler> |
| Markdown | mdformat（上游自己用它，见源码里的 `mdformat off/on`） | <https://mdformat.readthedocs.io/> |

## 各语言该跑什么

| 语言 | 格式化 | 静态检查 |
|---|---|---|
| C++ | clang-format（Google 风格） | cpplint（<https://github.com/cpplint/cpplint>，上游已不再公开维护内部版） |
| Java | google-java-format | — |
| Python | Black 或 Pyink | pylint + 仓库根 `pylintrc` |
| Go | `gofmt -s` | `go vet` |
| JS / TS | clang-format；TS 还要过 tsc | Closure Compiler / conformance 检查 |
| Kotlin | ktfmt 或 IDE 默认 | — |
| Swift | 与上游规范对应的 formatter | `-warnings-as-errors` |
| Rust | `rustfmt`（`max_width = 100`） | clippy |
| Dart | `dart format` | `dart analyze` |
| Shell | — | ShellCheck |
| HTML/CSS | — | W3C validator |
| XML | — | RELAX NG 校验 |
| Verilog | `verible-verilog-format` | `verible-verilog-lint` |
| Markdown | mdformat | — |
| Haskell | — | `-Wall -Werror` |
| R | styler | — |

## 使用原则

- **能用工具就别靠人记**。格式类争论一律以工具输出为准；工具做不到的（命名、结构、注释）才靠评审。
- **不要为个别文件改全局配置**。要改就在同一个 PR 里把整个目录格式化过来，并单独成一个提交。
- **配置放仓库里**。`.clang-format`、`rustfmt.toml`、`.editorconfig`、`pylintrc` 都进版本控制，新人克隆下来就是对的。
- **CI 里跑同一个工具**。本地和 CI 用不同版本/参数，是「我这明明没报错」的常见来源。
- 编辑器侧优先用上游给的配置文件，而不是自己从零配一套。

## 提交前自查

- 格式化工具跑过，且用的是仓库里的配置（不是本地改过的参数）。
- 静态检查（pylint / go vet / tsc / ShellCheck / clippy / verible-lint 等）无告警或逐条说明豁免理由。
- 没有为个别文件改全局配置；要重排格式的事单独成一个提交。
- 新增语言/工具时，`.editorconfig`、`.clang-format` 一类配置进了版本控制。
