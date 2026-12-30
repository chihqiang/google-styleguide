# Rust Style Guide

上游：<https://google.github.io/styleguide/rustguide.html>

> 前提：先遵守公开的 [Rust Style Guide](https://doc.rust-lang.org/nightly/style-guide/) 与
> [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/)，本文件只在两者未覆盖或
> Google 有额外要求的地方补充。冲突时以本文件为准（主要为了大规模自动重构友好）。

## 硬指标

- 用项目指定的格式化工具（一般就是 `rustfmt`）；`rustfmt` 配置建议 `max_width = 100`。
- 十六进制字面量用小写（`0xab123cdef`）。
- 不可见字符一律用转义（零宽连接符写 `\u{200D}`）。
- `#[rustfmt::skip]` 只允许两种场景：确有必要的**手工对齐**（矩阵构造、成组相似行）与**生成代码**。不能为个人风格偏好而跳过。

## 代码组织

- 倾向拆小 crate：编译单元小、依赖边界清晰。
- `rust_library` 的源码用扁平文件布局，不要深目录。
- 文件名与叶子模块名跟着其中的主要用户定义项走（有主类型 `Foo` 就叫 `foo.rs` / `mod foo`）；不围绕某个具体抽象的叶子模块随便命名。
- **非叶子模块里不写实现**：只放模块声明（不是定义）与 re-export。`mod test` 与 `#[cxx::bridge]` 这类跨语言绑定模块算叶子模块的例外。少量「把东西串起来」的核心实现放在非叶子模块里可以接受，目标只是别在那里堆代码。
- 禁 glob import（`use foo::*`）。例外只有这几处，可自行判断：内联模块里 `use super::*`、枚举方法体或主要处理某枚举的函数里 `use enum::*`、非叶子模块里 `pub use submodule::*`、C++ 互操作时把同名 C++ 命名空间合并成私有副本。`use` 语句一条只从一个模块导入。
- trait 就近导入（local scope），别为了少写几行把所有 trait 拎到文件顶部。
- 顶层函数调用用模块名限定（`fs::read(...)`），读者能看出它是自由函数。
- 类型名 import 后直接用短名（`Regex` 而非到处写 `regex::Regex`）；撞名时才 `use std::io::Error as IoError` 这类别名，别名要保留原名的大小写信息。
- 引用合并用 `imports_granularity = Module` 之类的模块粒度，别一个符号一行。

## 所有权与借用

- 优先唯一所有权 + 借用；`Rc`/`Arc` 只在替代方案会明显更难写、更难懂、更难维护时用。
- 优先借用而非深拷贝。
- 不可变数据参数接受灵活的引用形式（`&str`、`&[T]`、`impl AsRef<T>`），别写死 `&String`、`&Vec<T>`。

## 函数签名的默认选择

| 场景 | 选择 |
|---|---|
| 不可变数据入参 | `&str`、`&[T]`、`&T` 或 `impl AsRef` |
| 参数要转成自有类型 | 接受 `impl Into<T>` |
| 返回迭代器还是集合 | 能返回迭代器就返回迭代器；需要多次遍历/持有才返回集合 |
| 参数要切片还是迭代器 | 参数用切片/`impl Iterator`；只在确实只需要顺序遍历时用迭代器 |
| 布尔开关参数 | 用 `enum` 替代 `bool`，让调用点自解释 |
| 可能失败 | 返回 `Result`，错误类型实现 `std::error::Error`；`anyhow`/`thiserror` 按项目约定 |

## 类型与 trait

- newtype 优于类型别名（类型别名不提供类型安全）：`struct Month(u8)` 而不是 `type Month = u8`。
- 具名字段优于元组结构体与元组返回。
- trait 实现**按需添加**，不要提前铺满。
- 已有标准库 trait 能表达的行为就别自造方法：相等用 `PartialEq`，格式化用 `Display`/`Debug`，转换用 `From`/`TryFrom`。
- 能 `#[derive(...)]` 就 derive，别手写。
- 重要 trait 的具体建议：
  - 带公开字段的类型：考虑把「所有子字段都实现了的 trait」也实现一遍。
  - 错误类型：**尽量实现 `Copy`**——能按值传递、拷贝，传播起来简单得多；只有带 `String` 这类非 `Copy` 字段时才放弃。
  - `Copy`：只要确信以后也会是 `Copy` 就实现。
  - `Clone`：大多数类型都该实现，除非它代表某个外部资源。
  - `Default`：实现了 `new()` 或有默认状态的就实现。
- 泛型 vs `dyn Trait`：优先泛型（静态分派）；需要异构集合或减小编译膨胀时才 `dyn`。
- 扩展 trait 命名加 `Ext` 后缀（`ForeignTypeExt`）。
- **实现了 `len()` 就一起实现 `is_empty()`**（Clippy 的 `len_without_is_empty` 也是这么要求的）。
- 给 `From` 实现配上显式构造方法（`from_foo()` 一类），让调用点意图清楚。
- **当「一包选项」用的结构体（字段全公开、主要拿来当函数参数袋）要实现 `Default`**，这样才能写 `Struct { a: 0, ..Default::default() }`。

## 宏与 unsafe

- 表达 API 的优先级：普通函数/类型/trait/对象/模块 > `macro_rules!` > 其它代码生成（genrule 之类）> `proc_macro`。能用普通 Rust 就别用宏，宏会拖累 IDE、代码搜索、文档与调试。
- **禁 `panic::catch_unwind`**：它只在 `panic=unwind` 环境有意义，而 Chrome/Android/Fuchsia 都要求 `panic=abort`。唯一例外是「纵深防御」——只包关键入口、且绝不依赖它提供任何性质、且代码库已在尽力避免 panic。
- **不写 unsafe**，除非安全代码实现不了同样的功能。写了就必须：包进安全抽象、与业务逻辑隔离（最好单独 crate，依赖只有标准库）、加 `SAFETY:` 开头的注释说明为什么正确、写清技术理由。
- **不用 unstable 特性**。例外很少且要走审批：Android 嵌入式这类平台可能非用不可；Chrome 的 style arbiter 可以对一小份「有明确稳定路径」的特性做全库批准。

## 文档与测试

- 公开 API 写文档注释，可以开 `missing_docs` lint 兜住。文档要写**代码里读不出来的东西**：如果实在没什么洞见，宁可不写，也别把函数名换个说法重复一遍（那种情况可以 `allow` 掉 lint）。别在文档里解释语言基础。
- 文档注释用 `///`（记在后面的项上）与 `//!`（记在模块/库上，放文件顶部）；Markdown 语法；遵循官方 Rust style guide 的 doc comment 规则。实现注释、与用户无关的 TODO、注释掉的代码用普通 `//`。两者可以混用——上面是 `///` 讲对外契约、下面紧跟 `//` 讲实现侧注意点，这种写法是被鼓励的。
- 别用宏生成文档（那样读源码时看不到文档）；直接写 `///`。
- 枚举的单个变体名字自解释时可以不写文档。
- 不为每个函数都写例子，但一个 crate 的例子要覆盖足够多的功能，让人看懂它是怎么用的。
- 会 panic 的函数**必须**写清什么情况下 panic。`unsafe` 函数的约束条件要写清。
- 测试用各代码库自己的框架，不是一律 `#[test]`：Chrome 用 `rust_gtest_interop`（能把 Rust 测试并进 C++ 测试二进制），Fuchsia 用 `#[fuchsia::test]`。

## 命名

- 方法命名跟标准库风格：
  - 构造：`new()`，多个构造 `new_with_foo()`，可能失败 `try_new()`。
  - 转换：`as_...()`（借用→借用）、`to_...()`（借用→自有且开销可观）、`into_...()`（消耗 self）。
  - 值到值转换：`from_foo()` + 对应 `From` 实现。
- 生命周期要具描述性（尤其类型上的）。允许例外：`Cow` 这类极通用抽象；`'_` 省略；表达入参出参关系的单字符，最多两个，再多就该起名。
- 泛型参数用短名、和它代表的对象相关；字母最好取自最重要的 trait bound。完全无约束的上下文里 `T`/`U` 就行。
- **别用项目外的人看不懂的缩写**，尤其首字母缩写；也别删词内字母做缩写。Wikipedia 上常见的缩写、或对项目外也不易误解的（`IpAddr`）可以例外，但默认还是不缩写。
- getter/setter 命名固定：
  - `foo()` —— 返回 `&T`，或 `T: Copy` 时按值返回。
  - `foo_mut()` —— 返回 `&mut T`。
  - `take_foo()` —— 把值清成 `None`/默认态并返回旧值。
  - `set_foo()` —— 按值接收 `T`。
  - `replace_foo()` —— setter，同时返回旧值。
  - `with_foo()` / `with_mut_foo()` —— 通过闭包访问，调用形如 `obj.with_foo(|foo| frob(foo))`。

## 实现取舍

- 类型推断别滥用：熟悉的同事得能看出推断出什么类型。优先把类型加在变量声明上，而不是用 turbofish；编译器逼你用 turbofish 时，参数里写 `_` 一般也行。`.into()`、`.parse()` 这类泛型返回值、复杂迭代器链的结果，都该显式标类型。
- **优先模式匹配，而不是「先检查再 unwrap」**：用 `if let Some(x) = option` 让编译器看见正确性，别写 `if option.is_some() { option.unwrap() }`。
- 必要时才 panic，且**优先 `expect` 而不是 `unwrap`**，用 `expect("...")` 把不变量写出来。
- 对 `#[non_exhaustive]` 的枚举做 `match` 时，把已知变体列全，其余放通配分支；只关心某几个变体时用 `if let` / `let ... else`。
- 断言要带上下文：想给 `assert!` 写注释时就改成格式串参数——它会进日志。客户端误用 API、还是内部不变量被破坏，要能从消息里区分出来。
- 想支持 `<`/`>` 比较时优先实现 `PartialOrd`；要实现 `Ord` 就得保证是全序。类型有明确全序时两者一起实现。
- 别写长迭代器组合子链，也别把组合子链塞进 `for` 头；先赋给变量再遍历。除非理由充分，别用 `Iterator::for_each`，`for` 循环通常更好读。
- 拼接/替换字符串用 `format!`/`write!`：两个以上字符串拼接用 `format!("{a}{b}{c}")` 而不是 `a + b + c`，对字面量做替换也别自己拼模板语法——`format!`/`write!` 分配更少，标准格式串比自造模板稳。
- 运算符重载只用于它原本的数学/逻辑含义，别当语法糖。
- 对外公开的枚举加 `#[non_exhaustive]`（枚举确实永不变、或语义上就是二值枚举的情况除外）；公开带公开字段的结构体同理。
- `#[must_use]`：返回值被忽略就会用错（纯函数、错误或关键信息）的函数要加；错误类型、惰性计算类型本身也该标 `#[must_use]`。
- **不要在 `main()` 之前跑代码**（别用 `ctor` 一类手段做全局初始化）。
- `const fn` 要克制：把公开函数标成 `const` 就要承诺它长期是 `const`——改回去是破坏性变更。
- **不要 `use` 别人的 `#[doc(hidden)]` 项**。

## 错误报告

按 API 契约选机制：

| 选择 | 场景 |
|---|---|
| `Option<T>` | 失败原因显而易见，调用方不需要更多细节（缺失值、解析不匹配） |
| `Result<T, E>` | 可恢复、调用方需要上下文才能处理（I/O、网络） |
| `panic!` | 不变量被破坏、继续执行已无意义 |

错误类型**尽量实现 `Copy`**（带 `String` 之类字段时才放弃）。`Clone` 除非代表外部资源，大多数类型都该实现。实现 `new()` 的类型就该实现 `Default`。

## 并发

- **锁中毒后绝不伸手进去取数据**——不管用例看着多诱人。中毒说明持锁的那个线程 panic 了，数据可能处于半更新状态。
- 中毒时该 `unwrap`、`expect` 还是显式恢复，要有明确决定，别默默忽略。
- 库代码避免 `async`/`.await`（除非整个生态要求）。Chrome 里明确不用 `async`/`.await`。
- 不要用 Rust 标准库起新线程；Chrome 里优先用 sequence 而不是 thread。Fuchsia 上用 `fuchsia_sync::Mutex`，不用 `std::sync` 或 `parking_lot`。

## 提交前自查

- `cargo fmt` 干净，`#[rustfmt::skip]` 每处都有正当理由。
- 没有 glob import（例外在允许范围内），`use` 一条一个模块；实现了 `len()` 就配了 `is_empty()`。
- 非叶子模块里没有实现代码。
- `&String`/`&Vec<T>` 之类过严的参数类型已改成切片或 `&str`。
- `as_`/`to_`/`into_` 前缀的语义与标准库一致，getter/setter 命名按上表。
- 没有 unsafe，或每处 unsafe 都有 `SAFETY:` 注释与隔离；没有 unstable 特性。
- 公开 API 有文档（用 `///`/`//!`，Markdown），会 panic 的函数写明了 panic 条件，`unsafe` 函数与 trait 的不变量写清了。
- 文档没复述代码/语言基础；没拿宏生成文档。
- 没有「检查后 unwrap」，panic 处用 `expect` 并写了理由。
- 公开枚举/带公开字段的公开结构体加了 `#[non_exhaustive]`，该加 `#[must_use]` 的地方加了。
- 没有在 `main()` 前执行代码，`const fn` 是深思后的承诺。
- 没有 `panic::catch_unwind`；多段字符串用 `format!` 拼。
- 选项结构体实现了 `Default`；锁中毒的处理是明确的，没有从中毒锁里掏数据。
- 泛型返回值与迭代器链显式标了类型；断言带上下文格式串。
