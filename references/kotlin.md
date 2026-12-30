# Kotlin Style Guide

上游：<https://developer.android.com/kotlin/style-guide>（Android/Kotlin 官方风格，Google 维护）

## 硬指标

- 源文件编码 UTF-8。
- 缩进 4 空格。
- 行宽 100 字符。例外：`package`、`import` 行、KDoc 里的长 URL、可整体粘贴的命令行。
- 一行一条语句，不用分号。
- 除行终止符外，源码里只允许 ASCII 水平空格（0x20）；字符串与字符字面量里的其它空白一律转义。
- 有专用转义序列的字符（`\b`、`\n`、`\r`、`\t`、`\'`、`\"`、`\\`、`\$`）就用它，别写成 `\u000a` 这种 Unicode 转义。
- 其余非 ASCII 字符直接写原字符还是写 `\uXXXX`，只看哪种更好读：可打印字符别用转义（`"μs"` 优于 `"\u03bcs"`）；不可打印字符用转义并按需注释。

## 文件结构

`.kt` 文件按序：

1. copyright / license（可选，用多行 `/* */`，不用 KDoc 或 `//` 形式）
2. 文件级注解（`@file:` 目标，位于头注释与 package 之间）
3. `package` 声明（不换行）
4. `import` 语句
5. 顶层声明

各段之间恰好空一行。import 合并为一个列表、按 ASCII 排序，**禁通配 import**，不换行。

类内成员的顺序与顶层声明同一套规则。

- 一个文件聚焦单一主题：一个公开类型，或「对多个接收者类型做同一件事」的一组扩展函数。无关声明分文件放，单文件里的公开声明越少越好。
- 内容数量与顺序没有硬限制，但**要有能对评审解释的逻辑顺序**：靠前的声明为靠后的铺垫。别习惯性往末尾追加（那变成「按添加时间」排）。

## 命名

- 标识符只用 ASCII 字母数字与少量下划线；不用 `name_`、`mName`、`s_name`、`kName` 这类前后缀（backing property 的 `_` 前缀除外）。
- 包名全小写直接拼接：`com.example.deepspace`。
- 类型 PascalCase，名词；测试类以被测试类名开头、`Test` 结尾（`HashTest`、`HashIntegrationTest`）。
- 函数 camelCase，动词；测试函数可用下划线分段（`pop_emptyStack`）。
- `@Composable` 且返回 `Unit` 的函数用 PascalCase，按名词命名（`NameTag`）。
- 函数名不许含空格（`` fun `test every case`() `` 不行）。
- 常量 UPPER_SNAKE_CASE：`val` 且无自定义 getter、内容深度不可变、无副作用；标量常量必须加 `const`。常量只能定义在 `object` 或顶层。
- 非常量用 camelCase（实例属性、局部属性、参数）。
- backing property 与真实属性同名，加 `_` 前缀。
- 类型变量：单大写字母（可带一位数字，如 `T2`）或类名 + `T`（`RequestT`）。
- 驼峰规则同 Java：`XML Http Request` → `XmlHttpRequest`，`new customer ID` → `newCustomerId`。

## 格式

### 大括号

- `when` 分支与 `if` 表达式如果只有不超过一个 `else` 且能单行放完，可以不加大括号：

```kotlin
if (string.isEmpty()) return

val result =
    if (string.isEmpty()) DEFAULT_VALUE else string
```

- 其余情况（`if`、`for`、`when` 分支、`do`、`while`）必须加大括号，即使体为空或只有一条语句。
- 非空块用 K&R：`{` 不换行，`{` 后换行，`}` 前换行；`} else {`、`},` 不换行。
- **空块也要 K&R**：`catch (e: Exception) { }` 合法，`catch (e: Exception) {}` 不行（花括号里要留一个空格）。

### 换行

- **断行优先切在更高语法层级**。具体：在运算符或中缀函数名**之后**断行（与 Java 相反）；`.`、`?.`、`::` 断在符号**之前**；方法/构造器名与其后的 `(` 不拆开；`,` 跟着前一个 token；lambda 的 `->` 跟着前面的参数列表。
- 续行默认 +4 空格（或按 IDE/ktfmt 输出）。缩进对块内代码与注释一视同仁。
- 函数签名一行放不下时，**每个参数独占一行、缩进 +4**；闭括号与返回类型各自起一行、不再额外缩进：

```kotlin
fun <T> Iterable<T>.joinToString(
    separator: CharSequence = ", ",
    prefix: CharSequence = "",
    postfix: CharSequence = ""
): String {
  // ...
}
```

- 属性初始化器一行放不下时，在 `=` **之后**换行并缩进一级；带 `get`/`set` 的属性各自起行、缩进 +4，按函数规则排；只有一行的只读属性可以写 `val defaultExtension: String get() = "kt"`。
- 函数体只有一个表达式时可以写成表达式函数：`override fun toString(): String = "Hey"`。

### 空白

- 关键字与其后的 `(` 之间一个空格；关键字（`else`、`catch`）与其前的 `}` 之间也要一个空格。
- `{` 前一个空格；二元运算符两侧各一个空格，lambda 的 `->`、成员引用的 `::`、`.` 分隔符、范围运算符 `..` 两侧同理（`1..4` 不写空格）。
- `:` 前加空格只在两种场合：类声明里指定基类/接口，以及 `where` 子句里的泛型约束（`class Foo : Runnable`、`where T : Comparable<T>`）。其它场合（类型注解、`case` 之后的 `:`）前面不加。
- 冒号后空一格、前不空（类型注解除外，见上）。`,` 后一个空格。
- `//` 行尾注释前后各至少一个空格。
- 垂直空白：类的连续成员之间一个空行；两个连续属性之间可省（用来分组、或把 backing property 与其公开属性挨在一起）；语句之间按需空行分组；函数首语句前、类首成员前、类末成员后的空行可有可无。**连续多个空行**允许但不鼓励。
- 一行开头/结尾不加多余空格。

## 具体构造

- **枚举**：无函数且常量无文档时可单行 `enum class Answer { YES, NO, MAYBE }`；多行时常量间不必空行，但有函数体的常量前后空一行。
- **注解**：成员/类型注解放被注解构造的上一行；无参数注解可单行并列（`@JvmField @Volatile`）；只有一个无参注解时允许同行（`@Volatile var x`）。`@[...]` 仅用于带显式 use-site target 且合并 2 个以上无参注解。
- **隐式类型**：表达式函数体或属性初始化器是标量、或返回类型可从体明显推断时可省；写库时公开 API 保留显式类型。

## 文档（KDoc）

```kotlin
/**
 * 多行 KDoc 写在这里，
 * 正常换行即可。
 */
fun method(arg: String) {
  // ...
}

/** 特别短的单行 KDoc。 */
```

- 整块（含注释符号）能放一行时可用单行形式；有块标签时不行。
- 段落之间空一行（只含对齐的 `*`）。
- 块标签顺序：`@constructor`、`@receiver`、`@param`、`@property`、`@return`、`@throws`、`@see`；标签后描述不许空；续行相对 `@` 缩进 4 空格。
- 每块以摘要片段开头：名词短语或动词短语，不是完整句子，但首字母大写、按句加标点。
- 公开类型及其 public/protected 成员至少要有 KDoc。`getFoo` 这类自解释函数与 `@Override` 方法可省。

## 提交前自查

- 文件顺序正确、import 无通配且已排序。
- 缩进 4 空格，行宽 100。
- 常量只有真正深度不可变才用 UPPER_SNAKE_CASE，标量加了 `const`。
- `if`/`for`/`when` 分支该带大括号的都带了。
- 公开 API 有 KDoc，摘要片段写法正确。
- 函数签名换行时每参数一行 +4 缩进，闭括号与返回类型各占一行；单表达式函数用了表达式函数写法。
- 类成员顺序与顶层声明规则一致；连续成员之间有空行。
- 空块写成 `{ }` 而不是 `{}`；`:` 前的空格只出现在继承/`where` 约束处。
- 断行断在更高语法层级：运算符后、`.`/`?.`/`::` 前。
