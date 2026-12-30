# JavaScript Style Guide

上游：<https://google.github.io/styleguide/jsguide.html>

## 硬指标

- 文件名全小写，可用 `_` 或 `-`，不加其他标点；扩展名 `.js`。
- 编码 UTF-8。
- 除行终止符外，源码里只允许 ASCII 水平空格（0x20）；字符串字面量里的其它空白要转义；禁 Tab 缩进。
- 有专用转义序列的字符（`\'`、`\"`、`\\`、`\b`、`\f`、`\n`、`\r`、`\t`、`\v`）就用它，别写 `\x0a`、`\u000a`、`\u{a}` 这类数字转义。**永不用八进制转义。**
- 其余非 ASCII 字符写原字符还是转义，只看哪种更好读；用转义时加注释说明（`// 'μs'`）。
- 行宽 80 列。例外：`goog.require`/`import`/`export from` 行、无法拆的长字符串、注释里的 URL。
- 缩进 +2 空格。
- **每条语句必须以分号结尾**，不依赖自动分号插入（ASI）。函数声明与类声明不加分号。
- 用 `clang-format`（社区已针对 JS 调好）。

## 文件结构

顺序固定，非空相邻段之间空一行：

1. license / copyright（JSDoc 形式，可选）
2. `@fileoverview` JSDoc（可选）
3. 模块声明：`goog.module` 或 ES module（`import` / `export`）
4. 实现

## 模块

- **同一文件只用一种模块系统**：要么 `goog.module`，要么 ES module，不混用。
- 模块名层级：一个模块的名字**不许**是另一个模块名的直接子级（`goog.module('parent')` 与 `goog.module('parent.child')` 不能共存）。
- `goog.module.declareLegacyNamespace()` 能把 `goog.module` 暴露成全局命名空间，但尽量别用。
- import 路径里 **`.js` 后缀不能省**；同一个文件不要重复 import（否则文件的总依赖看不清）；命名 import 保持原符号名，靠 `import * as` 或改导出名解决冲突，别随手 `as` 改名。
- **ES module 之间不要造循环依赖**（哪怕规范允许），`import` 与 `export` 都能成环。
- 想把 Closure 文件原地升级成 ES module 时用 `goog.declareModuleId('my.esm')`，参数末段用 lowerCamelCase，且只用于这个场景；它不创建全局符号。
- `goog.forwardDeclare` 是跨库破环的历史手段，构建工具支持很差，**新代码别用**。同库内破环优先 `goog.requireType`（它允许在命名空间定义前导入）。`forwardDeclare`/`require`/`requireType` 混成一个连续块，整体按字母序。
- `goog.module.get('module.name')` 只给还得靠全局名取导出的旧文件用；单叫它不会建立构建期依赖。
- `goog.module` 名与路径对应，不用 `goog.provide`、不用 `goog.require` 之外的旧机制。
- ES module 用 `import`/`export`，不用 `export default` 做「默认导出万能出口」；具名导出优先。
- `goog.require` 行不换行，超 80 列也不拆。
- `goog.require`/`goog.requireType` 构成一个**连续块，中间不空行**，紧跟在模块声明后（隔一个空行）；除这里之外全文件不许再出现。每条的返回值赋给一个 `const` 别名，或解构成若干别名——这是引用依赖的**唯一**方式，不许在代码或类型注释里写全限定命名空间。
- `goog.module`（可选的 `declareLegacyNamespace()` 之后）或 ES module 的 import 之后，可以调一次 `goog.setTestOnly()`。
- 局部别名用 `const`，保留原名最后一段。
- **导出**：符号直接挂在 `exports` 上，或先局部声明再统一导出；**只导出打算给外部用的**。模块内不导出的符号**不标** `@private`。不要给 `exports` 对象本身标 `@const`（编译器已经当它是常量）。
- **不用默认导出**（`exports = FancyClass`）：它没法平滑映射到 ES module 语义。
- `goog.scope` 已废弃，新文件一律不用（哪怕同目录还在用）。

## 格式

- 控制结构一律带大括号，即使只有一条语句。唯一例外：无 `else`、能完整放一行、加括号反而更啰嗦的 `if (cond) foo();`。
- 非空块 K&R：`{` 不换行，`{` 后换行，`}` 前换行。
- 一行一条语句，一行一个变量声明。
- 换行断在高语法层级；`.` 断在符号前；`,` 跟着前一个 token；`=>` 两侧不乱断。
- 数组、对象字面量多行时，最后一项带尾逗号。
- 空块可写 `{}`，但多块语句（`if/else`、`try/catch`）里不许。

```js
if (condition) {
  doSomething();
} else {
  doOther();
}

const values = [
  'first',
  'second',
];
```

- 括号：能消除歧义、让读者少背优先级表的地方就加**分组括号**（推荐做法，不能假设读者记得整张优先级表）。
- **调 `new` 必须写括号**：`new Foo()`，不写 `new Foo`。省括号会踩坑——`new Foo().Bar()` 与 `new Foo.Bar()` 是两回事。
- 空白与换行：行宽 80，超了必须折行（例外见上）；折行断在更高语法层级，`.` 断在符号前；逗号跟着前一个 token；语句末尾分号不放行首。续行至少 +4 空格，可参照「矩形规则」（折行后每一部分独占自己那个矩形框，不与别的部分交错）。
- 函数参数优先与函数名同一行；放不下再折行——尽量贴近 80 列，或一个参数一行；缩进 4 空格。与开括号对齐是允许但不鼓励的写法。
- **水平对齐不鼓励**：为对齐加空格可以，但既不要求也不要求维持；为对齐去改无关行更不行，那会污染版本历史、加重合并冲突。
- 垂直空白用来分组，别在块首块尾、或缩进已经把结构说清楚的地方加空行。
- 块注释与周围代码同缩进，`/* … */` 或 `//` 都行；多行 `/* … */` 的后续行 `*` 要与上一行 `*` 对齐。不要用星号画框，**实现注释不要用 JSDoc**（`/** … */` 留给 JSDoc）。JSDoc 折行时块标签续行缩进 4 空格，描述续行可对齐但与对齐相关的规则同上；`@desc` 与 `@fileoverview` 换行**不缩进**。
- 参数含义从值和函数名看不出、又不值得为此重构时，用参数名注释，写在值**前面**并带 `=`：

```js
someFunction(obviousParam, /* shouldRender= */ true, /* name= */ 'hello');
```

## 语言特性

- 变量：默认 `const`，必要时 `let`，**禁 `var`**。声明靠近首次使用处，尽量立即初始化。
- 局部变量一行一个：不许 `let a = 1, b = 2;`。
- 字符串：普通字面量用单引号；含单引号时可用模板字符串；多个字面量拼接优先模板字符串；普通字面量不许跨行。禁止用反斜杠续行（普通串与模板串都不行）——尾随空白会引出诡谲 bug。
- 相等：用 `===`/`!==`。唯一例外是同时判断 `null` 与 `undefined`：`if (x == null)`。
- 禁 `with`。
- 禁包装对象 `new String`/`new Boolean`/`new Number`。
- 禁用未标准化的 ECMAScript 特性（TC39 提案中的）、废弃特性、非标准方言扩展。
- 不许改内建对象原型；不许往全局对象加符号（第三方 API 强制要求时除外）。
- 数字字面量：只用 `0x`、`0o`、`0b` 前缀且小写；除紧跟 `x`/`o`/`b` 外，永不加前导 0。
- 类：`class` 声明不以分号结尾（含类表达式的语句仍要分号）；成员间不加逗号；构造器里少做实事。
- **老式构造函数**：ES6 `class` 优先。只有两类场景才退回 `goog.defineClass` 或传统原型写法——下游子类（含框架生成）一时改不过来，或框架要求 `super()` 之前就能拿到 `this`。这类代码其余规则照用（`let`/`const`、默认参数、rest、箭头函数都用上）；实例字段定义在调完父类构造器之后，方法挂 `prototype`，原型层级用 Closure 的 `goog.inherits` 搭（手写层级比看起来难得多）。
- 函数：嵌套函数优先箭头函数（能词法捕获 `this`，替代 `f.bind(this)`、`goog.bind(f, this)`、`const self = this`）。嵌套函数要名字时赋给局部 `const`。
- 单参数且非解构的箭头函数括号可省；**建议始终写括号**——将来加参数忘了补括号会产生「能解析但行为不对」的代码。
- 可选参数用 `=` 给默认值：`=` 两侧带空格、名字不加 `opt_` 前缀、必须排在必填参数之后、初始化器不许有可观察副作用（返回 `{}`/`[]` 是安全的，因为每次调用都重新求值），**即使默认值就是 `undefined` 也要写出来**。接口与抽象方法**不写**默认值。
- 用 rest 参数（`...args`）而不是 `arguments`，`...` 与名字之间不空格；rest 必须是最后一个参数，别叫 `var_args`；**永远别把局部变量或参数命名为 `arguments`**（遮蔽内建名）。展开调用用 `...`，别用 `Function.prototype.apply`。
- 泛型函数在 JSDoc 里用 `@template TYPE` 声明。
- `this` 只在类方法、显式声明了 `this` 类型的函数、或用得到 `this` 的箭头函数里出现；不要拿 `this` 指全局对象、`eval` 上下文、事件 target。

### 类细则

- 构造器可选；子类构造器必须先 `super()` 再碰 `this`。接口的非方法属性在构造器里声明。
- **对象的所有字段（非方法属性）都在构造器里定义**，别在嵌套作用域或 `prototype` 上定义。字段加分可见性注解（`@private`/`@protected`/`@package`），不再重赋值的加 `@const`（不要求深度不可变）。`@private` 字段名可带尾下划线。
- 构造器结束之后不要再给实例增删属性（会破坏 VM 优化）；确实要后置初始化的字段，在构造器里显式赋 `undefined`。
- 计算属性名在类里只允许 symbol（如 `[Symbol.iterator]`，逻辑可迭代的类都该有）；dict 风格的计算/引号键不许用。其它内建 symbol（`Symbol.isConcatSpreadable` 之类）别用，编译产物不会 polyfill。
- **不用 getter/setter**：行为容易意外、编译器支持也有限，改成普通方法。唯一例外是数据绑定框架（Angular、Polymer）或改不了的外部 API——此时只能用 `get`/`set` 简写或 `Object.defineProperties`（**不用** `Object.defineProperty`，它干扰属性重命名），且 getter **不许**改可观察状态。
- `toString` 可以覆写，但必须总能成功、无可见副作用；尤其别在 `toString` 里调别的可能抛错的方法（可能死循环）。
- 接口用 `@interface` 或 `@record` 标注；接口上所有方法都非静态、方法体是空块；字段只在构造器里以未初始化成员形式声明。
- 抽象类/方法用 `@abstract` 标注，不用 `goog.abstractMethod`。
- **不要造只有静态方法/属性的容器类**来当命名空间，直接导出各个常量与函数。
- **不要依赖静态方法的动态分派**：静态方法只在定义它的基类上直接调用；别在可能持有构造器或子类构造器的变量上调（真这么做必须给方法标 `@nocollapse`），也别在没定义该方法的子类上直接调。静态方法里**不要访问 `this`**。私有静态方法尽量换成模块内函数。
- **不要在模块局部名字下挂嵌套类型**（class / typedef / enum / interface 都不行）。
- `new Foo` 必须带括号（见「格式」）。

### 异常与控制流

- 异常该用就用。**只抛 `Error` 或其子类**，绝不抛字符串或普通对象；构造一律 `new Error(...)`。`Promise.reject(x)` 等价于 `throw x`，同样适用。自定义异常在原生 `Error` 不够用时定义。优先抛异常，而不是传错误容器引用、或返回带 `error` 属性的对象。
- **空 catch 块几乎总是错的**。确实什么都不做时必须写注释说明为什么；也别指望「先 `shouldFail()` 再 catch」这种断言写法——它会把 `fail()` 自己抛的错也接住，用 `assertThrows()`。
- `for` 三种循环都能用，但优先 `for`-`of`。**`for`-`in` 只用于 dict 风格对象**，绝不能拿来遍历数组（拿到的是字符串下标）；用它时用 `Object.prototype.hasOwnProperty` 排除原型上的属性，能用 `for`-`of` 配 `Object.keys` 就别用 `for`-`in`。
- `switch` 每个分组要么以 `break`/`return`/抛异常收尾，要么写注释说明会贯穿（`// fall through` 就够），最后一组不用写。**`default` 必须有**（可以为空）且放在最后。
- 动态代码求值（`eval`、`new Function`）禁用（代码加载器除外）；不能依赖自动分号插入；不用非标准方言扩展；包装对象（`new String`/`new Boolean`/`new Number`）禁用；**调构造器不许省括号**（`new Foo()` 而不是 `new Foo`）；不许改内建对象及其原型，也不许往全局对象加符号（第三方 API 强制要求时除外）。

### 数组字面量

- 最后一个元素与 `]` 之间有换行时**加尾逗号**。
- 生成器：`*` 贴着 `function` 关键字，与函数名之间一个空格（`function* gen1()`）；委托 yield 时 `*` 贴着 `yield`（`yield* iter`）。生成器按需使用。
- **不用变参 `Array` 构造器**（`new Array(x1, x2, x3)`）：参数个数一变行为就变（`new Array(x1)` 是长度不是元素）。用字面量 `[x1, x2]`。确实要预分配长度时 `new Array(length)` 可以。
- 数组上不定义也不使用非数字属性（`length` 除外），需要键值用 `Map`/`Object`。
- 数组字面量里用展开语法摊开另一个可迭代对象，**别写 `Array.prototype.slice.call(foo)` 这类笨办法**；`...` 后不留空格。
- 解构：`const [a, b, , ...rest] = f();`，不用的元素直接空过去；`...` 与变量名之间不空格。作为函数参数解构时，可选参数要写成 `[] = []` 并在左侧给默认值。

### 对象字面量

- 最后一个属性与 `}` 之间有换行时**加尾逗号**。
- **不用 `Object` 构造器**，用 `{}`。
- **一个对象字面量里不要混用引号键与非引号键**：要么当 struct（不带引号、带符号键），要么当 dict（带引号、计算键）。连 `o.hasOwnProperty('maxWidth')` 这种也算混用（编译器无法重命名字符串字面量），改写成 `o.maxWidth != null`。
- 计算属性名 `{[key + foo()]: 42}` 属于 dict 风格；`[Symbol.iterator]` 属例外。枚举值可以做计算键，但不要与非枚举键混在一个字面量里。
- 方法是函数时用方法简写 `{method() { ... }}`。
- **对象解构可当参数用**，但只允许「一层、不带引号的简写属性」：更深的嵌套与计算属性不许出现在参数解构里。默认值写在左侧（`{str = 'some default'} = {}`，而不是 `{str} = {str: '...'}`）；解构参数整体可选时必须默认 `{}`。
- 多返回值优先用对象解构而不是数组解构——它能给每个元素命名，也能各自标类型。
- 枚举用 `@enum` 标注的对象字面量定义，且必须模块局部或直接挂在 `exports` 上，**不许嵌套在类型或对象里**。定义后不许再加属性，值必须是字符串字面量或数字字面量（**字符串枚举的值必须是静态初始化的**：拼接、模板替换、函数调用、引用变量都不行）。值复杂时改用普通 const 对象。

## 命名

| 对象 | 规则 | 例 |
|---|---|---|
| 包 / 命名空间 | lowerCamelCase | `my.exampleCode.deepSpace` |
| 类 / 接口 / typedef | UpperCamelCase（名词） | `ImmutableView` |
| 方法 | lowerCamelCase（动词）；私有方法可带尾下划线 | `sendMessage`、`stop_` |
| 取值/设值方法（可选） | `getFoo` / `isFoo` / `hasFoo` / `setFoo(value)` | `isVisible()` |
| 枚举名 / 成员 | UpperCamelCase / CONSTANT_CASE | `Color` / `RED` |
| 常量（深度不可变） | CONSTANT_CASE | `NUMBER` |
| 非恒定字段 | lowerCamelCase（私有可带尾下划线） | `computedValues` |
| 参数 / 局部变量 | lowerCamelCase | `errorCount` |
| 模板参数 | 全大写短名 | `TYPE` |

- 只用 ASCII 字母数字，少数场景下划线；`$` 仅在框架（如 Angular）要求时。
- 不用无意义缩写（`n`）、歧义缩写（`nErr`、`pcReader`）、删字母缩写（`cstmrId`）、匈牙利命名（`kSecondsPerDay`）。
- 10 行以内作用域的变量（含非导出 API 的参数）可以用单字母名。
- 别把类型写进名字（`opt_` 前缀、`I` 前缀接口、私有成员前后下划线）；名字只需表达语义。
- 驼峰转换规则同 Java：转 ASCII、拆词、全部小写、按需大写首字母；`XML HTTP request` → `xmlHttpRequest`，`new customer ID` → `newCustomerId`。

## JSDoc

- 顶层导出、类、枚举、公共方法都要有 JSDoc；简单内部函数可省。
- 方法/具名函数的**参数与返回类型必须写**，即使是签名完全相同的 `@override`；必要时写 `this` 的类型。函数里没有任何非空 `return` 时可以省返回类型。描述（不含类型）在方法签名与其它 JSDoc 已经说清时可以省。
- 方法描述以**动词短语**开头讲它做什么，用第三人称（隐含「This method …」），不用祈使句。
- 覆写父类方法必须带 `@override`，且所有 `@param`/`@return` 都要显式写出（哪怕类型没变）——为了和 TS 对齐。
- 只需要标类型、不需要描述时，可以用函数签名里的行内 JSDoc：`function /** string */ foo(/** number */ arg) {...}`。需要描述或标签时就用方法上方一整块 JSDoc（有返回值的方法必须有 `@return`）。行内形式里不许写描述或 `@return`。
- 匿名函数一般可以不注解；类型推断不够或显式注解更可读时再标 `@param`/`@return`。
- 属性必须标类型；私有属性的描述在名字与类型够清楚时可省。公开导出的常量按属性同样处理。
- 标签顺序：描述 → `@param` → `@return` → `@throws`；`@template` 在前。
- 模板化类型的子类必须显式写 `@extends` 指定模板参数，哪怕只是原样传递（`/** @extends {Base<T>} */`）。
- 模板参数名用全大写短名（`TYPE`、`THIS`）；`@template THIS` 用来标注返回 `this` 类型的链式 API。
- 文档注解只接受这一组：`@author`（`username@google.com (First Last)` 形式）、`@bug`、`@code`/`{@code ...}`、`@desc`、`@link`/`{@link ...}`、`@see`、`@supported`、`@owner`、`@throws`、`@deprecated`、`@param`、`@return`、`@template`、`@override`、`@extends`、`@implements`、`@interface`、`@record`、`@enum`、`@const`、`@typedef`、`@private`/`@package`/`@protected`、`@nocollapse`、`@suppress`。框架专用注解只用框架要求的（`@polymerBehavior`、`@ngInject` 等）。
- JSDoc（`/** ... */`）讲机器可读的类型与契约；普通注释（`//`、`/* ... */`）讲实现。别把 `@param` 写进普通注释，也别把实现细节写进 JSDoc。
- 类型注解用 `{...}`，可空类型写 `{?Foo}`，非空 `{!Foo}`；修饰符放类型**前面**。
  - 原始类型（`string`、`number`、`boolean`、`symbol`、`undefined`、`null`）与字面量类型默认非空，要可空才加 `?`，**别写多余的 `!`**。
  - 引用类型（一般是 UpperCamelCase 的类/枚举/record/typedef）可能可空也可能不可空，**必须显式写 `?` 或 `!`**，否则读的人无从判断。
- **模板参数一律写全**：`!Object<string, !User>` 而不是 `!Object`，`!Promise<!Response>` 而不是 `!Promise`。只有把 `Object` 当类型层级（不是当 map）用时才不写。
- 函数类型表达式（`function(string): string`）只在 `@typedef`/`@param`/`@return` 里、或「函数类型的变量/属性还没被函数定义初始化」时用；有函数定义的地方一律用 `@param`/`@return` 或行内注解。用函数类型表达式时**返回类型必须显式写**（不写默认是 unknown，几乎总不是你想要的）。
- 类型注解里：逗号与冒号后一个空格或换行，别的一律不加空白（`{number|string}`、`{{foo: number, bar: number}}`，不写 `{number | string}`）。
- 多行时每行带 `*` 对齐；不写空 `@param`。
- 可见性注解 `@private`、`@package`、`@protected` 写在 `@fileoverview` 块里或某个导出符号/属性上；**局部变量不标可见性**（函数内和模块顶层都不标）。`@private` 的名字可以带尾下划线。

## 政策

- **规范没定的事跟着同文件已有代码走**；还定不下就仿同目录其它文件。
- **新文件一律用本规范**，不管同包其它文件是什么风格。
- 往非规范文件里加代码时，建议先把这个文件格式化过来（前提是不影响别人的在途改动）。
- 编译警告要处理，别放着。
- 废弃项用 `@deprecated` 标注，且必须写清调用点该怎么改。
- 构建生成的代码不要求符合本规范，但**手写代码会引用到的**生成标识符必须符合命名要求——这类标识符允许带下划线以避开冲突。
- 团队/项目可以加自己的规则，但**不能**因此拦住别人的清理改动（清理时不必遵守项目额外加的规则）。别加一堆没用的规则。
- **编译器警告**：项目应尽量开 `--warning_level=VERBOSE`。看到警告先确认自己真的读懂了它在说什么，再依次尝试：修掉它 / 压制它 / 留着并说明理由（最后一种是下策，通常说明代码有更深的问题）。
- **老平台例外**：现代 ECMAScript 语法不可用时（要支持老浏览器等），允许 `var`、允许用 `arguments`、允许不写默认值的可选参数；条件是新代码仍然优先现代语法，且这类例外只在确实无法避免时使用。用 `var` 时有两个额外要求：声明放得离首次使用尽量近（但别放进块里却在外层用），该用 `const` 的地方改标 `@const`。
- **别在块里写函数声明**（`if (...) { function f() {} }`）：ES5 及之前这是未定义行为，各实现历史上不一致；老平台写 `var f = function() {...}`，现代代码用块作用域的 `let`/`const`。
- 工具链：`clang-format` 负责格式（它的输出一定合规，但**不是强制**——作者可以改，评审也可以要求改），Closure Compiler 负责类型检查与 conformance 检查。

## 提交前自查

- clang-format 过一遍。
- 每条语句带分号（函数/类声明除外），没有 `new Foo` 这种省括号写法。
- 没有 `var`、没有 `==`（`== null` 除外）、没有 `with`、没有 `eval`。
- 控制结构都有大括号，行宽 80。
- 模块系统单一，`goog.require` 行没拆。
- 命名对表，尤其常量 CONSTANT_CASE 与类 UpperCamelCase。
- 多行数组/对象字面量都有尾逗号；没有 `new Array(...)`/`new Object()`；一个对象里没混用引号键。
- 模板化子类标了 `@extends`；静态方法没在子类/动态实例上调用、没访问 `this`；JSDoc 里只用了白名单注解集。
- 数字字面量没有多余前导零（`0x`/`0o`/`0b` 紧跟者除外）；生成器的 `*` 贴着 `function`/`yield`。
- 只抛 `Error`，空 catch 有注释；`switch` 有 `default`、贯穿处有注释；没拿 `for`-`in` 遍历数组。
- 方法 JSDoc 写了参数与返回类型（含 `@override`），覆写带 `@override`；引用类型显式标 `?`/`!`，模板参数写全；函数类型表达式也写了返回类型。
- 类里没有 getter/setter，没有静态容器类，没有嵌套命名空间；字段都定义在构造器里并带可见性注解。
- 没有用 `arguments`、没有 `opt_` 前缀、没有 `var_args`、没有 `Function.prototype.apply`。
- 模块名不互相嵌套，import 带 `.js` 后缀、没重复、没造循环依赖，没用 `goog.forwardDeclare` 写新代码。
- 没有 `eval`/`new Function`、没有包装对象、`new Foo()` 都带括号、没改内建原型。
- 函数参数折行缩进 4 空格、没做水平对齐；JSDoc 块标签续行缩进 4 空格，`@desc`/`@fileoverview` 换行不缩进。
- 老平台代码里 `var` 声明贴近首次使用、常量标了 `@const`，块内没有函数声明。
