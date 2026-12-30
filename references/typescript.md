# TypeScript Style Guide

上游：<https://google.github.io/styleguide/tsguide.html>

> TypeScript 规范本身**不定格式**：缩进、换行、行宽、空白规则、转义序列（只用 `\n`/`\t`/`\u{...}` 一类，别用八进制或 `\x0a` 这种数字转义）都沿用
> [JavaScript 规范](javascript.md)与 `clang-format` 的 Google 配置（80 列、2 空格）。本文件只写 TS 特有的部分。

## 文件结构

顺序固定，相邻段之间空一行：

1. copyright（写上就是 JSDoc 形式）
2. `@fileoverview` JSDoc
3. imports
4. exports
5. 实现

- 需要 license / copyright 时，写在文件顶部的 JSDoc 里。
- `@fileoverview` 可写可不写；写了就用来说明文件内容、用途或依赖信息。**折行不缩进。**

## Import / Export

- 用 ES module，不用 `namespace`（`namespace` 一律禁；只有为对接外部第三方代码才允许，且禁止用 `require` 写 `import x = require('...')`）。跨文件引用一律走 `import {foo} from 'bar'`。
- 四种 import 形态各有用途：

  | 形态 | 写法 | 用途 |
  |---|---|---|
  | module（命名空间） | `import * as foo from '...'` | TS 内部模块引用 |
  | named（解构式） | `import {SomeThing} from '...'` | 常规首选 |
  | default | `import SomeThing from '...'` | 仅用于强制要求默认导出的外部代码 |
  | side-effect | `import '...'` | 仅用于带加载副作用的库（自定义元素、测试框架） |

- import 路径必须是路径形式：相对路径（`./foo`、`../parent/file`）或以基础目录为根的路径（`root/path/to/file`）。
  同一（逻辑）项目内的引用**优先相对路径**，这样项目整体搬家不必改 import；同时尽量少用 `../../../` 这种多级回溯。
- namespace import 与 named import 都可以用：
  - 常用符号、名字清晰的符号（`describe`、`it`）用 named import，必要时 `as` 改名；
  - 从大 API 里用很多不同符号时用 namespace import。注意 `import * as foo` 不等于别处的通配导入——它只是给模块的所有导出起个名字，适合 `Model`、`Controller` 这类常见名。
  - 反例：为了命名空间硬把 `Item`、`Header`、`Row` 都 `as TableviewXxx`，不如 `import * as tableview from './tableview'`。
- Apps JSPB 的 proto **必须**用 named import（哪怕 import 行很长），便于构建系统做细粒度依赖与死代码消除。
- 名字冲突优先用 namespace import 或直接改导出名；必要时才 `import {A as B}`：避开冲突、符号名是生成的、或原名不自明（`from` 改成 `observableFrom`）。
- type-only 导入用 `import type` / `export type`，避免运行时残留。
- 导出统一放在 import 之后，单独成段。
- 不用 `export default` 当万能出口；具名导出便于重构与 tree-shaking。

## 类型系统

- **慎用 `any`**：它同时是所有类型的父与子，会掩盖真实错误。替代方案依次是：更具体的类型/接口、`unknown` + 收窄、显式抑制 lint 并注释理由。
- 局部能推断就让 TS 推断，别写冗余注解：`const x = 15;` 不要 `let count: number = 0;`。
- 但导出符号在 `isolatedDeclarations` 下需要显式类型时，写清楚。
- 返回类型注解由作者定：复杂返回类型建议写上；项目可以约定一律要。
- `undefined` 与 `null` 没有统一偏好，跟随上下文（`Map.get` 是 `undefined`，DOM/Google API 常是 `null`）。
- **类型别名里不许带 `|null` / `|undefined`**：可空性加在真正使用的位置，把 null 处理在它产生的地方附近。
- 用结构化类型，且**在声明处显式写类型**：`const foo: Foo = {...}` 而不是让 TS 从字面量推断——推断出来的类型会把多写的字段也算进去，报错点会飘到调用处而不是声明处。
- **对象形状用 `interface` 定义，别用类型别名写对象字面量类型**（`type User = { firstName: string }` 违规）。TS 团队的意见是「能被 interface 建模的就用 interface」——两者几乎等价，选一个以免风格分裂，而且 interface 的显示与性能更好。类型别名仍用于联合、元组、原始类型别名这些 interface 表达不了的东西。
- 定义对象形状也**别用 class**：`interface Foo` 能表达的结构就用 interface，class 会把运行时实现一起带进来。
- 接口名要表达「为什么存在这个接口」（`TodoItemStorage` 而非 `ITodoItem`）。
- 包装类型 `String`/`Boolean`/`Number` 不是 `string`/`boolean`/`number`，一律用小写形式，且不许 `new`。`Object` 语义最松，别用。
- 不要设计「只有返回类型泛型」的 API；已有这种 API 时，调用点必须显式写出泛型参数。
- 不用 `const enum`，用普通 `enum`（const enum 对 JS 使用者不可见）。

### 容器与索引类型

- 简单类型（纯字母数字加点）的数组用语法糖 `T[]` / `readonly T[]`；多维非只读简单类型也用糖（`T[][]`）。**复杂类型（联合、对象字面量）才用 `Array<T>` / `ReadonlyArray<T>`**，反过来写 `{n: number}[]`、`(string|number)[]` 反而更难读。规则逐层适用：`InjectionToken<string[]>` 里那层仍用糖。
- 索引签名 `{[key: string]: T}` 只用于当 map 用的对象，且**键名要有意义**（`{[userName: string]: number}` 而不是 `{[key: string]: number}`——键名只是文档，但要能读）。能用 `Map`/`Set` 就优先它们。键集合固定时用 `Record<Keys, V>`。
- 想造 Pair 类型时用元组 `[string, string]` 而不是 `{first, second}`；但能命名属性时命名更清晰（内联对象字面量类型 `{host: string, port: number}` 也行）。元组不适宜时别硬塞。
- **不要用 `{}` 类型**：它表示「除 `null`/`undefined` 外的一切」，几乎不表达意图。按场景换 `unknown`（不透明值）、`Record<string, T>`（当字典）或 `object`（只排除原始类型）。

### 类型断言

- **`x as Foo` 与 `y!` 都是不安全的**：它们只让编译器闭嘴，不产生任何运行时检查。没有明显理由就不要用；能用运行时检查就用运行时检查（`if (x instanceof Foo)`、`if (y)`）。确实因为局部约定而安全时，写注释说明为什么安全。
- 断言**必须用 `as` 语法**，不用尖括号（`(<Foo>z).length` 违规）——`as` 强制你在访问成员时加括号。
- 断言只让编译器闭嘴，不插任何运行时检查。能做运行时检查就做（`if (x instanceof Foo)`、`if (y)`）；确实靠局部约定安全时，写一句注释说清「为什么这里安全」（明显时可不写，如生成的 proto 字段必定存在）。
- 需要「两边类型不重叠」的断言时用双重断言，且中间类型用 `unknown`（不是 `any`、不是 `{}`）：`(x as unknown as Foo).fooMethod()`。
- 给对象字面量定性时**用类型注解 `: Foo` 而不是 `as Foo`**——`as` 会放过拼错的字段名，注解能抓住重构后的不一致。
- **不许在类型注解里用 `import()` 函数**（`import('./foo').Foo` 这类写法），用顶层 `import type` 引入。

### 映射类型与条件类型

`Record`、`Partial`、`Pick<T, Keys>` 这类映射/条件类型能少写重复，但代价明确：读者要在脑子里求值类型表达式；求值模型与推断结合时并不总被良好定义，可能随 TS 版本变；IDE 的 find references 找不到 `Pick<T, Keys>` 里的属性。所以：**永远用能表达意图的最简类型构造**，一点点重复通常比复杂类型表达式便宜。像「从 `User` 里挑两个字段」这种，直接写个 `interface` 让 `User` 去 `extends` 它，比 `Pick<User, ...>` 好读。

## 语言特性

- 数组：不用 `Array()` 构造器（带不带 `new` 都不行）——`new Array(2)` 是长度、`new Array(2, 3)` 是元素，行为矛盾。用字面量 `[2]`/`[2, 3]`，要定长用 `Array.from({length: 5}).fill(0)` 或 `c.length = 2`。
- 数组上不许定义或使用非数字属性（`length` 除外），要挂键值就用 `Map`/`Object`。
- 数组解构可以用（左侧写数组字面量），末尾可带一个 rest 元素（`...` 与变量名之间不留空格）；用不到的中间元素就留空位省略（`let [, b,, d] = someArray`）。
- 类：类声明**不以分号结尾**（`class Foo {}` 后面不加 `;`）；但含类**表达式**的语句要加（`export const Baz = class extends Bar {};`）。类声明大括号内侧有没有空行都行，但一个类里要一致。
- 具名函数用函数声明，不要写 `const foo = () => ...`（函数章节有细节）。
- 装饰器：**不要自己定义装饰器**，只用框架给的（Angular `@Component`、Polymer `@property`）。装饰器必须紧贴被装饰的符号，中间不能有空行；文档注释写在装饰器**前面**。
- 字符串：普通字面量用单引号（含单引号时可用双引号）；**禁止用反斜杠续行**（普通串与模板串都不行）；多行用模板字符串。
- 数字字面量：十进制、十六进制、八进制、二进制都行；进制前缀**精确写 `0x`、`0o`、`0b`** 且小写；除紧跟 `x`/`o`/`b` 外**永不加前导零**。

## 语言特性红线

- **必须写分号**，不依赖 ASI。
- 变量：默认 `const`，必要时 `let`，禁 `var`；一行一个声明；声明先于使用。
- 生产代码不许留 `debugger`。
- 禁 `with`。
- 禁 `eval` 与 `new Function(...)`（代码加载器除外）。
- 禁用未标准化的 ECMAScript / Web 平台特性、废弃 API、非标准方言扩展。
- 不许改内建对象及其原型；不许往全局对象加符号（第三方 API 强制除外）。
- **禁 `@ts-ignore`、`@ts-expect-error`、`@ts-nocheck`**（单测里 `@ts-expect-error` 也尽量别用）。类型错误往往指向更深的问题。
- 控制流语句必须有花括号块，即使只有一条语句。
- **不要用 `#private` 字段**（`#ident`）：降级到 ES2015 时产物体积与性能都明显回退，且用静态类型检查就能达到同样的可见性目的；用 `private`。
- **构造器调用必须带括号**：写 `new Foo()` 而不是 `new Foo`——`new Foo().Bar()` 与 `new Foo.Bar()` 是两回事，省括号容易埋坑。
- 不必写空构造器，也不必写只做 `super(...)` 转发的构造器（ES2015 有默认构造器）；但**带参数属性、可见性修饰符或参数装饰器**的构造器即使体是空的也不能省。构造器上下各空一行。
- **字段初始化器**：成员初始化不依赖构造器参数或参数属性时，就在声明处初始化——常常因此能整个删掉构造器。**别在字段初始化器里引用参数属性**（这是 TS 特有的 transpile 副作用，将来会变成编译错误）。构造器结束之后不要再给实例增删属性（会破坏 VM 对 class shape 的优化）；可能稍后填的可选字段在构造器里显式赋 `undefined`。
- **访问器（getter/setter）可以用**（这点与 [JavaScript 规范](javascript.md)不同——那边默认禁用访问器），但 getter 必须是纯函数——结果稳定、无副作用，**不许改可观察状态**。用访问器把内部实现藏起来时，被藏属性名可加 `internal`/`wrapped` 一类整词前后缀；至少要有一个访问器不是「直通」，纯直通的访问器没有存在意义——直接把属性公开（或改成 `readonly`）。**不许用 `Object.defineProperty` 定义访问器**（会干扰属性重命名）。
- 类的计算属性只允许 symbol（如 `[Symbol.iterator]`，逻辑可迭代的类都该有）；dict 风格（引号或非 symbol 的计算键）不许用。
- `toString()` 可以覆写，但必须总能成功且无可见副作用——特别小心在 `toString()` 里调其它可能抛错的方法（可能死循环）。
- 需要被类外部（含模板、别的文件）读的属性**不许**标 `private`，按情况用 `public` 或 `protected`；例外是只被 Angular 模板使用的组件属性。
- 静态方法：**私有静态方法尽量换成模块内函数**；**不要依赖静态方法的动态分派**（别在可能持有构造器或子类构造器的变量上调静态方法，也别在未定义该方法的子类上直接调），这妨碍编译优化；静态方法里**不要访问 `this`**。
- 不许用 `obj['foo']` 绕开属性可见性。
- 只在构造器里用一次的成员变量不要提升成字段，留在构造器作用域里；只在构造器里用的服务也别留成参数属性。
- 需要被外部读的属性标 `readonly`（不必深度不可变）。
- `public` 修饰符**默认不写**（TS 符号默认就是 public）；唯一例外是非 readonly 的公开参数属性。
- 类方法声明之间不用分号；方法之间空一行；类的花括号内侧要不要空行随你，但一个类里要一致。
- 不用 `prototype` 直接操作；不给类造静态容器（`class Container { static FOO = 1; }`）——直接导出常量与函数。
- **不用函数表达式**（`function() {}`），用箭头函数；只有当代码真的要动态重绑定 `this`（本身也不鼓励），或是生成器（没有箭头语法）时例外。
- 具名函数用函数声明（`function foo()`），不要 `const foo = () => ...`；需要显式类型注解时可以用箭头函数赋给带函数类型的常量。嵌套函数在方法体里优先箭头函数（能拿到外层 `this`）。
- 箭头函数**只有在返回值真被用到时才用简洁体**；返回值不用时用块体（保证返回类型是 `void`，避免副作用泄漏），或写 `void expr`。
- 类里**不要**用箭头函数当属性——调用方要知道 `this` 已绑定，读起来像忘了 bind。要传回调就写 `() => this.method()`，别把 `this.method` 的引用传出去。
- 事件处理器：不需卸载时可以用匿名箭头函数；需要卸载时用箭头函数属性（自动捕获 `this` 且引用稳定），**不要**在注册处写 `this.listener.bind(this)`（每次都产生新引用，卸不掉）。
- 要调用实例方法时始终用箭头函数把调用包起来（`const handler = (x) => { this.listener(x); };`），**不要**把方法引用直接取出或传出（`const handler = this.listener; handler(x);` 会丢 `this`）。
- 默认参数（parameter initializer）不许有可观察副作用，也不许暴露共享可变状态（别用全局计数器、别用类字段当默认值）；可选参数超过两三个且没有自然顺序时，改用解构构造可读 API。
- 用 rest 参数而不是 `arguments`，且**永远别把变量或参数命名为 `arguments`**；展开传参用 `...`，别用 `Function.prototype.apply`。
- **遍历容器优先 `for (... of arr)`**；需要下标时用普通 `for` 或 `arr.entries()`。`for`-`in` 只能用在 dict 风格对象上（遍历数组拿到的是字符串下标），且要配 `hasOwnProperty` 过滤；能用 `Object.keys/values/entries` 配 `for`-`of` 就别用 `for`-`in`。
- `switch` 每个分组必须 `break`/`return`/抛异常收尾，**非空分组不许贯穿**（空分组可以并列）；`default` **必须有**且放最后（可以为空）。
- 相等用 `===`/`!==`；唯一例外是同时判断 `null` 与 `undefined`（`foo == null`）。
- **`try` 块只圈住真正可能抛的那几行**，别把整段逻辑包进去。
- 异常：**只抛 `Error` 或其子类**（否则拿不到栈；`Promise.reject` 与 `AbortSignal.abort` 同理），构造一律 `new Error(...)`。catch 到的值按 `Error` 处理，不要为「可能是字符串」写防御代码——除非调用方确实违反规则，那就注释说明来源。空 `catch` 必须写注释说明，断言场景用 `assertThrows()`。
- `new Error(msg, {cause: e})` 的 `cause` **必须是 Error 子类**，用来串错误链；别把状态值塞进 `cause`，也别把 Error 直接当第二个参数传（TS 允许但几乎总是 bug）。
- 括号：能消除歧义、让读者少背优先级表的地方加分组括号；`if`/`while` 后的顶层表达式不加多余括号（与 JS 一致）。
- 包装类型 `String`/`Boolean`/`Number` 不许 `new`（`new Boolean(false)` 求值为 `true`），只作为类型时也不该用它们，用小写基元类型。

### 类型转换

- 转字符串/布尔可以用 `String()`、`Boolean()`、模板字符串或 `!!`（注意是函数，不加 `new`）；转数字用 `Number()`。
- **枚举值不许用 `Boolean()`/`!!` 转布尔**，必须显式比较：`level !== SupportLevel.NONE`。默认第一个声明的枚举值是 `0`（假值），其余为真——没人会记得这个区别。
- 别用字符串拼接做类型转换（`+` 两边类型也得匹配）。
- **不许用一元 `+` 或 `parseFloat` 转数字**：前者评审时太容易看漏，后者会静默忽略尾部的垃圾字符。用 `Number()`。
- `parseInt` 只在确实需要非十进制基数时用，且必须先校验字符串全是合法数字、并检查结果不是 `NaN`。任何数字转换的产出都要检查（`NaN`、`Infinity`）。
- 在本来就会隐式求布尔的场合（`if`、`for`、`while` 的条件）别再写显式 `!!`。
- `const enum` 不许用，用普通 `enum`。

## 命名

标识符只用 ASCII 字母、数字、下划线（常量和结构化测试名），`$` 极少用。

**名字不要重复类型已经表达的信息**：

- 私有属性/方法不加前后下划线。
- 可选参数不加 `opt_` 前缀。
- 接口不加 `I` 前缀（除非环境惯例如此）。
- `Observable` 加 `$` 后缀是外部惯例，团队可自定，但项目内要一致。

| 风格 | 用于 |
|---|---|
| `UpperCamelCase` | 类 / 接口 / 类型 / 枚举 / 装饰器 / 类型参数 / TSX 组件函数 |
| `lowerCamelCase` | 变量 / 参数 / 函数 / 方法 / 属性 / 模块别名 |
| `CONSTANT_CASE` | 全局常量、枚举值（**只在模块级**：函数内的局部变量、函数内嵌套类的静态字段、可多次实例化的值一律 lowerCamelCase；实现某接口的箭头函数常量也可 lowerCamelCase） |
| `#ident` | 私有标识符——不用 |

- 缩写当整词处理：`loadHttpUrl`，不是 `loadHTTPURL`（除非平台名如 `XMLHttpRequest`）。
- 名字必须对新读者清晰：不用歧义缩写、不删词内字母、不用匈牙利命名（`kSecondsPerDay` 错）、`customerID` 大小写错。
- 10 行以内作用域的变量可用短名。
- 局部别名沿用原符号的命名与格式（变量用 `const`，类字段用 `readonly`）。
- **被覆写/实现/收窄的成员、以及上下文化对象字面量里的成员，必须跟着原声明的名字与大小写走**才能编译通过——命名规则只约束成员的原始声明。原声明名字违规时先改原声明；确实是外部契约要求这个名字，就在原声明处压制 lint 并写明理由。
- 类型参数用单个大写字母（`T`）或 UpperCamelCase。
- xUnit 风格的测试方法名可以用 `_` 分段：`testX_whenY_doesZ()`。
- **下划线前缀表示「语法上必须存在但不会用到」**：`(_projectId, api) => ...`、`[_item of ...]`。后面尽量给有意义的名字，单独一个 `_` 也行；但**不许把 `_` 当后缀**。尾部未使用的参数直接省略（只有确实打算被覆写的方法可以留着）。
- **模块命名空间导入用 lowerCamelCase，文件名是 snake_case，所以两者大小写对不上是正常的**（`import * as fooBar from './foo_bar'`）。只有 `jquery`（`$` 前缀）与 `threejs`（`THREE` 前缀）因开源惯例过于通行可以违反。

## 函数

- 函数体首尾不留空行；体内可用单个空行做逻辑分组。
- 生成器把 `*` 贴在 `function` 与 `yield` 上：`function* foo()`、`yield* iter`。
- 单参数箭头函数左侧的括号建议保留（非强制）。
- rest/spread 的 `...` 后不加空格：`function myFunction(...elements: number[])`。
- 函数保持小而聚焦：超过约 40 行、嵌套过深、分成多段各需注释、多处处理不同异常、无法一屏看完——这些都是该拆的信号。只被调用一次的私有辅助方法并不丢人。

## 注释与文档

- 顶层导出、类、方法、参数属性都要有 JSDoc。
- 泛型形式：

```ts
/**
 * @param x 描述
 * @return 描述
 */
```

- 多行 JSDoc 每行对齐 `*`；行内换行不额外缩进。
- 注释必须提供代码里读不出来的信息（为什么、约束、坑），别复述签名。
- 装饰器写在文档注释**之后**、声明之前。

## 工具链

- 所有 TS 文件必须通过标准工具链类型检查。
- 用 Google 内部/项目约定的格式化器与 conformance 检查，别手工对抗。

## 政策与一致性

- **规范没定的事跟着同文件已有代码走**；还定不下就仿同目录其它文件。**新文件一律用本规范**，不管同包其它文件的风格。
- 废弃项用 `@deprecated` JSDoc 标注，且必须写清调用点该怎么改。
- 构建生成的代码不要求符合本规范，但手写代码会引用到的生成标识符必须符合命名要求——这类标识符允许带下划线。
- 团队可以加自己的规则，但不能因此拦住别人的清理改动。

## 提交前自查

- 顺序对，`@fileoverview` 折行没缩进。
- `tsc` 无错误，没有 `@ts-ignore` / `any` 兜底。
- 没有 `debugger`、没有 `const enum`、没有 `new String(...)` 一类包装对象、没有反斜杠续行。
- 类声明后没有多余分号；装饰器紧贴声明、文档注释在装饰器之前。
- 没有 `var`、没有 `namespace`、没有 `const enum`、没有 `debugger`。
- 每条语句有分号，控制结构都有花括号。
- 类型别名里没有 `|null` / `|undefined`；对象形状用 `interface` 而非类型别名/class。
- `CONSTANT_CASE` 只出现在模块级；覆写成员的名字跟着原声明走；`_` 只当未使用标识符的前缀，没当后缀。
- 命名不带类型冗余前缀后缀。
- 没有 `#private` 字段、没有 `public` 修饰符（除非非 readonly 参数属性）、没有函数表达式、没有箭头函数属性。
- 没有非空断言 `y!` 与无理由的 `as`；断言用 `as` 语法，双重断言中间是 `unknown`；对象字面量用类型注解而非 `as`。
- 数字转换全用 `Number()` 并检查过 `NaN`/`Infinity`；没有一元 `+`、没有 `parseFloat`；`parseInt` 只用在非十进制。
- 枚举值没拿 `Boolean()`/`!!`/隐式条件转布尔；`if`/`while` 条件里没有多余的 `!!`。
- 数组/对象字面量类型没写成 `Array<简单类型>` 或 `{...}[]`；没用 `{}` 类型；索引签名的键名有意义。
- 只抛 `Error`；`cause` 是 Error；空 catch 有注释；`try` 块只圈必要的行。
- 字段该在声明处初始化的就在声明处，构造器之外没再增删属性，可选字段显式赋了 `undefined`；字段初始化器没引用参数属性。
- 类外要用的属性没标 `private`；事件处理器与实例方法调用都包了箭头函数。
- `switch` 有 `default`、没有非空分组贯穿；相等用 `===`；遍历用 `for`-`of`。
- `new Foo()` 带了括号；空构造器/纯转发构造器都删了（参数属性、修饰符、参数装饰器的例外除外）；访问器至少有一个非直通、getter 没改可观察状态、没用 `Object.defineProperty`；计算属性只用 symbol；静态方法没在子类/动态实例上调用、没访问 `this`。
- 没用 `Array()` 构造器、没在数组上挂非数字属性；数字字面量没有多余的前导零。
