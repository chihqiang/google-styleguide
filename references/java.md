# Java Style Guide

上游：<https://google.github.io/styleguide/javaguide.html>

## 硬指标

- 文件编码 UTF-8。
- 除行终止符外，源码里只允许 ASCII 水平空格（0x20）；char/字符串/text block 字面量里的其它空白必须转义。禁 Tab 缩进。
- 有专用转义序列的字符（`\b`、`\t`、`\n`、`\f`、`\r`、`\s`、`\"`、`\'`、`\\`）就用它，别写八进制（`\012`）或 Unicode（`\u000a`）转义。
- 其余非 ASCII 字符写原字符还是 `\uXXXX`，只看哪种更好读；字符串字面量与注释之外特别不建议用 Unicode 转义。用转义时加一句注释说明是什么（`// "μs"`）。
  **不要为了让代码「只含 ASCII」而牺牲可读性**：真有程序处理不了非 ASCII，是那个程序坏了，该修它。
- 行宽 100 字符（按 Unicode 码点数）。例外：`package`、`import` 行，超长 URL，长标识符（交给 google-java-format 处理）。
- 缩进 +2 空格。
- 连续行至少 +4 空格。
- 文件名 = 顶层类的大写敏感全名 + `.java`（一个文件一个顶层类，所以名字唯一）。`package-info.java` 同理，只是没有类声明。

## 文件结构

顺序固定，非空的相邻段之间空一行：

1. license / copyright（如有）
2. `package` 声明（必须有，不换行）
3. `import` 语句
4. 恰好一个顶层类

用完 `module-info.java` 的模块声明时，指令按块排列，每块之间空一行：`requires` → `exports` → `opens` → `uses` → `provides`。

Import 规则：

- 禁通配 import（`import foo.*`），禁 module import。
- 不换行，行宽限制不适用。
- 排序：静态 import 一组在前，普通 import 一组在后，两组之间空一行；组内按 ASCII 排序（注意比的是导入的**名字**而非整行，`.` 排 `;` 前）。
- 静态嵌套类用普通 import，不用 static import。

类内成员顺序由作者定，但要有内在逻辑，且维护者能解释得清（比如按功能分组）；**不能**按「谁最后加的放最后」排成「按加入日期」的时序。重载方法与重载构造器必须各自连续放，中间不许插别的成员——修饰符（`static`、`private`）不同也一样。

## 格式

- 大括号用 K&R 风格：`{` 不换行；`{` 后换行；`}` 前换行；`}` 后换行**仅当**它结束一条语句或一个方法/类体（`} else {`、`},` 不换行）。
- `if`/`else`/`for`/`do`/`while` 即使只有一条语句也要大括号。
- 空块可以写成 `{}`，但多块语句（`if/else`、`try/catch/finally`）里不许用紧凑空块。
- 换行时在高语法层级断开：非赋值运算符断在符号**前**（与 C++/JS 相反，这是 Java 的特例）；赋值运算符断在符号**后**（两种都行）；方法/构造器/record 名与它后面的 `(` 不拆开；逗号跟着前一个 token；lambda 与 switch 规则的 `->` 两侧不乱断（只有箭头后是单个无括号表达式时才允许在箭头后断）。
- 即使一行放得下，作者也有权折行；能靠「提个方法或局部变量」解决的优先那么解决。折行后的目标是有助于读懂，不是行数最少。
- 续行至少比原行多缩进 4 空格；多个续行缩进可以不一致，但只有**语法上平行**的两行才用同一级缩进。
- 括号：能消除歧义、能让读者少背优先级表的地方就加分组括号，这是**推荐**做法——不能假设每个人都记得整张 Java 运算符优先级表。
- 垂直空白：类的相邻成员（字段、构造器、方法、嵌套类、静态/实例初始化块）之间**必有**一个空行。两个相邻字段之间的空行可选（用来做逻辑分组）。首个成员之前、末个成员之后的空行既不鼓励也不反对。别处也可以为可读性插单个空行；连续多个空行允许，但从不要求。
- 水平空白只在规范列举的位置出现：关键字与 `(` 之间、`}` 与它后面的 `else`/`catch` 之间、`{` 之前（`@SomeAnnotation({a, b})` 与 `String[][] x = {{"foo"}};` 两处例外）、二元/三元运算符两侧（含 `extends Foo & Bar` 的 `&`、`catch (A | B e)` 的 `|`、foreach 的 `:`、lambda 与 switch 规则的 `->`；但 `Object::toString` 的 `::` 与 `object.toString()` 的 `.` 不算）、`,`/`;`/`:` 及其后、强制转换的 `)` 之后、`//` 两侧、类型与声明符之间（`List<String> list`）、数组初始化器的 `{` 内侧（可选）、类型注解与 `[]`/`...` 之间。
- **水平对齐从不做要求**：单纯为了对齐去加空格是允许的，但规范从不要求，也不要求维持既有的对齐。为对齐去改无关行更不允许——那会污染版本历史、拖慢评审、加重合并冲突，这些实际代价优先于对齐。

```java
if (condition()) {
  something();
} else if (otherCondition()) {
  somethingElse();
} else {
  lastThing();
}
```

## 具体构造

### 变量的声明

- 一条声明只声明一个变量（字段与局部都一样），`int a, b;` 不行。唯一例外是 `for` 头里。
- 局部变量**不**集中在块首声明，靠近首次使用处声明，且尽量带初始化。

### 数组

- 方括号属于**类型**：`String[] args`，不写 `String args[]`。
- 数组初始化器可以当块状结构排版（每个元素一行、尾随逗号），也可以紧凑写。

### switch

- 块内容缩进 +2，每个 `case`/`default` 标签从这个 +2 缩进开始。
- 新式 switch（`case X ->`）：规则可写一行，前提是不超列宽且 `->` 后若是非空块则必须在 `{` 后换行。多行 `->` 块内再 +2 缩进。
- 旧式 switch（`case X:`）：标签的冒号后必须换行，语句组内再 +2 缩进。语句组要么以 `break`/`continue`/`return`/抛异常终止，要么写注释说明「会落到下一个分支」（`// fall through` 即可），最后一组不用注释。
- **每个 switch 都必须穷尽**：即使语言不要求。枚举覆盖所有值、或加 `default`（内容为空也算）。
- **switch 表达式必须用新式**（箭头）。

```java
switch (number) {
  case 0, 1 -> handleZeroOrOne();
  default -> {
    logger.atInfo().log("Surprising number %s", number);
    handleSurprisingNumber(number);
  }
}
```

### 枚举

枚举就是类，类的格式规则全部适用。常量后的逗号之后可以换行，也可以加空行分组。枚举常量之间的空行不受「相邻成员必空一行」约束，可用来分组。没有方法、常量也无文档的枚举，可以当数组初始化器写成一行：

```java
private enum Suit { CLUBS, HEARTS, SPADES, DIAMONDS }
```

### 注解

- **类型注解**（`@Target(ElementType.TYPE_USE)` 的）紧贴在它修饰的类型前：`final @Nullable String name;`。
- 修饰类/包/模块的注解写在文档注释之后、声明之前，**一个注解一行**；这种换行不算续行，缩进不加级。
- 方法/构造器注解同样写在文档注释之后、**一个注解一行**；唯一例外：只有一个**无参**注解时可以跟在签名首行（`@Override public int hashCode() { ... }`）。
- 字段注解也紧跟文档注释之后，但**可以多个写在同行**（`@Partial @Mock DataLoader loader;`），带参数的也行。
- 参数与局部变量的注解没有专门规则（类型注解除外，见上）。

### 修饰符顺序

类与成员修饰符按 JLS 推荐的顺序写：

```java
public protected private abstract default static final sealed non-sealed
  transient volatile synchronized native strictfp
```

模块 `requires` 上的修饰符顺序：`transitive static`。

### 实现注释

- 块注释与周围代码同缩进，`/* ... */` 或 `// ...` 都行；多行 `/* ... */` 的后续行 `*` 要与上行的 `*` 对齐。
- 不要用星号画框。
- 想让格式化工具重新折行，就用 `/* ... */`（多数工具不重排 `//` 块）。
- `TODO` 用于临时方案、短期解、够用但不完美的地方。格式：`TODO` 全大写 + 冒号 + 能提供上下文的资源链接（最好是 bug 号，带跟进记录）+ `-` 开头的说明。目的是能一把搜出来。**别把 TODO 挂在某个人或团队身上当上下文**。
- 说明里要给出具体日期（「Fix by 2025-11」）或具体事件（「等所有客户端都能处理 XML 响应就删掉」），别写「将来某天」。

```java
// TODO: example.com/12345678 - Remove this code once othermodule is refactored.
```

Javadoc（`/** */` 或 `///`）是另一回事，见下文。

## 命名

| 对象 | 规则 | 例 |
|---|---|---|
| 包 | 全小写，直接拼接，无下划线 | `com.example.deepspace` |
| 类 / 接口 / 枚举 | UpperCamelCase，名词 | `ImmutableList`、`Readable` |
| 方法 | lowerCamelCase，动词 | `sendMessage` |
| 常量（`static final` 且深度不可变、无副作用） | UPPER_SNAKE_CASE | `NUMBER`、`COMMA_JOINER` |
| 非恒定字段 | lowerCamelCase | `computedValues` |
| 参数、局部变量 | lowerCamelCase | `index` |
| 类型变量 | 单大写字母（可带数字）或 `FooT` | `E`、`T2`、`RequestT` |
| 测试类 | 被测类名 + `Test` | `HashImplTest` |

- 只用 ASCII 字母数字，少量场景用下划线；包名**不用下划线**，只用小写字母与数字。
- **不用**特殊前后缀：`name_`、`mName`、`s_name`、`kName` 都不是 Google 风格。
- 局部变量即使 `final` 也不当常量，别写全大写。
- 测试方法名可用下划线分段：`transferMoney_deductsFromSource`。
- 公开方法的参数名**不要用单个字符**。
- 极少数情况下（如多段版本号）可以用下划线分隔相邻数字——数字没有大小写变体。
- 匿名变量可用 `_`（`Predicate<String> p = _ -> true;`、`catch (NumberFormatException _)`），凡语法允许的地方都能用；别自造 `unused`/`ignored` 之类名字。

## 驼峰转换（含缩写）

1. 转成纯 ASCII，去撇号。
2. 拆词（空格、连字符、其他标点）。
3. 全部转小写（含缩写），再把每个词首字母大写（UpperCamelCase）或除首词外大写（lowerCamelCase）。
4. 拼接。

| 原文 | 正确 | 错误 |
|---|---|---|
| XML HTTP request | `XmlHttpRequest` | `XMLHTTPRequest` |
| new customer ID | `newCustomerId` | `newCustomerID` |
| inner stopwatch | `innerStopwatch` | `innerStopWatch` |
| supports IPv6 on iOS? | `supportsIpv6OnIos` | `supportsIPv6OnIOS` |
| YouTube importer | `YouTubeImporter` | `YoutubeImporter`（可接受但不推荐） |
| Turn on 2SV | `turnOn2sv` | `turnOn2Sv` |
| Guava 33.4.6 | `guava33_4_6` | `guava3346` |

某个词在英文里连写与带连字符都对时（`nonempty` / `non-empty`），两种写法都算合规（`checkNonempty` 与 `checkNonEmpty` 都可以）。

## 编程实践

- `@Override` 只要合法就必须加。
- 捕获的异常不许静默吞掉：典型处理是记日志，或者判定「不可能发生」时重新抛成 `AssertionError`。确实要什么都不做，必须写注释说明为什么正当。
- 静态成员用类名限定访问，不用实例或表达式访问。
- 不用 `finalize()`（**不许覆写 `Object.finalize`**）。
- 数组初始化器可以当块处理，也可以紧凑写。
- `long` 字面量用大写 `L` 后缀（`3000000000L`）。
- 修饰符顺序：`public protected private abstract default static final sealed non-sealed transient volatile synchronized native strictfp`。
- `record` 按 JLS 常规使用。
- **`text block`（`"""`）的排法有硬规则**：开头的 `"""` 必须另起一行，可以跟其它构造一样缩进，也可以顶格到左边距；结尾的 `"""` 也另起一行，且与开头 `"""` 同缩进，同一行后面可以继续跟代码。正文每一行至少缩进到与开头/结尾 `"""` 齐平（缩进更多的话，多出来的空格会变成字符串内容）。文本块内容**不受 100 列行宽限制**。
- `@Deprecated` 标注废弃项，且必须写清调用点该怎么改。

## Javadoc

- 每个可见（`public`，或 `public`/`protected` 且所在类可见）的类、成员、record component 至少要有 Javadoc。
- 例外：`getFoo()` 这类自解释成员可省；`@Override` 方法可省。但**别拿「没什么可说」当借口**省掉读者真需要的信息——record 组件叫 `canonicalName` 时如果照字面只能写出 `@param canonicalName the canonical name`，而读者可能在意它的格式，那就还得写。
- 两种写法都合法：传统 Javadoc（`/** ... */`，每行以 `*` 对齐——后续行的 `*` 要与上一行的 `*` 对齐）与 Markdown Javadoc（每行以 `///` 开头）。
  整块能放一行时可用 `/** 一句话。 */`，但有块标签时不适用。
- 段落：传统形式中间空一行（只含对齐的 `*`），除首段外每段开头写 `<p>`（紧跟首词不空格），`<ul>`/`<table>` 这类块级元素前不加 `<p>`。Markdown 形式照常空行分段。
- 摘要片段是名词短语或动词短语，**不是**完整句子：不以「A `Foo` is a...」「This method returns...」开头，也不写成祈使句「Save the record.」；但首字母大写、按句子加标点。常见错误是 `/// @return the customer ID`，应改成 `/// Returns the customer ID.` 或 `/// {@return the customer ID}`。
- 块标签顺序：`@param`、`@return`、`@throws`、`@deprecated`，四类标签的描述都不许空；超一行时传统形式续行相对 `@` 缩进 4 空格以上，Markdown 形式恰好 2 空格（4 空格会被当成代码块）。
- HTML 转义：`<`、`>`、`&` 要转义。

## 注释补充

- 块注释不要用星号画框；想让格式化工具重排就用 `/* ... */`，`//` 块工具一般不重排。
- 注释按叙述文写：该大写大写、该带标点带标点。

## 提交前自查

- 用 google-java-format 格式化过。
- 无通配 import，import 分组与排序正确。
- 命名逐项对表，尤其常量与类型变量。
- 每条 `catch` 都有处置或注释。
- 类成员之间有单个空行（相邻字段可省），没有堆叠的连续空行。
- 折行断在运算符前（赋值符号后可）、续行至少 +4 空格；没有为对齐改无关行。
- 可见成员有 Javadoc，摘要句独立成句。
- 每个 `switch` 都穷尽（有 `default` 或覆盖全部枚举值），switch 表达式用箭头语法，旧式 switch 的贯穿处带注释。
- 一条声明一个变量，数组方括号跟类型，注解与修饰符顺序正确。
- `text block` 的三对引号各占一行且同缩进，正文不再欠缩进。
- 没有做无谓的水平对齐（也没为对齐改无关行）；没有用星号画框的注释。
- `TODO` 格式统一（`TODO: <上下文> - 说明`），上下文是 bug 号而不是人名。
- 匿名变量用在允许的地方（`_`），不是自造的 `unused` 名字。
- `long` 字面量后缀是大写 `L`，不是小写 `l`。
