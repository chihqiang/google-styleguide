# Common Lisp 编程实践（Effective Programming）

上游：<https://google.github.io/styleguide/lispprogrammingguide.html>

> 姐妹篇：`common-lisp.md` 管**怎么写**（格式、命名、语法取舍），本篇管
> **怎么选**——性能、安全、库的取舍。两篇一起看。

## 用库优先

- 优先用已有库，别自己重写。允许重写的条件只有两条：有实测记录的性能需求，或确实需要现有库给不了的专门功能。
- **不许**在未确认「没有可用库、且现有库补不上」之前开新库——这是对 NIH 综合征（Not Invented Here）的明文禁止。
- 引入任何第三方代码都要先拿到许可，在合适的邮件列表里讨论，并由懂该领域/该库生态的人评审。

## 避免多余分配

- 对象不再需要后要确保**不可达**，否则 GC 收不掉。Lisp 里的「内存泄漏」就是可达但不该再用的对象。
- 别做无谓的 `CONS`。
- 一个具体陷阱：带填充指针（fill pointer）的数组，把对象放进去后把填充指针调回 0，那些对象**不会**被回收——CL 规范允许继续引用填充指针之后的元素。

## 不安全操作

- 定义或使用不安全操作的前提：代码已 profile 且确实需要；有文档说明为什么安全。
- 实现常提供「只接受 fixnum、溢出则结果错误」的加速版本（如 QUUX 的 `I+`、`I-`、`I*`、`I=` 等）。用之前确认输入域，用之后在注释里写清。
- `DYNAMIC-EXTENT` 按不安全操作对待：profile 过、文档化理由、并确认底层实现不会变更到让假设失效。
- **降 `SAFETY` 等同于用不安全操作**：`(declare (optimize (speed 3) (safety 0)))` 之类的声明必须同时有 profile 依据与「为什么这里安全」的文档；类型声明要配上 `CHECK-TYPE` 或前置校验，否则错的类型会导致未定义行为（崩溃，甚至更糟——静默算错）。不安全操作限制在内部实现里，别暴露进公开 API。

## 具体形式

- **`REDUCE` 优先于 `APPLY` + cons 出来的列表**：`(reduce #'+ frobs :key #'acc :initial-value 0)` 优于 `(apply #'+ (mapcar #'acc frobs))`——不额外 cons，也不会在 `CALL-ARGUMENTS-LIMIT` 小的实现上爆栈。
- **禁用 `NCONC`、`MAPCAN`，以及 `LOOP` 的 `nconc` 特性**。用 `APPEND`；需要更新变量时用 `alexandria:appendf`。只有在低层性能关键代码里才例外，且必须显著注释说明。
- **`CASE` / `ECASE` 只用来比数字、字符、符号**（含布尔与 keyword）——它们用 `EQL` 比较，字符串、pathname、结构体、`1` vs `1.0` 都不按你以为的方式工作。
  - 分支**不要**加多余的引号：`(ecase x ('bar :bar))` 会匹配到 `QUOTE`，写成 `((bar) :bar)`。
  - 兜底用 `OTHERWISE`，不用 `T`。
- **比较要选对谓词**：对象与符号的同一性用 `EQL`；**不许**用 `EQ` 比数字与字符（`EQL` 相等的不保证 `EQ`）。字符比大小写敏感用 `CHAR=`、忽略大小写用 `CHAR-EQUAL`；字符串同理 `STRING=` / `STRING-EQUAL`。
- **常量用对应的定义形式**：`DEFCONSTANT` **只**用于数字、字符、符号（含布尔、keyword）。字符串和列表即使内容相同也不保证 `EQL`，用 `alexandria:define-constant` 并配 `:test`。
- **`EVAL-WHEN` 几乎总是写全 `(:compile-toplevel :load-toplevel :execute)`**。少 `:execute` 会导致只能从 fasl 加载而不能直接 load 源码。给宏用的函数、类型、类、常量、变量尤其必须。
- **pathname 用 UIOP**（ASDF 3 自带）。CL 的 pathname 语法随实现与操作系统而变，与 OS 原生语法也不同，别自己拼。具体几条：
  - Lisp 与 OS 两套表示之间的转换用 `UIOP:NATIVE-NAMESTRING` / `UIOP:PARSE-NATIVE-NAMESTRING`，别用裸 `NAMESTRING`/`PARSE-NAMESTRING`（后者不转义通配字符等特殊字符）。
  - 拼路径用 `UIOP:MERGE-PATHNAMES*` 或 `UIOP:SUBPATHNAME`，别用 `MERGE-PATHNAMES`——它对 `HOST` 组件的处理在非 Unix 平台（甚至部分 Unix 实现）上反直觉，相对路径与绝对路径合并时可能把 `*DEFAULT-PATHNAME-DEFAULTS*` 的 host 灌进去。
  - `DIRECTORY` 对通配符、子目录、符号链接的处理各实现不一致，别指望可移植。
  - **`LOGICAL-PATHNAME` 不是可移植抽象**，可移植代码里别用（很多实现有 bug，SBCL 实现得好但严格限字符集）。要相对定位用 `ASDF:SYSTEM-RELATIVE-PATHNAME`，或底层的 `UIOP:SUBPATHNAME`、`UIOP:PARSE-UNIX-NAMESTRING`。
  - 从构建期 dump 出来的 image 里跑时，路径会变：构建期路径要忘掉，搜索路径按当前环境变量重新初始化。ASDF 要用 `UIOP:CLEAR-CONFIGURATION` 重置；UIOP 提供 dump 前钩子，可以在那里重置或 `makunbound` 相关变量。
- **`SATISFIES` 要小心**：多数实现无法只靠 `(satisfies foo-p)` 优化，得写成 `(and integer (satisfies prime-number-p))` 这种前置结构描述的形式；且 `DEFTYPE` 里的 `AND` 不是短路运算符，不保证求值顺序。
- **`FORMAT` 条件指令参数易错**，用之前逐个确认 `~[`、`~:[`、`~@[` 各吃几个参数。

## 提交前自查

- 没有重造轮子，新库有许可与评审记录。
- 没有无谓 cons，没有 `NCONC`/`MAPCAN`，`REDUCE` 替掉了 `APPLY` + cons 列表。
- `CASE`/`ECASE` 只比数字/字符/符号，没有多余引号，兜底用 `OTHERWISE`。
- 比较用了正确的谓词，没用 `EQ` 比数字或字符。
- `DEFCONSTANT` 只用于数字/字符/符号；`EVAL-WHEN` 三类求值时机齐全。
- 不安全操作、`DYNAMIC-EXTENT` 与降 `SAFETY` 的声明都有 profile 依据和注释说明。
- pathname 全走 UIOP，没用 `MERGE-PATHNAMES`、没指望 `DIRECTORY` 可移植、没用 `LOGICAL-PATHNAME`。
