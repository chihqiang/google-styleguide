# Go Style Guide

上游三篇，按权威性排序：

- [Guide](https://google.github.io/styleguide/go/guide)（canonical，所有人都要会）
- [Style Decisions](https://google.github.io/styleguide/go/decisions)（normative，评审依据）
- [Best Practices](https://google.github.io/styleguide/go/best-practices)（非规范，推荐做法）

## 硬指标

- **gofmt 说了算**：所有 Go 文件必须等于 `gofmt` 输出，CI 会卡。生成代码也要格式化。
- 没有固定行宽。行太长优先重构（提取变量、拆函数），不要为了塞进某个宽度去断行。**不要**在缩进层级变化前断行（函数声明、条件语句前），也不要把长字符串（URL）拆成多行。
- 命名用 MixedCaps / mixedCaps，不用下划线。导出 `MaxLength`，未导出 `maxLength`。局部变量按「未导出」处理。
  - 下划线只有三个例外：只被生成代码导入的包名、`*_test.go` 里的 `Test`/`Benchmark`/`Example` 函数名、与操作系统或 cgo 打交道的底层库（如 `syscall`）。
  - 文件名不是 Go 标识符，可以带下划线。
  - 命名豁免：生成的 protobuf API、标准库的操作系统接口。**手写代码标准更高。**
- `any` 优于 `interface{}`（Go 1.18+）。

## 五条核心原则

按重要性排序：

1. **清晰**：代码做了什么、为什么这么做，读者一眼能懂。命名、注释、结构都服务于这件事。
2. **简单**：用最简单的方式解决当下问题，不做投机性抽象。
3. **简洁**：高信噪比，少样板、少嵌套。
4. **可维护**：代码寿命长于写它的那个下午；为后来者留出修改余地。
5. **一致**：与更大的代码库保持一致。规范没定的事跟着同文件已有代码走（局部一致），还定不下就仿同目录其它文件；但**行宽限制、断言式测试库这类明确规范不能当本地风格**。

## 命名

- 名字长度正比于作用域、反比于使用频率。1~7 行的小作用域可以一两个字母；跨页的大作用域要能独当一面。
- 不要重复上下文：`user.UserName` 里的 `UserName` 别写成 `userNameOfUser`；`bytes.Buffer` 的方法别叫 `WriteBuffer`。
  - **函数名别重复包名**：`package yamlconfig` 里写 `ParseYAMLConfig`，不如 `Parse`。
  - **方法名别重复接收者类型名**：`func (c *Config) WriteConfigTo(w io.Writer)` 应写 `WriteTo`。
  - 一般来说名字里可以省掉：入参与出参的类型（不冲突时）、接收者类型、是不是指针。
- 缩略语保持大小写一致：`URL` 或 `url`，写成 `Url` 错。`API` 同理。

  | 英文写法 | 导出 | 未导出 |
  |---|---|---|
  | XML API | `XMLAPI` | `xmlAPI` |
  | iOS | `IOS` | `iOS` |
  | ID | `ID` | `id` |
  | DB | `DB` | `db` |
  | Txn | `Txn` | `txn` |
  | gRPC | `GRPC` | `gRPC` |
  | DDoS | `DDoS` | `ddos` |

  规则细节：同一个缩略语内部的字母大小写必须一致（`XMLAPI` 里 XML 与 API 各自一致，但两个缩略语之间不必一致）；本身带小写字母的缩略语（`iOS`、`gRPC`、`DDoS`）按英文散文写法来写，只有为了「导出」需要改首字母时才整体统一大小写（`IOS`、`GRPC`、`ddos`）。例外：生成的 protobuf API、标准库对操作系统的接口（`syscall` 里的常量）。

- 包名：小写字母数字、不含下划线、多词连写不拆（`tabwriter` 而非 `tabWriter`/`tab_writer`）。避免 `util`、`common`、`helpers` 这类无信息名，也避免容易被局部变量遮蔽的短名（`usercount` 优于 `count`）。
- 常量同样 MixedCaps，**不是** `MAX_LENGTH`；常量名说明值代表什么，不要从值本身派生。
- 单字母变量名只在很短的作用域里用，且要能看出它代表什么（`r` 之于 reader、`i` 之于下标）。长作用域里的 `c`、`s` 只是让读者多猜。
- 变量名不必重复类型名：`var count int` 够了，别 `var numUsers int32` 之后又拿名字提示类型。外部上下文（文件名、包名、函数名）已经说了的事，局部名里不用再说一遍。
- 接收者：1~2 个字母、类型名缩写、同一类型的所有方法保持一致，别用 `this`/`self`/`_`（不用就省略名字）。
- 函数名不带 `Get` 前缀（除非语义真是 HTTP GET）——`Counts()` 优于 `GetCounts()`。耗时/可能失败的操作换 `Compute`、`Fetch`。
- 错误字符串：不大写开头（专有名词除外）、不加结尾标点。

## 注释与文档

- 包注释写在 `package` 前，形式 `// Package foo ...`。
- 所有顶层导出名都要有 doc comment；未导出但行为不显然的也该有。写完整句子，以被描述对象的名字开头。
- 注释行长没有硬性规定，但别为了 80/100 列硬断；URL 单独一行不拆。别把整段文字塞进一行。
- 完整句子的注释按英文习惯大写开头、带标点；doc comment 永远是完整句子；行尾短注释（如结构体字段）可以只是短语。
- 行尾注释用于字段时，可写成假定字段名是主语的短语：`PageLength int // lines per page (optional; default: 20)`。
- 结构体字段可以按组加注释（`// General setup:` 一类）来分组。
- 注释行没有固定宽度，但别把整段话挤成一行——窄屏读起来更费劲。80 或 100 列是常见折行位置，不是硬门槛；长 URL、换行反而更糊的内容就别拆。同一文件内保持一致。
- **命名结果参数**只在真有用时写：返回两个以上同类型值、或调用方必须对某个返回值做特定动作（如 `WithTimeout` 返回的 `cancel`）。别为了少声明一个局部变量而命名，也别因为命名了就用裸 `return`，函数一长就必须显式写返回值。被 `defer` 闭包修改的结果参数，命名它是正当的。
- 代码看着像常见写法但其实不是时（最典型的是 `err == nil`，因为 `err != nil` 才是常态）加一句注释把信号顶起来：`if err := doSomething(); err == nil { // if NO error`。
- **可运行示例**放 `*_test.go` 里（`ExampleFoo`），不要放产品代码。Godoc 几乎不支持特殊排版，列表/代码片断用缩进表达，别加装饰。
- 好的注释讲**为什么**和**不变量**，不复述代码。

```go
// Package pdf provides ...
package pdf

// Counts returns the number of ...
func Counts() int
```

## 格式细节

- 字面量与函数格式以 gofmt 为准，别手工对齐。
- **别为了行宽折行，尤其是缩进层级变化之前**（函数签名、`if` 条件、`for` 头、`switch`/`case`、复合字面量）：折出来的行会跟块内代码缩到同一层，读的人分不清哪行是条件哪行是循环体。行太长就提取局部变量（`local := helper(...)` 再调 `foo.Call(list, of, parameters, local)`）、把条件拆成两个命名的布尔量、或用 option 结构体，别硬断。字符串字面量也不为行宽拆开——必要时在格式串之后换行，按语义分组而不是按列宽。真没法避免折行时，让续行与块内代码**至少差一个空格**，别像素级对齐。
- 条件里比较变量与常量时变量放左边：写 `if result == "foo"`，不写 `"foo" == result` 这种 Yoda 式。
- 复合字面量（struct/slice/map）：跨包类型的 struct 字面量**必须写字段名**（字段顺序和全集都不是它的公开 API）；包内类型可以省。闭合花括号与开括号同缩进。切片/数组里嵌套字面量可以「贴合」花括号（`{{...}, {...}}`，省一层垂直空间），但只在缩进一致且内层也是字面量/`pb.*_builder` 时才允许；混着变量就不行。
- 切片与 map 字面量可以省掉重复的类型名（`{{A: 42}, {A: 43}}`）；类型不常见或重复类型名隔得远时，写出来提醒读者也行。`gofmt -s` 能帮你省。
- struct 字面量可以省略零值字段，前提是不损清晰度——省掉一堆 `nil`/`0`/`false` 正好把注意力引到真正被设置的那几项。表驱动测试里尤其如此：跟本用例无关的错误字段就该省；而「测的就是零值输入」时必须写出来。
- 函数/方法调用的断行只按语义分组（如一组顶点坐标、一组颜色），不按列宽。参数含义不显然时别在调用点塞行内注释，改 option 结构体或补函数文档。
- 函数内缩进/嵌套过深时优先早返回，让错误路径靠左：

```go
if err != nil {
    return err
}
// 正常路径保持最浅缩进
```

- `switch` 里每个 case 显式 `break` **不必写**（Go 自动 break），写了就是冗余。空分支想说明意图就写注释。`fallthrough` 只能显式用。
  - 注意 `switch` 在 `for` 里的 `break` 只退出 switch；要退出外层循环给 `for` 打标签。
- 复合字面量多行写时，每个字段一行，`gofmt` 会补尾逗号。

## Import

分组顺序固定，组间空一行：

1. 标准库
2. 其它（本项目与 vendored）包
3. protobuf 生成的包（`foopb "path/to/foo_go_proto"`）
4. 副作用导入（`_ "path/to/package"`）

- 一般不要重命名 import。必须改名时：新名同样遵守包名规则（小写、无下划线）；同一个包在所有文件里用同一个别名。
- 冲突时必须改名，优先改更局部/更项目相关的那个。生成的 protobuf 包必须去掉下划线并加 `pb` 后缀（`go_proto_library` 用 `pb`，`go_grpc_library` 用 `grpc`）；新代码优先用能读懂整词，别用 `xpb` 甚至光秃秃的 `pb`。
- 包名本身没信息（`util`、`v1`）时可以改名，但要克制，优先改包名。
- 与常用变量名（`url`、`ssh`）冲突而确实还要用该包时，加 `pkg` 后缀：`urlpkg`。
- **`import _`** 只允许出现在 `main` 包或需要它的测试里；库包一律不许（间接依赖也不行）。例外：绕过 nogo 的禁用导入检查、以及用 `//go:embed` 的文件里 blank import `embed`。
- **`import .`** 一律不许——看不出符号从哪来。

## 语言使用

### 错误

- 始终检查错误；不用 `panic` 处理可预期错误。
- 包装上下文：`fmt.Errorf("open %s: %w", path, err)`；`%w` 放在错误消息的**末尾附近**，让外层能 `errors.Is/As`。
- **`%w` 与 `%v` 是两种意图，别随手混用**：`%w` 留出 `Unwrap()`，让调用方能 `errors.Is`/`errors.As` 走错误链；`%v` 只把 `Error()` 字符串嵌进新错误，原错误的结构信息就断了。用 `%v` 的正当场合：只是想给错误加人话上下文、要打日志给人看、或在系统边界（RPC/IPC/存储）把领域错误翻译成新错误；用 `%w` 的前提是「调用方确实该拆开看」。`errors.Unwrap` 一般别直接用——它对付不了 multi-error。
- **加信息时别重复底层错误已经说的**：`os.Open` 自己就会带上路径，再包一层 `fmt.Errorf("could not open %s: %v", path, err)` 会拼出 `could not open settings.txt: open settings.txt: no such file or directory`。同理，**别用「failed to」「couldn't」「unable to」这类停用词**——它们不提供信息，还会叠成 `failed to X: failed to Y: failed to Z: error` 那种链。一个函数做了几件事时，说清**是哪一件**失败了（`load certificate` / `verify signature from %s`），而不是笼统的「失败了」。
- **同一函数里做的事多于一件**时，错误串要能定位到具体那一步；只有一件事可做时，通常直接把 `err` 返回就好，不要包一层 `fmt.Errorf("failed: %v", err)`。
- 不要在库里打日志又返回 error（二选一，通常返回 error）。
- **需要调用方区分错误时，把错误做成有结构的**，别让人去 match 字符串。最简形式是不带参数的全局哨兵值：`var ErrDuplicate = errors.New("duplicate")`，调用方拿 `==` 直接比（未包装时）或用 `errors.Is`（包装后）。要带额外信息就给错误值加结构——`os.PathError` 就把出错路径放在字段里；项目里也可以自己做「错误码 + 详情串」的结构体，或者用 `status` 包配规范错误码。**不许**用 `regexp.MatchString` 之类去猜 `err.Error()` 的文本。
- **不要用「带内错误」**（返回 `-1`、`null`、空字符串表示失败）：调用方漏检就会把错误算到别的函数头上（`Parse(Lookup(key))` 报的是 Parse 错，其实是 key 不存在）。多返回值里加一个 `value, ok bool` 或 `value, err`，让漏检直接编译不过。
- `main` 与初始化代码里，该终止程序的错误可以考虑 `log.Exit`（不打栈）、「不可能发生」的 bug 用 `log.Fatal`。注意 `log.Exit` 直接 `os.Exit`，deferred 函数不会执行。
  - 这里的 `log` 指 Google 内部的 log 变体（开源对应 glog），没有 `log.Panic`。开源项目用标准库 `log`/`log/slog` 或 glog 时按各自 API 对应。
  - 不变量被破坏、状态已不可恢复时用 `log.Fatal` 而不是 `panic`——`panic` 的 deferred 函数可能死锁或进一步破坏状态。也别为了「别崩」去 recover panic，那会把坏状态传下去。

### 值与拷贝

- 传值优先，别为了「省几个字节」传指针。函数体里如果只用到 `*x`，参数就不该是指针（`*string`、`*io.Reader` 都是典型反面）。大结构体、以及会变大的结构体（尤其 protobuf message）例外，后者按指针传。
- **不要拷贝带指针接收者方法的类型**：`sync.Mutex`、`bytes.Buffer` 这类拷贝后行为会出乎意料。写 API 时如果结构体里有不该被拷的字段，就用指针收发。
- 值 vs 指针接收者：同一类型统一（要么全指针方法要么全值方法），选择依据是方法该属于哪个 method set。正确性优先于速度：
  - 切片接收者且方法不重切片/重新分配 → 值。
  - 方法要改接收者 → 必须指针。
  - struct 里有不可安全拷贝的字段（`sync.Mutex` 这类同步类型）→ 指针。
  - 「大」struct/数组 → 指针可能更省，但别拿性能当主要理由。
  - 字段里有指向可变对象的指针 → 优先指针，让「可变」这个意图显式。
  - 内建类型（整数、字符串）、map、func、channel → 值。
  - 小而天然是值类型的数组/struct（无可变字段、无指针）→ 值。
  - 拿不准就用指针。
- 别相信「传值 vs 传指针影响性能」的传说：编译器自有选择，真在意就先拿真实 benchmark 对两种写法各测一遍。
- 切片：`nil` 切片可直接 `append`，多数场景别用 `make([]T, 0)` 空初始化；返回零值时考虑返回 `nil`。
- **别设计出让调用方必须区分 `nil` 切片与空切片的 API**：两者在 `len`/`cap`/`range`/`append` 上行为一致，做区分只会埋细微 bug。判空统一用 `len(s) == 0`，不用 `s == nil`。
- 变量声明：零值就够用时别写多余的初始化（`var buf bytes.Buffer`，不是 `buf := bytes.Buffer{}`）；但复合字面量本身有意义时就直接写。给 slice 预估容量（size hint）能避免多次扩容。
- channel 参数要写明方向（`<-chan T` / `chan<- T`）。

### 接口与泛型

- 接口在**使用方**包里定义（依赖倒置），只包含真正用到的方法；生产者包只有在「接口就是产品」（通用协议）时才导出接口。
- 接口越小越好；使用方定义，让生产者返回具体类型（「接受接口，返回具体类型」），调用方拿到具体类型才有全部方法。
- 别为了抽象或测试包一层接口包住 RPC client，也别为了让测试好写就导出「后门」或 test double 实现。测试不可行时，把测试专用配置/替身放独立包。
- 泛型：能提升清晰度就用，别为了通用而通用。只有一种实例化类型时别上泛型；也别用泛型造 DSL 或错误处理框架。导出泛型 API 要配可运行示例。

### 并发

- goroutine 生命周期必须有明确的退出条件与等待机制，别泄漏。
- **优先同步函数**：直接返回结果、返回前把回调/channel 操作做完。需要并发让调用方自己开 goroutine——反过来很难摘干净。
- 别用 `init()` 做实际工作；程序初始化显式写在 `main`。

### 其它

- 别用 `type` 别名做兼容层，除非确有迁移需要（用 `type T1 T2` 定义新类型）。
- `Must` 系列（`MustParse`、`regexp.MustCompile`）只在启动/包级初始化时用，失败即 panic。测试里也可以用（用 `t.Fatal`）。
- 打印字符串用 `%q`，不要手工拼引号：空串和不可见字符只有 `%q` 才看得出来。
- 需要密钥、随机 token 时用 `crypto/rand` 的 `Reader`，**绝不用 `math/rand`**（未播种完全可预测，播种也只有几位熵）。要文本就转 hex 或 base64。
- `context.Context` 永远是第一个参数，测试辅助函数也一样。不要往结构体里塞 context，也不要自造 context 类型。
  - 例外来源：HTTP handler 用 `req.Context()`、流式 RPC 用 stream 的 `Context()`、测试用 `(testing.TB).Context()`、其它入口用 `context.Background()`。
  - 调用链中间**不要**自己造 base context；测试里优先用最内层 `(testing.TB).Context()`。注意它会在 `t.Cleanup` 之前被取消，清理阶段要用 `context.Background()` 或 `context.WithoutCancel`。
- `flag` 只允许在 `main`（或等价物）里定义；库不通过命令行配置自己。flag 名用 snake_case，存它的变量用 camelCase（`pollInterval = flag.Duration("poll_interval", ...)`）。flag 变量单独放一个 `var` 块。
- 日志用项目约定的 log 库；无格式化需求时用 `log.Info(v)` 而不是 `log.Infof("%v", v)`。
- **冗长度日志要小心开销**：约定 `V(1)` 少量附加信息、`V(2)` 更多追踪、`V(3)` 大块内部状态。`log.V(2).Infof("%v", sql.Explain())` 会**在日志关闭时也算 `Explain()`**；要避免就用 `if log.V(2) { log.Infof(...) }`。
- 程序初始化阶段的错误（flag 解析、配置校验）往上传到 `main`，由 `main` 用 `log.Exit` 输出一条教人怎么修的消息——这里**不该**用 `log.Fatal`，栈回溯比不上一句可操作的提示。

## 包与 API 设计

- 包名与它提供的东西相关。判断名字好坏就看调用点：`spannertest.NewDatabaseFromFile(...)`、`io.SeekStart`、`elliptic.Marshal(...)` 不用看 import 也知道在干什么。
- 包大小：客户端会一起用的两个类型（需要互相交互才能发挥作用）放同一个包；实现强耦合的类型放一起，用未导出标识符耦合，别污染公开 API。反过来，概念上独立的就该拆小包——`bytes.Buffer`、`ring.New` 这种「包名 + 类型名」组合起来才有意义。
- 包内 godoc 一页能看完；构造函数与该类型排在一起，所以构造器返回的类型要和它相邻。

### 参数太多时

- **option 结构体**：把一批参数收进一个 struct，作为最后一个参数。字段名本身就成文档，默认值可以省略，调用点加字段不会破坏兼容。（只在导出函数里用导出 struct。）
- **变长 option**：导出返回闭包的 option 函数，传给 `...Option`。不需要配置时调用点零成本，option 可以被共享、累积、返回具名类型以便在 godoc 里分组。代价是代码量明显增加，收益不抵成本就用 option 结构体。
- 布尔开关参数能用 `enum` 替代就用 `enum`，让调用点自解释。
- 需要 `kubectl create` 那种子命令时：没有特别偏好就用 `subcommands`（最简单、最不容易用错），要更多功能再看 `cobra`。用 `subcommands` 时命令函数里拿 context 用传进来的那个参数，别自己 `context.Background()` 另起根；用 cobra 就用 `cmd.Context()`。CLI 与库代码分开，让 CLI 只是这个库的一个普通调用方。

### 字符串拼接

- 少量拼接用 `+`（最简单、不用 import）。
- 有格式化的复杂拼接用 `fmt.Sprintf`；输出目标是 `io.Writer` 时直接 `fmt.Fprintf`，别先拼字符串。
- 一点点累积构建用 `strings.Builder`（摊还线性；`+`/`Sprintf` 顺序拼是二次的）。
- 更复杂的模板用 `text/template` / `safehtml/template`。

### 避免遮蔽

`:=` 在**新作用域**里会给同名变量新建一个（shadowing），出块之后用的还是外层那个。想「有条件地改一下」时最常踩：

```go
// 错的：这个 ctx 出了 if 就没用了
if *shortenDeadlines {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()
}
```

同一作用域里 `:=` 是复用已有变量（stomping），那是可以的。

## 全局状态

- 包级可变状态是最后手段。优先级：函数参数 → 结构体字段 → 真正的全局。全局状态会让测试互相干扰、让并发推理变难。
- 需要提供「默认实例」时，用显式的 `New...()` 让调用方持有，不要藏在包里。
- 有全局状态时，检查清单：能否用参数替代？能否只在 `main` 里初始化？能否做成显式依赖注入？
- **试金石**：下面任一条成立就说明这套全局状态 API 不安全——互相独立的函数靠全局状态协作；独立测试用例通过全局状态互相影响；使用者想替换全局状态做测试替身；使用者得考虑初始化顺序（`init`、flag 是否已解析）。反过来，全局状态在逻辑上是常量、或只在 `main` 里改一次，通常可以接受。

## 测试

- 测试逻辑放 `Test` 函数里，用 `t.Run` 组织子用例。
- **表驱动测试**：同一套逻辑跑多个用例（比较输出、检查不变量）时用；结构体字面量里**写字段名**。
- **失败信息要能独立诊断**：不读源码也能知道错在哪。至少要说清：什么失败了、什么输入导致了失败。
  - 定位函数与输入：带上函数名、参数值。
  - **got 在 want 前**：`got %v, want %v`。
  - 结构体整体比较，别逐字段断言。
  - 比较稳定的形式（先排序/规范化，或只比关心的部分）。
  - 该继续跑就继续跑：同一用例里多个断言用 `t.Error`，别一错就 `t.Fatal`。
  - 用 diff 输出而不是两个大对象并排；细节层级按需。
- `t.Error` 用于继续执行有价值的场景，`t.Fatal` 用于后续断言无意义时。细看：`t.Fatal` 适合「测试准备失败，后面根本跑不了」；表驱动测试里整个 `Test` 函数的准备失败用 `t.Fatal`，而**单个表项**失败时——不用子测试就 `t.Error` + `continue`，用子测试（在 `t.Run` 里）就用 `t.Fatal` 结束当前子测试。
- 不许从别的 goroutine 调 `t.Fatal`（会漏跑清理）；用 `t.Error` + channel 回报。
- 测错误用 `errors.Is`/`As` 或比较错误码，别比错误字符串；确实要比字符串时注意包装后的前缀。
- 用真实传输层（真 HTTP、真文件），少 mock 内部实现：组件集成测试用生产客户端连测试替身服务端，比自己手写一个假客户端可靠得多。
- 复杂结构（切片、protobuf）用 `cmp.Equal` / `cmp.Diff` 比，别用 `reflect.DeepEqual`（它对未导出字段与实现细节敏感）。比较 protobuf 要传 `protocmp.Transform()`。`cmp` 是测试专用库，别在产物代码里用（它会在怀疑比较写错时 panic）。
- 测试准备昂贵、只对部分测试需要、且不用清理时，可以用 `sync.Once` 摊薄成本；要靠 context 的准备别这么干（第二个调用者没法等待可取消）。
- 给外部实现者提供校验设施（acceptance test）时，让 API 可扩展、把断言留在调用方，别把判定逻辑硬编码在 helper 里。
- **禁止自造断言库**：把校验和失败消息揉进一个 helper 里，通常会丢掉上下文、要么早退要么漏信息，还会让团队在多种风格间碎片化。就用 `if got != want { t.Errorf(...) }`。
- **子测试名当标识符而不是散文**：要能在日志里读、也能在 `-run`/`--test_filter` 里敲。空格会被替换成下划线，非打印字符会被转义，**斜杠尤其有害**（过滤器的分隔符，`Time/New_York` 这种名字会让过滤失效）。要长描述就放到单独字段里，用 `t.Log` 或拼进失败消息。
- 测试辅助函数里失败要报出**调用者**的位置与参数，必要时用 `t.Helper()`。
- 整包测试都需要同一份昂贵准备、且需要 teardown 时才自定义 `TestMain`（通常只有功能测试这么做）；能用普通辅助函数或 `sync.Once` 摊薄就别上 `TestMain`。写的时候把准备与清理放进单独的 `runMain(ctx, m)`，让 `defer` 生效——`TestMain` 里的 `os.Exit` 不会跑 `defer`。回到调用点后的清理：`t.Cleanup` 优先。
- 用例之间要尽量自洽；至少要把自己改过的全局状态复原。改环境变量用 `t.Setenv`，要临时目录用 `t.TempDir`。
- setup 代码尽量贴近具体用例，别做成全局大预备。测试包一般与被测包同名（黑盒测试用 `foo_test`）。
- 测试文件叫 `foo_test.go`，与 `foo.go` 放一起。
- **测试替身与 helper 包**：接口里的 stub 实现按「替身的行为」命名而不是按「它是什么」命名——`AlwaysCharges`/`AlwaysDeclines` 比 `StubCreditCardService` 更能说明用例要什么。如果替身只有一种行为，那它其实不是替身，直接给它一个真实名字。共享的测试工具放单独的 `testonly` 包（在测试代码里引用），别开个 `utility` 包什么都往里塞。
- 给被测包用的 helper 除非名字已经很清楚，否则放进 `testonly` 包；`testonly` 里的代码只允许测试依赖。
- 写测试专用校验 API 时，让它可扩展（接受 option/回调），不要把断言硬编码在 helper 里。

## 提交前自查

- `gofmt -s -l .` 无输出，`go vet` 干净。
- 导出项都有 doc comment，且以名字开头；可运行示例在 `*_test.go`。
- 没有 `Get` 前缀、没有 `MAX_LENGTH`、没有 `this`/`self` 接收者、没有多余下划线。
- import 四组齐全、顺序正确，没有 `import .`，`import _` 只在 main/测试里；proto 的 message 与 stub 单独一组放最后。
- 错误都处理了，包装时带 `%w` 且放在末尾，错误串不大写不加句点；没有「failed to」这类停用词，也没重复底层错误已带的信息；`%w`/`%v` 选得对（要拆错误链才用 `%w`）。
- 需要调用方区分的错误做成了哨兵值或结构化错误，没拿字符串匹配猜错误类型。
- `context.Context` 是第一个参数，没塞进结构体，没自造 context 类型。
- 没有拷贝 `sync.Mutex`/`bytes.Buffer` 一类不该拷贝的类型。
- 随机数用 `crypto/rand`；字符串打印用 `%q`。
- 测试失败信息能独立诊断（got/want 齐全），没有自造断言库；复杂结构用 `cmp`/`protocmp` 比。
- 冗长日志没在关闭时白算参数；初始化错误走 `main` + `log.Exit`。
- 没有「带内错误」（返回 `-1`/空串表示失败），都改成多返回值。
- 函数签名、`if`、`for`、`switch` 没为行宽硬折行；跨包 struct 字面量都写了字段名，多行字面量闭括号与开括号同缩进。
- 判空切片用 `len(s) == 0`，没有让调用方区分 `nil` 与空切片。
- 同一类型的方法接收者全值或全指针，且按上表选型。
- 子测试名能当过滤条件用（没有斜杠、不写长句）；`TestMain` 只有确有必要时才用，且 `defer` 能生效。
- 缩略语按表大小写（`iOS`/`gRPC`/`DDoS` 导出时整体统一成 `IOS`/`GRPC`/`ddos`）；常量不是 `MAX_LENGTH` 风格。
- 注释没挤成超长单行；看着像常见写法其实不是的地方（如 `err == nil`）加了提示注释。
- 测试里改了环境变量用 `t.Setenv`、要临时目录用 `t.TempDir`；替身按行为命名，共享测试工具在 `testonly` 包里。
- 判断错误用 `errors.Is`/`errors.As`，别比错误字符串。
- 规范没覆盖的地方，跟同文件/同包已有写法一致（「本地一致性」）；但行宽限制、断言式测试库这类**不能**当本地风格。
