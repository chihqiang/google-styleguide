# Common Lisp Style Guide

上游：<https://google.github.io/styleguide/lispguide.html>

> 姐妹篇：`common-lisp-programming.md` 管**选型与性能**（用库、避免分配、不安全操作、`REDUCE` vs `APPLY`、
> `CASE` 只能比什么、`EVAL-WHEN` 怎么用），本篇管**格式、命名与语法取舍**。

## 格式

- 行宽不超过 100 字符。
- 用空格缩进，**不用 Tab**（Emacs 里 `(setq-default indent-tabs-mode nil)`）。
- 缩进约定：
  - 绑定形式的绑定数据换行时缩进 4 空格，否则与第一个绑定数据对齐。
  - 形式体换行时缩进 2 空格，否则与体内第一个形式对齐。
  - 函数调用参数换行时与调用名对齐，或与第一个参数对齐。
  - 声明里的特殊参数（`&key`、`&optional` 等）换行时与特殊参数声明对齐。
  - 参数尽量放一行；放不下就每行一个。
  - `loop` 关键字及其参数换行时缩进 2 空格，或与第一个参数对齐。
- 优先用布局（缩进/换行），少用括号与分号硬凑一行。
- 顶层形式之间空一行；简单、紧密相关的一行定义可以不空。
- 左括号后、右括号前不加空格；函数与宏参数之间一个空格。
- **不要用空白做水平对齐**。
- 表单尽量小而聚焦：函数/宏超过约 40 行就考虑拆分。

## 文件结构

```lisp
;;;; 这个文件的内容简述。

(in-package #:varint)
(declaim #.*optimize-default*)
```

- 文件开头用一句话描述内容。
- 接着是 `(in-package #:package-name)`。
- 再之后是需要的话放文件级 `(declaim (optimize ...))`；能放到更小作用域就别放文件级。
- 不要写作者信息（版本控制里有）；不要写单文件版权声明（独立分发的文件除外）。
- **文件名用连字符**（`threadpool.lisp` 而不是 `thread_pool.lisp`），扩展名 `.lisp`；给 FFI 用的 C stub 用 `-ci.cc` 后缀。一个文件一个包时，文件名（去掉 `.lisp`）与包名一致（`threadpool.lisp` 定义 `threadpool` 包）。

## 注释与文档

- 用 docstring 记录 API：所有顶层函数、类型、类、变量、宏都要有。
- docstring 讲**怎么用**（参数含义、返回值、副作用、会发出的条件），不讲实现。
- 泛型函数的方法若改变了契约，要单独写 docstring。
- 长 docstring 以一句摘要开头，再写正文。
- 提到 Lisp 符号名时用大写（"The value of LENGTH must be an integer."）。
- 提到类型名时可用 `` `type-name' `` 反引号包起来，Emacs 会高亮且能跳转。
- 做了非显然的 bug 修复时写注释说明原因并带上 bug 号。
- `;` 数量按层级：文件头 `;;;;`、顶层形式 `;;;`、形式内 `;;`、行尾 `;`。分号与正文之间留一个空格；行尾注释可用空格与代码隔开，连续的同类行尾注释可以竖直对齐。配套的例子：

```lisp
;;; Divisibility —— 文件级/大段落的注释用三个分号

(defun divisorp (d n)
  (zerop (mod n d)))

(defun small-prime-number-p (n)
  (cond ((< n 2) nil)
        ((= n 2)   ; 行尾的括号式说明用一个分号
         t)        ; 同一段说明的续行
        (t
         ;; 形式内、单独成行的注释用两个分号
         (loop for i from 3 upto (sqrt n) by 2
               never (divisorp i n)))))
```

## 命名

- 符号**全小写**，词之间用连字符：`*default-context-name*`。不用 `/` 或 `.` 分隔（除非有充分理由且评审同意）。Lisp 会转换大小写，`symbol-name` 拿到的是大写——所以别指望用大小写区分两个符号，那只会让人困惑，也不要靠转义硬造小写符号。
- 包名用连字符分词、小写，**不用点分层级命名**（`org.library.unit` 这种）：CL 的包空间是平的，点没有任何语义，只会逼调用方加 `:local-nicknames` 还把长前缀带进 backtrace。包名要能直接当符号前缀用——`fifo` 包导出 `fifo-add-to`，或反过来包名短、导出 `add-to`。
- 名字按意图命名，不按数据结构命名（除非写通用算法）。名字里别塞 `list`、`array`、`hash-table`。
- 作用域窄的变量可以随便缩写；宽作用域的别用歧义缩写（`*n*` 无意义、`*nerr*`/`*pc-reader*` 有歧义、`*cstmr-id*` 删字母）。项目内自造的领域缩写要集中写一份说明。
- 新意图出现时用 `defclass`/`deftype` 造抽象类型，然后按抽象名给变量命名（`row` 而不是 `string`），只有最底层操作内部表示的函数才用具体类型名。
- 同一个值在不同函数间传递时保持同一个名字（这个函数里叫 `row`，传给下一个函数也叫 `row`，别改叫 `value`）。
- 全局常量首尾加 `+`：`+hash-results+`。
- 全局变量首尾加 `*`（earmuffs）：`*maximum-search-depth*`。
- 谓词：单词名加尾 `p`（`primep`），多词名加 `-p`（`small-prime-number-p`）。返回值有超出真值意义的函数（如 `member`）不加。
- 用 `defclass`/`deftype` 引入新的抽象类型，然后按抽象名给变量命名。docstring 是符号最好的文档：`(describe 'foo)` 与 IDE 都能直接看到。
- 同一概念在不同函数里用同一个名字（`row` 就一路叫 `row`，别换成 `value`）。
- 包名、文件名按项目约定，包名一般小写加连字符。

## 包与 CLOS

- 用包划分命名空间，倾向**一个文件一个包**，一个系统一个命名空间。
- **包的设计目标是「用包前缀调用」**（`time:now`），而不是让用户 `:use` 进来。要给外部实现者暴露内部符号时，另开一个包导出它们，别把内部符号直接 export。
- 从别人设计的「按前缀使用」的包里取符号时优先 `:import-from` 而不是 `:use`——依赖关系更显式；要导入的符号很多时 `:use` 才更合适。
- **不许用包昵称**（`:nicknames`）：它污染全局包名空间，还容易各人各起一个，代码就搜不动了。
- **不许遮蔽 `common-lisp`（`cl`）包里的符号**。极少数例外要能说清理由：你是在用一个更安全/更完整的版本替换它，或这个包本来就不打算被 `:use`、且有正当理由导出同名符号。
- 包的外部符号才是接口。**别的包不许用 `::` 去取内部符号**——生产代码里出现 `foo::hidden` 说明设计有问题，要改。
  - 例外：单元测试可以用被测包的内部符号；REPL 里的临时探索也行。
- **新代码不许再用 CLOS**（新类、新泛型函数）。允许新增 `print-object` 方法。

## 数据表示

- **`list` 只用于**：同类型元素的容器、顺序访问、编译期/加载期会被转成数据结构的字面常量。优先正规表（proper list）。
- 正规表用 `first`/`second`/…/`rest` 访问；非正规表用 `car`/`cdr`。
- 别把 list 当 set 用（极小的集合除外）。
- 需要随机访问就用**数组**（`aref`）；`elt` 在 list 上是 O(n)。
- 异构数据、以及「不马上解构的多返回值」用 `struct`/`class`，别用 list 硬凑「第一个元素是 FOO、第二个是 BAR」这种约定——只有解构函数参数、或构造 `apply` 用的参数表时才允许临时这么干。
- pair（cons 单元）少用，只在确实表示两个同类型、紧密相关的值时才用，且用 `car`/`cdr` 访问、用 `null` 判空。

## 语言使用

- 尽量函数式：优先无副作用、可重入的写法。副作用只在能让代码更好懂时才用。
- 别改局部变量，重新绑定；别先造对象再 `setf` 槽位，尽量在初始化时给定；类尽量不可变（能不给槽位 setter 就别给）。
- 赋值克制：能用 `let` 绑定就不 `setf` 已有变量。同一个包里 `setf`/`setq` 的使用风格要统一（集中写一个 `setf`，还是拆成多个）。
- 慎用特殊变量（动态作用域）：它们就是状态，读代码的人得在脑子里跟踪。只在不会让读者意外、且收益明显时用。
- `nil` 只表示「假」或「空表」；「值缺失」如果需要和 `nil` 区分，就用一个专门的符号。
- 判空表：参数已知是正规表时用 `endp`，否则用 `null`。
- 字符串化优先 `princ-to-string`，别写 `(format nil "~A" x)`。
- 类型声明只在能显著提升性能或澄清意图时加。优先级：`check-type`（API 契约、特殊变量、易出错的输入）> `(declare (type ...))`（只用于非 API 的内部函数与低层优化）。

## 惯用形式

### 定义函数

- 参数列表别用 `&aux`、`&allow-other-keys`（后者会模糊函数契约；不用的关键字参数显式 `(declare (ignore ...))`）。
- 用 `macrolet` 定义的局部宏少写，能用 `flet`/`labels` 就用它们。
- 别把 `&optional` 和 `&key` 混用。
- 绑定形式别套太深——拆函数，或用 `nest` 一类宏。

### 函数引用

- 用 `#'fun` 而不是 `'fun`，除非你要的就是动态链接（全局函数绑定将来会变）或要访问全局函数绑定。`mapcar`、`apply`、`:test`、`:key` 都写 `#'`。

### 条件表达式

- 一个分支用 `when`/`unless`；两个分支用 `if`；某个分支需要 `progn` 时别用 `if`。
- 嵌套 `if` 改成 `cond`/`case`。优先 `ecase`/`etypecase`，不用 `ccase`/`ctypecase`。
- `and`/`or` 能更简洁时就用它们（`or` 的最后一个子句里可以有 `error`，其它子句别带副作用）。

### 比较

- 非性能关键代码用 `eql` 而不是 `eq`（`eq` 比数字/字符会出错）。
- 比较子串用 `string=`/`string-equal` 的 `:start`/`:end` 参数，别先 `subseq`。
- 判断正负零用 `zerop`/`plusp`/`minusp`，别跟 `0`/`0.0` 直接比。

### 迭代

- 简单场景用 `dolist`/`dotimes`，别上 `loop`。
- `loop` 里用 `with` 而不是外层 `let` 套一层（`let` 更清楚时除外）。
- 别在迭代宏的体里改迭代变量。
- `loop` 关键字一般用不带包的符号（除非为了与周围一致或宏展开需要）。

### I/O

- 服务端代码**不许**直接写 `*standard-output*`/`*error-output*`，用日志框架。
- 生产接口别用 `print-object`。
- 能一个 `format` 搞定就别堆多个 `write-` 形式；单字符用 `write-char`；`(format nil "~A" x)` 改成 `princ-to-string`。
- 长 format 串用 `~` 或 `~@` 换行以符合行宽；改大小写用 `"~(~A~)"`/`"~:@(~A~)"`。

### 宏

- 宏用来表达重复出现的**模式**，不是用来替代函数。
- 宏体只处理语法；展开后代码尽量少，逻辑委托给实现函数（call-with 风格）。
- 宏要卫生：只绑定调用方给的符号或 `gensym` 出来的符号。不卫生的地方、副作用都要写清楚。
- 参数只求值一次。
- 带 body 形式的宏即使现在没参数也要留一个空的 `()`，将来加参数不破坏调用方。

### 断言与条件

- `assert`、`check-type`、`etypecase` 用来抓**内部 bug**，该用就用（输入校验用 `error`）。`assert` 的失败读者是开发者；输入数据不合格要在运行时正常处理，不该变成断言失败。`assert` 的数据式/参数式只用来打调试信息，不要拿来指定要发出的条件。
- 类型判断优先 `etypecase` 而不是 `typecase`；API、特殊变量、易错输入的校验优先 `check-type` 而不是 `(declare (type ...))`。
- 发条件用 `(error 'foo-error ...)`，别写 `(error (make-condition 'foo-error ...))`——两者等价，后者啰嗦。
- 函数会发信号就在契约里写明。
- 警告优先打日志，别用 `warn`。别直接调 `signal`，用 `error`。
- 优先 `handler-bind` 而不是 `restart`；优先 `restart` 而不是 `throw`/`catch`。
- 别泛泛地处理 condition：与当前代码无关的错误应该往外传。别乱捕 `serious-condition`。
- `unwind-protect` 的清理里不许发信号，也不许靠「重新发一遍」当清理。
- **别把 condition/error 当返回值传**——要表达失败就 `error` 出去。

### 读时求值与求值

- 别用 `#.` 读宏；要编译期求值用 `eval-when` + `defconstant`，要加载期求值用 `load-time-value`。读时求值不许有副作用。
- 生产代码运行时**禁 `eval`**（几乎总能改成宏或 `symbol-value`）。真要用得先跟评审讨论。正则表达式（如 `CL-PPCRE`）这类不可一眼读懂的写法，**必须**在上方写一行两个分号的注释讲清它匹配什么、为什么用它。
- 运行时**禁 `intern`/`unintern`**：它会 cons，还会造出永远不被回收的符号或暴露内部符号。别为了做比较去 `(intern str :keyword)`，用 `string=`/`string-equal` 加 `:test`。

## 提交前自查

- 行宽 100，无 Tab，无水平对齐。
- 顶层形式间空一行，文件有头注释与 `in-package`。
- 顶层定义都有 docstring，讲的用法不是实现。
- 符号全小写连字符，全局常量 `+...+`、全局变量 `*...*`、谓词带 `p`/`-p`。
- 没有多余赋值、没有滥用宏与 `eval`；运行时没有 `intern`/`unintern`，没有 `#.`。
- 没有跨包用 `::`；新代码没有新引入 CLOS 类或泛型函数。
- 包按「前缀使用」设计，没写 `:nicknames`，没遮蔽 `common-lisp` 符号；取别人符号优先 `:import-from`。
- 判空表用 `endp`/`null`；字符串化用 `princ-to-string`。
- 集合类型选对（list 只用于同类顺序访问、随机访问用数组、异构用 struct/class）。
- 条件分支用 `when`/`unless`/`cond`/`case` 而非嵌套 `if`；函数引用写 `#'fun`。
- `assert`/`check-type` 用在内部 bug 与 API 契约上，没有泛泛捕获 condition。
- 选型与性能类规则（用库、分配、不安全操作、`CASE`/`EVAL-WHEN`）见 `common-lisp-programming.md`。
