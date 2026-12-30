# Objective-C Style Guide

上游：<https://google.github.io/styleguide/objcguide.html>

## 原则

1. **为读者优化，不为写者**：可读性优先于少敲键。
2. **保持一致**：文件内、项目内一致优先于个人偏好。
3. **与 Apple SDK 一致**：Cocoa 惯例优先。
4. **规则要值得**：不为琐碎偏好立规。

## 硬指标

- 行宽 100 列（项目可选 80 与 C++ 对齐）。
- 缩进 2 空格，只用空格，禁 Tab；行尾不留空白。
- 扩展名：`.h`、`.m`、`.mm`（Objective-C++）、`.cc`（纯 C++）、`.c`。

## 文件与包含

- 文件名反映其中类实现的名字（含大小写）；分类文件名带被扩展的类名：`GTMNSString+Utils.h`、`NSTextView+GTMAutocomplete.h`。
- Objective-C / Objective-C++ 头用 `#import`；C / C++ 头用 `#include`。C/C++ 头自带 `#define` guard。
- include/import 顺序：对应头 → 操作系统头 → 语言库头 → 其他依赖分组；各组空一行，组内字母序；路径相对项目源码目录。

## 命名

- 描述性优先。避免非标准缩写、非标准首字母缩写。
- 名字里的缩写/首字母缩写全部大写（含词首）：`URL`、`ID`、`TIFF`、`EXIF`。
- 类名/协议名/分类名：首字母大写 + 混合大小写；跨应用共享的代码必须带前缀（≥3 个字符，避开 Apple 保留的两字母前缀），其他类建议也带。
- **分类命名**：分类名以项目前缀开头；分类里的方法名要在前缀后加下划线（`gtm_myCategoryMethodOnAString:`）防止撞名；类名与分类的左括号之间一个空格（写 `NSString (GTMParsing)`，文件名则是 `NSString+GTMParsing.h`）。
- C 函数与 typedef 名首字母大写、按周围代码的惯例用驼峰；非 static 函数必须带前缀（Objective-C 没有命名空间）。
- 存取器与它取的那个对象同名，**不加 `get` 前缀**（`-name` 而不是 `-getName`）。
- 变量名要能让人推出类型，但**不用匈牙利命名**标语法属性（`int`/指针这类）；实现文件里的全局/文件作用域变量（不是常量）应当极少，且带 `g` 前缀。
- 方法名按 Cocoa 惯例，读起来像句子；参数名要与方法名连读通顺。
- **布尔属性的取方法**名字以 `is` 开头，但**属性名不带 `is`**：写 `@property(nonatomic, getter=isGlorious) BOOL glorious;`。点号只用于属性名，不用于方法名——`object.glorious` 对，`object.isGlorious` 错（要用就写 `[object isGlorious]`）。
- 变量名小写开头混合大小写：

  | 种类 | 形式 | 例 |
  |---|---|---|
  | 局部变量 | 混合大小写 | `myLocalVariable` |
  | 实例变量 | 前导下划线 | `_usernameTextField` |
  | 文件/全局变量 | `g` 前缀 | `gGlobalCounter` |
  | 常量（全局/静态） | 混合大小写 + 前缀 | `GTLServiceErrorDomain` |

- 常量有外部链接时必须带前缀避免冲突（`ClassNameConstantName` 形式）；实现文件内的静态常量可用小写 `k` 前缀。为 Swift 互操作，枚举值名以 typedef 名开头（`DisplayTingeGreen`）。
- **包容性语言**：命名与注释都避免 `master`/`slave`、`blacklist`/`whitelist`、`redline` 一类词；除指代具体人外使用性别中立表达。

## 格式

- 方法声明：`-`/`+` 与返回类型之间一个空格；参数列表内除参数之间外不加多余空格。

```objc
- (void)doSomethingWithString:(NSString *)theString {
  ...
}
```

- 方法声明过长时每参数一行，除首行外至少缩进 4 空格；冒号对齐（若首行冒号对齐会让后续缩进不足 4 空格，则只对后续行对齐）。
- 指针 `*` 前空格可选，跟随所在文件风格。
- 方法调用与声明格式一致：要么全部参数一行，要么每参数一行、冒号对齐；不许「前几个挤一行、后面折行」的混搭。选择哪种跟文件里已有写法走。
- 函数调用尽量把参数塞进每行；续行可与开括号对齐或缩进 4 空格。参数含义不显然时，用有描述性的局部变量把调用拆短、减少嵌套。
- 首关键字比其它关键字短时，后续行至少缩进 4 空格并保持冒号对齐；带多个内联 block 的调用可以把参数名左对齐在 4 空格处。
- 条件与表达式：`if`/`while`/`for`/`switch` 后一个空格，比较运算符两侧空格；一元运算符与操作数之间不加空格；括号内侧不加空格。`if` 体即使一行也建议带大括号（`} else {` 与 `}` 同行）。
- 垂直空白克制：函数体大括号内侧不空行；函数之间、逻辑分组之间最多一到两个空行。

## 函数长度

保持小而聚焦。没有硬阈值，但超过约 40 行就该考虑能否拆分而不破坏结构。改老代码时顺手把过长的函数拆开是受欢迎的。

## 类型与声明

- 避免前向声明，直接 import 需要的头。
- 方法声明、局部变量就近声明。
- **ARC 下 `strong`/`weak` 对象指针自动初始化为 `nil`**，不必显式写；但 `__unsafe_unretained` 限定的对象指针、CoreFoundation 对象指针**不会**自动置零——拿不准就把所有 Objective-C 局部变量都初始化掉。
- **避免无符号整数**，只在需要匹配系统接口的类型时用（如与 `NSUInteger` 对齐）；做算术或倒计数到 0 时无符号会静默回绕，这是最经典的坑。flags/位掩码可以用无符号，但通常 `NS_OPTIONS`/`NS_ENUM` 更合适。
- 文件内的静态变量/常量不需要被外部引用时用 `static`（Objective-C++ 里放匿名命名空间）；**头文件里不许**声明带静态存储期的文件作用域变量/常量。
- 分类与协议名同类名规则：首字母大写、混合大小写分词；跨应用共享的类/协议/分类必须带前缀。
- **`CGFloat` 常量别再带 `f` 后缀**：现在都是 64 位运行时，`CGFloat` 是 `double`，写 `8.0` 即可。遗留项目为了局部一致可以继续用 `float` 字面量，但**不要在同一份代码里混用**。
- 头文件里的实例变量必须是 `@protected` 或 `@private`；实例变量应尽量声明在实现文件里或由 property 自动合成。
- 不用 `+new`，也不要在子类里覆写它；实例化用 `+alloc` 加 `-init`。
- 编译期不定的宏尽量 `#undef` 掉再走，别把宏的作用域拖长。

## 空值与泛型

- **可空性要标**：头文件用可空性注解说明接口怎么用、会返回什么。`NS_ASSUME_NONNULL_BEGIN`/`END` 区域与显式注解都行。
- 关键字优先用 `_Nullable`/`_Nonnull`，不用 `__nullable`/`__nonnull`；方法与属性上用上下文敏感的无下划线形式 `nonnull`、`nullable`：

```objc
/** The author of the book, if one exists. */
@property(nonatomic, readonly, copy, nullable) NSString *author;
```

- **容器要标元素类型**：每个 `NSArray`、`NSDictionary`、`NSSet` 引用都用轻量泛型标出元素类型（Xcode 7+）。类型太长就 `typedef` 保可读：

```objc
@property(nonatomic, copy) NSArray<Location *> *locations;
```

- **非空性不许假设**：标了 `nonnull` 不代表指针一定非空——编译器只检查一部分情形，不做保证。也不要故意违反声明的可空性语义。
- **BOOL 的坑**：某些 Apple 平台（Intel macOS、watchOS、32 位 iOS）上 `BOOL` 是 `signed char`，取值可能既不是 `YES`(1) 也不是 `NO`(0)。
  - 别拿 `BOOL` 直接跟 `YES` 比较，也别用比较运算符连接多个 `BOOL`。
  - **不要**把一般整数值（数组长度、指针值、位运算结果、`NS_OPTIONS` 掩码结果）强转成 `BOOL`——这类转换可能只看最后一个字节，得到意外的 `NO`。要转就用条件运算符产出明确的 `YES`/`NO`。
  - `BOOL`、`_Bool`、`bool` 之间可以安全互换；Objective-C 方法签名里用 `BOOL`。`&&`、`||`、`!` 的结果可以安全转成 `BOOL`，也不需要再做一次条件运算。
  - **布尔装箱字面量用 `@YES`/`@NO`**，别用 `@(YES)` 这类装箱表达式——装箱一般整数值同样有上面那些坑，产出的 `NSNumber` 可能既不等于 `@YES` 也不等于 `@NO`。要把整数值转成布尔字面量，用条件运算符产出 `@YES`/`@NO`；别把条件运算符塞进装箱表达式里（那还是装箱整数值）。
- **公开 API 要简**：用不上的方法别放头文件。Objective-C 没有真正的私有方法，任何消息都可能被发过来，进公开 API 的方法多了容易被误调，也容易不小心覆写父类的「私有」方法。

### nil 检查

**不要为了「防止给 nil 发消息」而写 nil 检查**：给 `nil` 发消息会稳定地返回 `nil`（指针）、0（整数与浮点）、全 0 的 struct、`{0, 0}` 的 `_Complex`。

```objc
if (dataSource) {  // 不要
  [dataSource moveItemAtIndex:1 toIndex:0];
}
[dataSource moveItemAtIndex:1 toIndex:0];  // 好
```

注意这只针对「消息接收者为 nil」；**参数**为 nil 时方法自己不一定处理得了。C/C++ 指针与 block 指针仍必须防 `nullptr`——运行时不管这个，解引用就崩。

## 类型尺寸注意事项

`long`、`NSInteger`、`NSUInteger`、`CGFloat` 在 32/64 位构建下大小不同。与系统接口匹配时该用它们；需要**精确尺寸**的 API（proto、文件格式、二进制协议）不能用：

```objc
int32_t scalar1 = proto.intValue;   // 对
int64_t scalar2 = proto.longValue;  // 对
NSInteger scalar2 = proto.longValue;  // 错：尺寸随平台变
```

文件和缓冲区大小常超 32 位，用 `int64_t`/`uint64_t` 一类定宽类型。

## nullptr 与语言扩展

- C/C++ 指针判空用 `nullptr` 而不是 `NULL`（Objective-C 对象指针与类指针除外）。编译器不支持 C23 时才退回 `NULL`。
- **非标准扩展默认不用**。`__attribute__` 是例外（Apple API 声明里大量使用）；二元条件运算符 `A ?: B` 也算获准。复合语句表达式（`({ ... })`）这类不许用。
- **`__typeof__` 允许**：类型信息对读者没帮助时可用，且优先 `__typeof__` 而不是 `typeof`（所有语言变体都支持）。
- **`__auto_type` 只允许用在局部变量、且类型是 block 或函数指针时**；已经有该类型的 typedef 时不要用类型推导。

## 注释

- 文件注释说明文件内容；声明注释用文档注释形式（`/** ... */`）。
- 实现注释讲为什么。
- 行尾注释与代码之间至少 2 空格：`[self doSomething];  // Two spaces before the comment.`
- 公开 API 的类、方法、常量都要有注释；枚举值逐个注释。
- 需要在注释里提到符号名以免歧义时，用反引号或竖线括起来（`` `count` ``），别用引号；Doxygen 注释里用 `@c`。
- 非显然或有坑的代码段要解释（尤其是重入、生命周期这类）。考虑过但放弃的实现方案也值得写一句。

## 所有权与内存

- 明确写出 `strong`/`weak`/`copy`/`assign` 语义，别依赖默认。
- 代理属性用 `weak`。
- 字符串、集合类属性用 `copy`。
- 容易可变的对象**传进来/传出去时都要拷贝**，别把可变对象当成不可变看待。`copy` 关键字只影响合成出来的 setter，对 getter 与直接访问 ivar 都无效——自定义访问器得自己实现同样的拷贝语义。
- **两类不用拷贝的例外**：① 所有权转移（典型是返回值）——函数里新建一个 `NSMutableArray` 直接 `return`，调用方按声明的不可变类型接住，多拷一次纯属浪费；只存在可变变体的类型（proto 消息就是）同理。② 传给某个方法、且调用期间不会改它时，不必为了匹配形参的不可变类型先拷一份——被调方要长期持有的话它自己该做防御性拷贝。
- 反过来，**getter 必须返回与它声明的不可变类型相符的东西**：内部存 `NSMutableArray` 而签名说 `NSArray` 时，要返回 `[_currentContent copy]`，否则调用方拿到的是随时会变的活对象。
- **避免 retain cycle**：delegate、target 指针该弱持有就弱持有；一旦确定不会再给对象发消息就立刻释放。block 不能弱引用，所以 block 只用于能明确解除的临时回调。
- **不要 `@throw` Objective-C 异常**：错误用 error 对象传递。第三方或系统调用抛的异常要准备好 `@catch`；`@try`/`@catch`/`@finally` 只在必须与外部代码配合时用。
- 避免在 `init` 与 `-dealloc` 里给 `self` 发消息（可能被子类覆写出问题）。
- **避免冗余的属性访问**：同一个属性值不会变又要用多次，就先取到局部变量；链式属性调用（`obj.a.b.c`）重复出现时同样先收进局部变量。每重复访问一次就多一次消息派发，ARC 下还要 retain/release 返回值，编译器删不掉——直接体现为变慢和二进制变大。

## Cocoa 惯例

- **指定初始化器要显式标出来**：优先用 `NS_DESIGNATED_INITIALIZER`，注解不可用时在注释里写清；除非有硬理由，一个类只留一个指定初始化器。子类定义新的指定初始化器时，**必须覆写父类的指定初始化器**——否则父类那些初始化器在子类里会变成便利初始化器，可能造出初始化不完整的对象。确实不该支持的继承初始化器就标 `NS_UNAVAILABLE`（但这只能劝退，不能完全阻止误用）。便利初始化器必须最终调到某个指定初始化器。
- `NSObject` 的覆写方法集中放在 `@implementation` 最前：`init...` 一组（含非 `NSObject` 覆写的 `init...`），随后 `description`、`isEqual:`、`hash` 这些；便利类工厂方法可以排在它们之前。
- 头文件里只暴露必要 API，能私有就放类扩展。
- **不要在 `init` 里把实例变量初始化成 `0` 或 `nil`**：新分配对象的实例变量本来就是零值，多写一遍纯冗余；ARC 下 `strong`/`weak` 指针同样自动初始化为 `nil`。
- `nil` 判断只针对 C 指针/block 指针，别给对象消息加保护。
- 系统框架用 umbrella header。
- `#import` 与 `#include` 严格区分（见上）。
- 少用宏定义常量，用 `static const` 或 `NS_ENUM`/`NS_OPTIONS`。
- 宏能不用就不用（`const` 变量、`enum`、C 函数通常都能替代），它会让你看到的代码与编译器看到的代码不一致。必须用时：名字唯一防冲突，名字全大写 `SHOUTY_SNAKE_CASE`，用完 `#undef` 限制作用范围。
- `@interface`、类扩展、`@implementation` 里没有实例变量时，**不要留空的一对花括号**。

## 提交前自查

- 行宽 100，缩进 2 空格。
- 缩写全大写，前缀齐备（类、协议、全局常量）。
- import 顺序正确，C 头用 `#include`，Objective-C 头用 `#import`。
- 没有为「给 nil 发消息」写的判空；C 指针与 block 指针仍防 `nullptr`。
- 没引入未经批准的语言扩展；`__typeof__`/`__auto_type` 用在了允许的场景。
- 头文件暴露面最小，实例变量 `@protected`/`@private`。
- 没有 `+new`、没有在 `init`/`dealloc` 里给自己发消息。
- 可空性标了，容器都有轻量泛型，`BOOL` 没有从一般整数值硬转，布尔装箱用的是 `@YES`/`@NO`。
- 可变变体的对象该拷的拷了（setter/init 与 getter 都符合声明的不可变契约），所有权转移与短期传参这两类例外没多拷。
- 指定初始化器标了 `NS_DESIGNATED_INITIALIZER` 并覆写了父类的那几个；`NSObject` 覆写方法在实现最前。
- 头文件里没有静态存储期的文件作用域变量。
- 方法调用/声明没有混搭的折行，函数不超过约 40 行。
- 没有 `@throw`；delegate 是 `weak`；不需要实例变量时没有空花括号。
- proto 等需要精确尺寸的地方用的是定宽类型，不是 `NSInteger`。
- 确实要违反本规范的行，行尾写了 `// NOLINT`（或上一行写 `// NOLINTNEXTLINE`）并说明原因。
