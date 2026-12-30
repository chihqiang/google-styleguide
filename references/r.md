# R Style Guide

上游：<https://google.github.io/styleguide/Rguide.html>

> Google R 规范是 [Tidyverse 风格指南](https://style.tidyverse.org/) 的 fork（CC BY-SA 2.0），只写了与 tidyverse 的差异以及差异的原因。**未提到的部分按 tidyverse 指南执行。**
> 所以本文件也短：只有 Google 额外要求的那几条。

## 语法

### 命名

- 函数用 `BigCamelCase`：一眼能区分函数与其它对象。

```r
DoNothing <- function() {
  return(invisible(NULL))
}
```

- 私有函数以点开头，既表明归属也表明用途：

```r
.DoNothingPrivately <- function() {
  return(invisible(NULL))
}
```

- 以前推荐过 `dot.case` 命名对象，现在**不再推荐**——它和 S3 方法名冲突，容易混淆。对象名用 `snake_case`。

### 不要用 attach()

`attach()` 制造错误的可能性太多，别用。

## 管道

- **不支持右手赋值**（`->`）：

```r
# 不要这样
iris %>%
  dplyr::summarize(max_petal = max(Petal.Width)) -> results
```

  理由：与其它语言习惯差异太大，代码里找对象定义变难（搜 `foo <-` 比搜 `foo <-` 加 `-> foo` 容易，后者还可能跨行）。

- 显式 `return()`，不要依赖 R 的隐式返回：

```r
# 好
AddValues <- function(x, y) {
  return(x + y)
}

# 不好
AddValues <- function(x, y) {
  x + y
}
```

## 命名空间

- 所有外部函数都**显式限定命名空间**：`purrr::map()`。
- 不鼓励用 `@import` 把整包函数拉进来（Google 的 R 代码库很大，全量导入撞名风险太高）。
- `::` 有微小性能开销，但让依赖关系一目了然，值得。
- 例外（这些必须导入）：
  - 中缀函数（`%name%`）总是需要导入。
  - `rlang` 的某些代词，尤其是 `.data`。
  - 默认包（`datasets`、`utils`、`grDevices`、`graphics`、`stats`、`methods`）里的函数；必要时可以 `@import` 整包。
- 用 `@importFrom` 时，把标签放在用到该依赖的那个函数的 Roxygen 头里，而不是包级。

## 文档

- 每个包都要有包级文档文件，命名 `packagename-package.R`。

## 错误信息

- 生成错误信息时优先用 ASCII 风格的项目符号（`*`），不用 Unicode 符号。

## 格式

- **用 `styler` 包格式化**：Google 对每个提交的文件都跑一遍，保证一致性，让评审只管更重要的事。
- 缩进 2 空格，不用 Tab。
- 赋值用 `<-`，不用 `=`。
- 行宽建议 80 字符（tidyverse 惯例）。
- 逗号后空一格；二元运算符两侧空格：`x + y`。
- 管道链换行时 `%>%` 放行尾，后续行缩进 2 空格。

## 提交前自查

- 函数名 `BigCamelCase`，私有函数点开头，数据对象 `snake_case`。
- 没有 `attach()`，没有 `->` 右手赋值。
- 函数体显式 `return()`。
- 外部函数全部 `pkg::fun()` 形式，中缀与 `.data` 已导入。
- 包有 `packagename-package.R` 文档，错误信息用 `*` 项目符号。
- `styler` 跑过，文件风格与 tidyverse 基线一致。
- 命名空间限定用 `::`，`@importFrom` 标签写在用到该依赖的函数上方。
