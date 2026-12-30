# Haskell Style Guide

上游：<https://google.github.io/styleguide/haskellguide.html>

## 结构

- 模块开头放 pragmas：

```haskell
{-# OPTIONS_GHC -fno-warn-orphans #-}
{-# LANGUAGE TupleSections #-}
```

  - 需要时最多一个 `OPTIONS_GHC`，放最上。`-fno-warn-orphans` 这类只对当文件有效的选项才放这里，`-O2` 这类放 `.cabal`。
  - `LANGUAGE` pragma 每个扩展一条，按字母序，放在 `OPTIONS_GHC` 之后。
  - 扩展必须在每个用到它的源文件里显式列出，不许在 `.cabal` 里全局开——后来读代码的人得能看见当前生效的扩展。
  - `INLINE`/`INLINEABLE` 只在实测有性能收益时用，紧跟被它标注的声明。
  - **扩展分两类：白名单可以按需开，其余一律避免**。白名单（不算有争议）：`DeriveDataTypeable`、`DeriveGeneric`、`DeriveFunctor`、`DeriveFoldable`、`DeriveTraversable`、`BangPatterns`、`CPP`、`FlexibleContexts`、`ForeignFunctionInterface`、`GADTs`、`GeneralizedNewtypeDeriving`、`MagicHash`、`MultiParamTypeClasses`、`NamedFieldPuns`、`OverloadedStrings`、`PatternGuards`、`Rank2Types`/`RankNTypes`、`RecordWildCards`、`DisambiguateRecordFields`、`ScopedTypeVariables`、`TemplateHaskell`、`TupleSections`、`TypeFamilies`、`ViewPatterns`。白名单之外的要避免：稳定性没保证、加重读者负担、还可能逼调用方也开。即便是白名单里的，也要掂量「换来的表达力值不值读者多背一条规则」。
- **模块与所有导出的顶层元素都要有 Haddock 注释**，紧贴在被注释的元素之前。写法是正经句子：大写开头、带标点。参数名与类型不必在 Haddock 里重复（声明处已经写了）。极简单的类型同义词之类可以不写。
- Haddock 里的内联链接省着用：值得让读者点进去看、且是该 API 名在注释里的**第一次**出现时才加，后面别重复。
- 模块**都应有显式导出列表**；列表从 `module` 之后换行开始，格式化方式同其它列表；逻辑相关项可同行。
- 导出顺序讲得通，它就是 Haddock 里的显示顺序。
- 不要出于「方便」re-export 模块；只有两种情况可以：把 `Internal` 模块里本来不导出的东西导出来，或做一个只 re-export 本包公共模块的 `package` 模块。

## 导入

- 可以分组，组间空一行；推荐分成「外部模块」与「项目内部模块」两组。
- 组内按完整模块名字母序。
- 可以 qualified，也可以只导入需要的符号，两者可并存。
- 同包的模块可以整体导入，但不鼓励。
- qualified 名一般用模块名最后一段；相关模块可用同一前缀。

```haskell
import Data.Maybe (mapMaybe, maybeToList)
import qualified Data.Text as T
import qualified Data.Text.Encoding as T
import qualified Data.Text.IO as T

import AnInternalProject.Data.WhoopTree
```

约定俗成的短名（可照用）：`BS`（ByteString）、`BL`（lazy ByteString）、`HM`（HashMap）、`HS`（HashSet）、`M`（Map）、`S`（Set）、`T`（Text）、`TL`（lazy Text）。

## 警告

代码必须在 `-Wall -Werror` 下干净编译。GHCi 里可以 `:set -Wall` 对齐。确需孤儿实例时（实例既不在类所在模块也不在类型所在模块）才加 `{-# OPTIONS_GHC -fno-warn-orphans #-}`。

## 格式

- 优先用布局（layout），少用 `{}` 与 `;`——除了一行式定义。
- 行宽 80，不留行尾空白。
- 顶格声明之间空一行。导入与第一个顶层声明之间空两行；文件里的大段落之间也空两行。`where` 子句里的声明之间不必空行（声明多且长时有时空）。
- 缩进 4 空格。续行相对于上一行缩进一级，而不是相对于外层结构。
- 运算符两侧各一个空格；逗号、分号后一个空格；反斜杠（lambda）后**不**加空格：`\s -> s ++ reverse s`。
- 运算符做 section 时，未应用的那一侧不加空格：`map (++ " likes noodles") people`。
- **列表用「前置逗号」**：跨多行的列表（导出/导入列表、列表值、record 字段声明与取值），逗号写在后续行行首，闭合括号单独一行：

```haskell
exceptions =
    [ InvalidStatusCode
    , MissingContentHeader
    , InternalServerError
    ]
```

  逻辑上成组的几个值放同一行（逗号 + 空格分隔）也可以。

- 各类构造的排布习惯：
  - `where`：本地声明相对主表达式用**悬挂缩进**；`module`/`class`/`instance` 声明用行尾 `where`。
  - `deriving`：跟在声明行尾，或单独一行。
  - `case ... of`：`of` 与 `case` 同行，分支缩进；`->` 能对齐就对齐。
  - `let ... in`：`in` 放在 `let` 那行的下一行并与它对齐；很短时可以整体一行。
  - `if ... then ... else`：`then`/`else` 缩进——相对于包含 `if` 的那行的缩进层级，而不是相对于 `if` 本身。
- 优先 guards 与模式匹配，别写嵌套 `if`。
- 注释用 `--`（pragma 与必须行内的除外）；代码在前的 `--` 前至少 2 空格，`--` 后有文字则 1 空格。顶层元素前都要有 Haddock 注释，讲**用途**不讲实现；实现里的注释只解释非显然的取舍。

## 类型声明

- **所有顶层函数都要写类型签名**。类型推断不是省签名的理由——签名本身就是文档。
- 在合理前提下用最多态的类型。

## 命名

- 混合大小写，**不用下划线**（Haskell 社区主流风格）。
- 下划线的例外：未使用参数用 `_`；需要说明用途时 `_sizeHint`；QuickCheck/测试相关命名 `prop_UnionIsAssociative`、`test_SetOperations`、`Data.MultiWaySet_Test`；逻辑名恰是保留字时加尾下划线 `type_`。
- 用撇号表示「变体」：`fib` 与 `fib'`。
- 列表用复数惯用法：`(a:as)`。
- 作用域只有几行的变量用短名甚至单字母是好的，能突出结构。
- 模块名用**单数**：`Data.Map`，不是 `Data.Maps`。

## 惯用法

- **别写部分函数**，也别用 `base` 里的部分函数（`head`、`(!!)`、`minimum`、`fromJust`、`read`）：改用模式匹配、guard 或 `Maybe`/`Either`。例外只在紧邻的模式匹配/guard 已经保证了安全性时（`defaultChoice [] = "beige"; defaultChoice opts = minimum opts`）；模块内部不变量保证某分支到不了时，用 `error` 写清不变量名比返回错值好。
- point-free 风格适度：能让代码更清晰就用，隐藏了参数含义就别用。
- 组合子（combinator）优先于手写递归。
- 尽量用 QuickCheck 写测试（效果出奇地好）；需要显式断言的特殊场景用 HUnit，最后用 Test Framework 统一组织。
- `Arbitrary` 实例写在对应的 `_Test` 模块里（需要时配上关闭孤儿实例警告的选项）。各 case 权重要么均匀，要么写清为什么不是。

## 提交前自查

- `-Wall -Werror` 干净。
- 每个顶层函数有类型签名。
- 有显式导出列表，导入分组且字母序。
- 行宽 80，缩进 4 空格，无 Tab，无行尾空白。
- 命名无下划线（除允许的例外），模块名单数。
- 模块与导出元素都有 Haddock，且是正经句子；内联链接只在首次出现时加。
- 属性用 QuickCheck 写，`Arbitrary` 实例在对应 `_Test` 模块里。
- `LANGUAGE` 扩展都在白名单内、逐文件显式列出、按字母序；没在 `.cabal` 里全局开。
