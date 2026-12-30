# Dart Style Guide

上游：Effective Dart 系列

- [Style](https://dart.dev/effective-dart/style)（命名、顺序、格式）
- [Documentation](https://dart.dev/effective-dart/documentation)
- [Usage](https://dart.dev/effective-dart/usage)
- [Design](https://dart.dev/effective-dart/design)

> 规则语气词：**DO** 必须做，**DON'T** 不许做，**PREFER** 优先做，**AVOID** 尽量不做，**CONSIDER** 可以考虑。

## 格式

- **DO 用 `dart format` 格式化**，不要手工对抗工具。
- **CONSIDER 让代码更「格式化友好」**：如果某段代码被 formatter 排版得难读，通常是代码结构问题（表达式过长、嵌套过深），改结构而不是改格式。
- **PREFER 每行 80 字符以内**。
- **DO 所有流程控制语句都用花括号**，即使只有一条语句。

## 命名

三种风格：`UpperCamelCase`、`lowerCamelCase`、`lowercase_with_underscores`。

| 对象 | 规则 | 例 |
|---|---|---|
| 类、枚举、typedef、类型参数 | UpperCamelCase | `SliderMenu`、`HttpRequest` |
| 扩展（extension） | UpperCamelCase | `SmartIterable` |
| 包、目录、源文件 | lowercase_with_underscores | `file_system.dart` |
| import 前缀 | lowercase_with_underscores | `as math` |
| 其它标识符（变量、参数、方法、属性） | lowerCamelCase | `userName` |
| 常量 | lowerCamelCase（PREFER） | `defaultTimeout` |

- **DO 缩写超过两个字母时按词来大写**：`HttpRequest`、`UserId`（不是 `HTTPRequest`、`userID`）。
- **PREFER 未使用的回调参数用 `_` / `__` 通配**。
- **DON'T 给非私有的标识符加前导下划线**。
- **DON'T 用前缀字母表示类型**（匈牙利命名）。
- **DON'T 显式给 library 起名字**（`library foo;` 没必要）。

## 导入顺序

1. `dart:` 开头的在前
2. `package:` 其次
3. 相对导入最后
4. `export` 单独成段，放在所有 import 之后
5. 各段内按字母序排列

## 文档注释

- **DO 用 `///` 写文档注释**，不用 `/* */` 块注释当文档。
- **PREFER 给公开 API 写文档注释**，库级文档用 `library` 级注释（CONSIDER）。
- **DO 首句是单句摘要**，并与正文空一行分开。
- **DO 注释按句子写**（大写开头、带标点）。
- 动词开头按语义选：
  - 函数/方法主要目的是做事的：第三人称动词开头（"Returns...", "Computes..."）。
  - 有返回值但不是做事：名词短语或非祈使动词短语。
  - 布尔变量/属性：以 "Whether" 开头。
  - 非布尔变量/属性：名词短语。
- **DON'T 同时给 getter 和 setter 写重复文档**。
- **DO 用方括号引用作用域内的标识符**（`[Foo]`），IDE 能跳转。
- 参数、返回值、异常用文字叙述（Dart 没有 `@param` 标签）。
- **DO 文档注释放在元数据注解之前**。
- **AVOID 滥用 Markdown 与 HTML**；代码块用反引号围栏（PREFER）。
- **PREFER 简洁**，避免显而易见或与上下文重复的说明。

## 用法（Usage）

- 库：`part of` 里用字符串；不 import 别的包 `src/` 下的库；import 路径不许穿进或穿出 `lib`；相对路径优先。
- 空值：变量不必显式初始化成 `null`；默认值不写 `null`；不和 `true`/`false` 做等值比较。
- `late` 只在确实要延迟初始化时用；需要判断是否已初始化的场景别用 `late`。可空类型优先用类型提升或空检查模式。
- 字符串：相邻字面量可拼接；优先插值；插值里能省花括号就省。
- 集合：优先字面量；判断空用 `isEmpty` 而不是 `.length == 0`；别用 `Iterable.forEach()` 传函数字面量；按类型过滤用 `whereType()`；`cast()` 能避免就避免，`List.from()` 只在确实要换元素类型时用。
- 函数：需要给函数起名就用函数声明，能 tear-off 就别写 lambda。
- 局部变量：`var` 与 `final` 的选择在项目内保持一条规则。
- 能算出来的别存；别为了只读属性手写 getter/setter（用 `final` 字段）；简单成员可以考虑 `=>`。
- 除了重定向到命名构造器或避免遮蔽，不用 `this.`。
- 字段尽量在声明处初始化；能用初始化形参就用；构造器初始化列表够用时别上 `late`。
- 空构造器体写 `;` 不写 `{}`。
- **不用 `new`**；`const` 不要重复加。
- 异常：`catch` 要带 `on` 子句，别吞掉错误；`Error` 及其实现类型只用于程序性错误，也别显式捕获它们；重新抛出用 `rethrow`。
- 异步：优先 `async`/`await` 而不是裸 `Future`；没有实际作用的 `async` 别加；流变换优先高阶方法，尽量不用 `Completer`。

## 设计（Design）

- 术语前后一致，避免缩写；名字里最有描述性的名词放最后；代码尽量读起来像句子。
- 布尔属性/变量：非祈使动词短语，取「正向」名字（`isEnabled` 而非 `isDisabled`）；命名布尔参数时可省动词。
- 有副作用的函数/方法用祈使动词短语；返回值的用名词短语或非祈使动词短语。
- **函数名不要以 `get` 开头**；复制对象状态到新对象用 `to___()`；返回基于原对象的另一种表示用 `as___()`；别把参数说明塞进函数名。
- 类型参数沿用既有助记习惯（`T`、`E`、`K`、`V`）。
- 声明尽量私有；同一 library 里放多个类是可以的。
- 只有一个成员的抽象类、只有静态成员的类都别造；不要扩展没打算被继承的类（用 class modifier 控制）；不要实现没打算当接口的类。优先纯 mixin 而非 mixin class。
- 类支持的话让构造器 `const`；字段与顶层变量尽量 `final`。
- getter/setter 只用于概念上「访问/修改属性」的操作，且成对出现。
- 别用运行时类型判断伪造重载；别暴露没有初始化器的 public `late final` 字段；别返回可空的 `Future`/`Stream`/集合类型；别为了链式调用返回 `this`。
- 类型注解：无初始化器的变量要标类型；字段/顶层变量类型不显然要标；已初始化的局部变量别重复标；函数声明要标参数与返回类型；函数表达式按推断走，别标。
- 泛型调用按推断走：推断不出才写类型实参；别写不完整的泛型类型；推断失败时显式写 `dynamic` 而不是放任。
- 函数类型注解用内联签名优先于 typedef；别用旧式 typedef 语法。
- `dynamic` 只在确实要关掉静态检查时用。
- 不产生值的异步成员返回 `Future<void>`；别用 `FutureOr<T>` 当返回类型。
- 别用位置布尔参数，也别用在「可能省略前面参数」场景的位置可选参数；别用特殊「无参数」值表示可选。
- 范围参数用「闭起始、开结束」。
- 重写 `==` 必须同时重写 `hashCode`，且遵守等价关系的数学性质；可变类别自定义相等；`==` 的参数不要可空。

## 提交前自查

- `dart format` 跑过，`dart analyze` 无警告。
- 行宽 80，控制结构都有花括号。
- 导入三段顺序与字母序正确。
- 公开 API 有 `///` 文档，首句是单句摘要。
- 命名风格逐项对表，缩写按词大写。
