# Verilog / SystemVerilog Style Guide

上游：<https://google.github.io/styleguide/verilogguide.html>

## 用哪种 Verilog

- 新代码用 **SystemVerilog**；老代码维护可以沿用 Verilog-2001。
- 优先可综合子集；验证代码可用完整 SystemVerilog/UVM。
- 用 lint 工具（Verible `verible-verilog-lint` / `verible-verilog-format`）兜住机械问题。
- 规范化只是默认值，项目可以定自己的规则，但要写下来、全项目一个样——个人不许搞一次性方案。
- 跨项目复用的通用 RTL 叫 reusable IP，标准比一次性代码更高。
- 命名与注释用包容性语言：不用 `master`/`slave`、`blacklist`/`whitelist`、`redline`；非特指某人时用性别中立表达。

## 文件约定

- 文件扩展名：`.sv`（SystemVerilog 源）、`.svh`（被 include 的头）、`.v`（Verilog-2001）、`.vh`。
- 一个文件只声明一个设计元素（一个 module 或一个 package）。
- 文件名用 `snake_case`，与其中模块/包名一致，且要能看出是 Verilog 方言（`interconnect.sv`，不是 `interconnect`）。两个特殊文件名：`[design]_top.sv`（顶层）、`[design]_pkg.sv`（设计包）。
- **每个文件开头必须有头注释**：这个设计元素解决什么问题，以及不显然的操作理论。

```systemverilog
// A quick description of the design element goes here. What its intent is,
// and a general theory of operation.

module my_module #(
    parameter int Width = 80,
    parameter int Height = 24
) (
    input logic clk,
    input logic rst,

    input  logic [Width-1:0]  in_data,
    input  logic              in_valid,
    output logic              in_ready
);

  ...

endmodule
```

- 生成代码必须连同输入与脚本一起提交，生成器要幂等可重复，产物同样要符合本规范。

## 格式

- **行宽 100 字符**。
- **缩进每级 2 空格，禁 Tab**。
- 所有成对关键字之间必须缩进一级（`begin`/`end`、`module`/`endmodule`、`package`/`endpackage`、`class`/`endclass`、`function`/`endfunction` 等）。
- `struct`/`union`/`enum` 的成员缩进 2 空格。
- 续行缩进 4 空格；或与起分组作用的开括号对齐（后者能提升可读性时）。
- 不留行尾空白；不留 Tab（用 expand 工具批量转）。
- 关键字与二元运算符两侧用空格分隔；括号内侧不留多余空格。
- 注释优先 `//` 风格；注释要讲**为什么**，不复述代码。
- **`begin`/`end` 只在整条语句能放一行时省略**；跨行必须包起来：

```systemverilog
// 需要 begin/end：跨行了
always @(posedge clk) begin
  q <= d;
end

// 例外：整条结构一行放得下，可以省
always @(posedge clk) q <= d;
```

- 模块头与实例的空白：`module my_module (`——模块名后一个空格；`module my_module #( ... ) ( ... )`——参数列表与端口列表之间也要空格；实例同理 `my_module #(...) my_module (...)`。
- **`begin` 必须跟在前面的关键字同一行并结束该行，`end` 必须另起一行；`end else begin` 写在同一行**（`end` 带标签时例外，其后 `else` 另起一行）。宏调用可能展开成多条语句，该包 `begin`/`end` 时务必包起来（`if`/循环体里尤其容易只控住第一条）。
- `case` 及其每一项同理：整项能放一行才可省 `begin`/`end`，跨行就必须在 case 表达式那行起 `begin`。
- 打包维度两侧各一个空格（`logic [7:0][3:0] data`、`typedef logic [31:0] word_t`），但**标识符与 unpacked 维度之间、多个维度之间不加空格**（`data[128][2]`、`some_array[]`、`some_map[addr_t]`、`some_q[$]`）。
- 相关的一组行（如同接口的信号声明）**推荐做表格对齐**，只许用空格，不许用 Tab。
- 换行时表达式续行缩进 4 空格；能提升可读性时也可与成组的开括号/花括号对齐，嵌套 struct 可与第一个成员名对齐。别的情况下少占行。换行处的运算符放行尾或行首都行，但同一文件要一致。
- 分支类预处理指令（`` `ifdef ``/`` `ifndef ``/`` `else ``/`` `elsif ``/`` `endif ``）一律顶格不缩进，即使嵌套；条件分支里的正文按「指令不存在」的样子正常缩进。非分支类指令跟普通代码一样缩进。
- 关键字两侧要有空白（语法不要求也要有）；行首关键字前、行尾关键字后、开括号后紧跟的关键字前不加。二元运算符两侧空格。
- 归约运算符紧跟在其它运算符之后时必须加括号隔离：`b & (&a)`，写 `b & &a` 既像打错也照样合法。
- 语义需要人想一下或查优先级表时就用括号把顺序写死。
- 文件（非空）每行都要以换行符结尾，包括最后一行；续行（`\`）**右对齐**——对齐到多行宏最右侧之后至少一个空格处（但不能超行宽），让人一眼看到宏的边界。
- 字符串字面量跨行时不能用反斜杠续行，用 `{}` 拼接：`$display({"a really long ", "long long quoted string"});`。
- 一行里多个项（逗号分隔）时逗号后必须有一个空格：`{addr, parity, data}`。
- 端口列表、参数列表竖排时每项一行，接口分组之间可用注释分隔：

```systemverilog
module fifo_controller (
    input logic clk,
    input logic rst,

    // writer interface
    input  logic [15:0] in_data,
    input  logic        in_valid,
    output logic        in_ready
);
```

- 带声明的端口/参数列表，**闭合括号单独一行、顶格**。
- 标签：**代码块标签**冒号前后各一个空格（`begin : foo` / `end : foo`）；**语句标签**冒号前不留空格、冒号后一个空格（`my_label: assert(ptr > 0);`）。
- `case` 项冒号前不留空白、冒号后至少一个空格；`default` **必须带冒号**。
- 参数化类型：**类型参数前加一个空格**（`my_fifo #(...)`、`class foo extends bar #(32, 8)`），但类型是**限定名（含 `::`）时不加**——`my_pkg::x_class#(8, 1)`、`my_class#(...)::type_id::create()` 都对，写成 `my_pkg::x_class #(8, 1)` 会截断对同一个符号的引用。
- 函数、任务、宏调用：名字与左括号之间**不许有空格**（`process_packet(pkt)`、`` `uvm_error(ID, "x") ``）。
- 嵌套三元表达式必须加括号（`cond_b ? (cond_a ? a_and_b : b_and_not_a) : state`）；不加括号时编译器只有一个解，人却会读错。
- 不保留注释掉的代码与不可达代码，历史交给版本库；确有意义就写清意图。

## 命名

- 默认全部 `snake_case`，例外见下表；外部库的标识符（如 UVM 的 `convert2string()`）可保持原名。

| 构造 | 风格 |
|---|---|
| `` `define `` 宏 | `ALL_CAPS` |
| 模块/类/接口的可调参数 | `UpperCamelCase`（历史原因允许 `ALL_CAPS`） |
| 常量 | `UpperCamelCase`；枚举常量例外，用 `kCamelCase` |
| 类型 `parameter` | `lower_snake_case_t` |
| struct / union 类型 | `lower_snake_case_t` |
| 约束 | `lower_snake_case_c` |
| 接口声明 | `lower_snake_case_if` |
| 枚举类型 | `lower_snake_case_t` 或 `lower_snake_case_e` |
| 芯片一级 IO | `UPPER_SNAKE_CASE` 或 `lower_snake_case` |
| 其余（模块/类/包、实例名、信号、genvar、标签、函数、任务、变量） | `lower_snake_case` |

- `UpperCamelCase` 的标识符里，数字之间可以用下划线分隔（`IndexedThing_5_12`）。
- 描述性优先；信号名不带无意义缩写，别为省横向空间牺牲可读性；描述性与可见范围成正比。
- 成组信号用共同前缀（AXI-S 一组：`foo_valid`、`foo_ready`、`foo_data`）。
- **跨层次同名**：连到实例端口的信号与该端口同名，这样直连信号在任何层次都叫同一个名字。例外：接到信号数组的某个元素、或把通用端口名映射成设计里更具体的名字（两个通用模块的 `requester_bus`/`completer_bus` 之间用 `foo_bar_bus` 连），例外时也要让映射尽可能无歧义。推论：信号含义变了就必须改名（`write_address` 在某一层是字节索引、在子模块里是字索引，就得叫 `write_byte_address`/`write_word_address`）。
- **多时钟模块**：每个端口与内部信号都必须带时钟域助记前缀，且与对应时钟名一致（`foo_clk` 域的信号都带 `foo_`）。异步复位也要按它所属时钟域命名。
- 源-目的前缀可选：`<src>_<dest>__`，`<src>` 是生产者/请求方，`<dest>` 是消费者/完成方。
- **流水线级前缀**：多级流水线给信号加 `p1_`、`p2_`、`p3_` 一类前缀，标明它属于哪一级——这样「某个只在这一级有效的信号被下一级误用」的 bug 一眼能看出。
- 后缀约定（**只有语义确实是那个意思才用**；多个后缀组合时按「内层语义修饰在前、外层时序修饰在后」排）：
  - 单位后缀：`write_byte_address`、`max_mibytes_per_sec`、`packet_size_beats`。
  - `_n`：低有效信号；`_n`/`_p` 成对表示差分对。
  - `_ready`、`_valid`、`_valid_next`：Ready/Valid 握手语义。
  - `_req`、`_ack`：Request/Acknowledge 语义。
  - `_next`、`_le`：寄存器的数据输入与 load-enable 输入。
  - `_d`：延迟一拍的信号副本；再延迟一拍用 `_d2`、`_d3`，依此类推。
  - `_sMpN`、`_uMpN`：定点数。
- 避免以下划线加数字结尾的信号名，避免用保留字当信号名。
- **时钟与复位固定叫法**：时钟 `clk`，同步复位 `rst`（高有效），异步复位 `arst`（高有效）。需要区分时可以加域前缀（`foo_clk`、`foo_arst`），低有效加 `_n`。
- 优先「正向使能」命名：`enable`/`EnableFoo` 而不是 `disable`/`DisableFoo`。布尔信号默认高有效，低有效必须带 `_n` 后缀且不推荐使用。
- 类型名：`struct`/`union`/`enum` 用 `typedef` 命名，`snake_case` 且以 `_t` 结尾（枚举也可 `_e`）。枚举常量用 `kCamelCase`。
- 约束名 `lower_snake_case` 加 `_c` 后缀。
- 模块实例名 = 被例化模块名 + 可选唯一后缀（字符串或数字），方便从综合报告、断言里反查模块；模块名太长影响可读性时可以按项目约定的规则缩写。**顶层模块**必须叫 `[design]_top`，**单测模块**必须以 `_test` 结尾（`dma_controller_test`）；模块名全小写，即使含专有名词。
- generate 块**必须命名**，且以 `gen_` 开头；if-generate 的每个分支、for-generate 的迭代块都要起名，这样不同工具下的层次信号名才一致。
- plusarg 名与被赋值变量名一致（忽略任一侧的前后缀），`lower_snake_case`；chip 一级 IO 可以 `UPPER_SNAKE_CASE`。

## 类型与信号

- 可综合代码用 `logic`（不用 `reg`/`wire` 混写，硬件建模时 `wire` 仅用于多驱动/连续赋值语义明确处）。
- 所有信号都要显式声明，不开隐式网。
- **不许给输入端口写默认值**（`input logic d = '0` 违规）：输入必须由实例化方驱动。输出端口赋常量表达式不算默认值，允许（`output logic q = '0`）。
- **常量声明的位置**：设计级常量用设计包文件里的 `parameter`，模块或类内部的常量用 `localparam`。常量名 `UpperCamelCase`（枚举常量除外，用 `kCamelCase`），且**必须显式写数据类型**——简单数值参数一律用 `int`（有符号整数），别用 `bit`/`logic`。魔法数字禁止。
- 宏名必须 `ALL_CAPS`（只用大写字母、数字、下划线）。全局宏要带项目/分组前缀加双下划线（`FOOBAR__DEBUG`）；只在局部用的宏名带单下划线前缀，且定义到 `undef` 之间不要 `include` 其它文件。宏名表达「正向使能」：`FOOBAR__PERF_COUNTERS` 优于 `FOOBAR__DISABLE_PERF_COUNTERS`。
- 模块参数用参数端口列表声明（`#(parameter int W = 8)`），**禁用 `defparam`**。
- packed 与 unpacked 维度语义分清，**数组/向量的上下界都必须非负**（`logic [14:0]` 对，`logic [13:-1]` 错）。**顺序**：位向量与 packed 数组**小端**——冒号左边的 MSB 下标必须 ≥ 右边的 LSB 下标（`logic [31:0]`）。unpacked 数组**大端**——冒号左边 ≤ 右边，零基数组写短形式 `[size]`（等价于 `[0:size-1]`）。整块赋值给 unpacked 数组是允许但不推荐的，packed/unpacked 混排极易把顺序写反，能按索引逐元素赋就逐元素赋。
- **多比特信号不进布尔上下文**：别让 `if (a)`、`a && !b` 之类把多比特隐式压成 1 比特（`!b` 也不等于 `~b`），显式写 `a != '0`、`b == '0`。一元归约（`|a`、`&a`）本身就在求 1 比特，可以直接用。
- **单比特信号做逻辑运算**用逻辑运算符（`&&`、`||`、`!`）而不是位运算符（`&`、`|`、`~`）。
- **整数类型的字面量可以省略位宽**：赋给 `bit`/`byte`/`shortint`/`int`/`integer`/`longint` 的常量不必写 `32'd5`，直接 `5`；窄于表达式宽度的字面量语言会自动补 0，lint 会在字面量超宽时报错。`'0`/`'1` 用来自动生成与上下文同宽的零与全一。位向量（`logic [3:0]`）仍要写精确位宽。
- **位宽溢出**：移位可能比操作数更宽，常量的位选/拼接往往比移位更能表达意图；加减与取负会因进位多出一位，赋值时静默丢进位是允许的例外（`assign abc_next = abc + 4'h1;`）。
- **`struct`/`union` 必须 `typedef` 具名**，不许匿名（匿名类型没法复用）；类型名只含小写字母数字下划线并以 `_t` 结尾。
- `union` 的成员名必须加 `as_*` 前缀，让类型转换式的访问一眼可辨（深层嵌套 struct/union 时尤其省事）。
- **`enum` 必须 `typedef` 具名**，且必须指定存储类型；可综合的枚举用四态类型（`logic`，不用 `bit`）。枚举值要全列。
- **向量 `typedef` 要克制**：只在多模块/多包广泛复用（如全局地址类型）时才定义；局部或一次性向量直接用原类型，别为它绕一层。
- **位宽必须显式**：数字字面量写全宽度（二进制要把所有位写出来，靠隐式零扩展会掩盖漏写某位的 bug）；**不要依赖隐式定宽子表达式**——自决定表达式的位宽反直觉（`a * b` 的结果是 `max($bits(a), $bits(b))` 位，`en_a << 4` 只比 `en_a` 宽一点点），需要特定位宽就显式转换（注意会截断）或拆成中间变量。
- **位切片只在真的取一部分时用**：`assign a[7:1] = 7'd5;` 可以；`assign a[7:0] = 8'd7;` 这种全宽切片是冗余的，还会盖掉 linter 的位宽告警。
- **有符号与无符号混算前必须显式转符号**：先用 `signed'({1'b0, incr})` 把无符号值转成有符号，否则 Verilog 会把整个表达式当无符号算——`logic signed [7:0] a = 8'sh80`（即 -128）加一个无符号 `incr = 1'b1`，不转的话结果是 `signed(129)` 而不是 `signed(-127)`。
- **有符号比较同理**：`signed_bar < unsigned_foo` 会把负值当大数，返回意外的 `false`；要写成 `signed_bar < signed'({1'b0, unsigned_foo})`。跟常量比时把常量写成显式有符号十进制（`'sd0`），别写裸 `0`——否则不同工具行为不一致。
- **有符号数做算术右移必须用 `>>>`**：`>>` 在最高位插 0，`foo >> 1` 会把 `signed(-128)` 变成 `signed(64)`，符号翻掉；`>>>` 才按符号位补齐。
- 关联数组**必须指定索引类型**，不许用 `[*]` 通配索引。

## 时序与组合逻辑

- 时序逻辑用 `always_ff`，组合逻辑用 `always_comb` 或 `assign`。
- `always_ff` 里用非阻塞赋值 `<=`；`always_comb` 里用阻塞赋值 `=`。不要混用。
- 每个 `always_ff` 只驱动一组时钟/复位一致的信号。
- 复位：同步复位或异步复位按项目约定，异步复位释放必须同步。
- **少用 latch，用触发器**。确实必须用 latch 时用 `always_latch` 而不是 `always`，且用非阻塞赋值。
- 组合逻辑覆盖所有分支，避免推断出 latch（`always_comb` + `default`）。
- **X 传播**：要么让 X 传下去，要么用断言抓住它，**不要静默把 X 压成 0/1**。逻辑运算与 `if` 里尤其注意。
- **可综合代码里不写 don't-care 赋值**（基于已知输入显式/隐式赋 `X`）——它会让 ECO 与逻辑等价检查变难。
- **三态只在顶层 IO 用**，不许用 `Z` 在片内做 mux 一类逻辑。
- `case` 用 `unique case`，且必须有 `default`；不许用能改 case 行为的 pragma。
  - 可综合 RTL 里所有 case 都建议加 `unique`（它会在仿真里插入断言，抓重复/缺项的错）。优先级编码用 `priority` 也行，但 `if-else-if` 链通常更好读。不可综合的代码可以不加。
  - `unique` 必须用对：未列举的取值会被综合当 don't-care，仿真与综合就对不上了。**`default` 是必须的**（即使所有取值都覆盖），否则在仿真里 case 表达式为 `X` 时不匹配任何项、退化成 latch。最稳的写法是在 default 里把所有输出赋成 `'X`，让 X 传下去。
  - 部分工具还不支持 SystemVerilog-2009 的 `unique0`，别用。
- **`casex` 禁用**：它把 `X` 也当通配符，是「对称通配」，最容易出事。需要通配时用 `casez`，且通配符写 `?` 而不是 `Z`（意图更清楚）；不需要通配就用普通 `case`。
- 位宽：所有运算显式位宽，注意隐式扩展/截断；有符号运算显式 `$signed`（或 `signed'`）。声明用 `int`/`integer` 一类四态整型时注意它至少 32 位，别拿它当小位宽信号的容器。
- 位切片与常量边界清楚，别用魔数下标。
- **可综合代码里不用 `#delay`**（包括 `#0`），设计按零延迟仿真写。不可综合代码里用了 `#delay` 就**必须写时间单位**（`#10ns`），只有 `#0` 例外。
- 不用 `alias` 语句（EDA 工具支持不可靠）；用端口连接，必要时用 `tran`。
- 不做递归例化（层次会无限展开）。
- 语义上要人回忆优先级表的地方一律加括号；归约运算符紧跟其它运算符时单独括起来（见「格式」）。

## 函数与任务

- 可综合 RTL 里默认用 `module` 封装行为；**`task` 不许出现在可综合 RTL**（testbench 里可以）。
- `function` 适合短小的单输出组合逻辑；`function` 内**不许推断 latch**。函数**必须显式写返回类型**，没有返回值的声明成 `void`，别靠默认的 1 比特隐式返回。
- 类外定义的 `function`/`task` 必须显式写 `static` 或 `automatic`，优先 `automatic`；可综合 RTL 里的函数必须是 `automatic`。
- 参数列表里**每个参数都要显式声明存储类型**（`task automatic foo(int a, int b)`）。
- 参数方向默认是 input；一旦给**任意一个**参数写了方向，就必须给**所有**参数写方向。

## 模块、包与接口

- 模块头用 Verilog-2001 的完整端口声明风格（端口名、类型、方向齐全），不用 Verilog-95 的列表风格。
- **时钟端口排在最前，随后是所有复位输入**。
- 模块实例用具名端口连接 `.clk(clk)`，不用位置连接，也**不许 `.*`**；端口顺序与被例化模块声明顺序一致。同名端口可写 `.clk,` 简写；**所有声明的端口都必须在实例里出现**——没用的输出显式空连（`.output_port()`），没用的输入显式接地（`.unused_input_port(8'd0)`）。
- 实例端口的**位宽必须精确匹配**，别靠隐式零扩展/截断；需要扩位就写出来（`.thirty_two_bit_input({16'd0, sixteen_bit_word})`）。
- 参数化实例一律用具名参数（`#(.Height(5), .Width(10))`），不用位置参数，也不用 `defparam`。
- 一个模块一件事；层次清晰，顶层只做例化与连线。
- **包名** `lower_snake_case`，只含小写字母数字下划线，且以 `_pkg` 结尾。
- **包之间不许循环依赖**（语言允许，但会破工具）。包 import 放在局部作用域（module/package 内），**不许 import 到全局作用域**；优先显式 import 单个符号，通配 import 只在确实提升可读性时用。
- `include` 只用于把片段文件 include 进 package 文件或代码片段；不要用它来做「单文件可独立编译」。要那样就靠排好序的编译文件列表 + MFCU 模式。**不许用 include guard**——上面这条规则已经保证了同一编译单元内不会重复展开。
- 全局宏文件（只放全局 `` `define ``）与 include 文件是两类东西：全局宏文件**不许**被 `` `include `` 进来，它靠编译器参数对所有源文件可见。
- **不推荐用 interface**：工具支持、全局作用域（改一处影响全部）、与顶层物理设计流程的交互（强制 bit-blast）、声明与例化的额外书写量都是实际问题，而 interface 的好处大多能用 struct 拿到。
- **不许用 `` `ifdef DISABLED `` 这类开关来禁用代码块**，也不许用 `` `ifdef <simulator> `` 包住功能 RTL（仿真器专用代码除外）。
- **不许写「裸」的生成块**：`begin ... end` 只能出现在 `for`/`if`/`case` 的 generate 构造里。模块体里凭空写一个 `begin assign foo = bar; end` 不合 LRM，某些工具能过、换了就不行。（普通「顺序块」是合法的，两回事。）
- **尽量不用 `ifdef`/`else`/`elsif`/`ifndef`**：它会伤覆盖率、造成仿真与综合不一致。多数场景用独立 source unit 或 generate-if 更合适。允许的例外：
  - `ifdef SIMULATION`（只用于区分仿真/综合，**不许**用它选 RTL 与行为模型）；
  - `ifdef ASSERT_ON`（断言宏的外层开关）、`ifdef FPV_ON`（形式验证专用）；
  - 仿真器专用代码：`VCS`、`INCA`、`XCELIUM`、`DSIM`，必须用来包住仿真器专用代码，且不许包住功能 RTL；
  - 技术实现切换：`EMULATION`、`FPGA` 一类（标准单元库、工艺、仿真加速器）。用这类 `ifdef` 时**必须**有描述默认实现的 `else` 分支，且每个技术分支都要有单测覆盖。
- 宏定义放全局宏文件（`*_defs.svh`），宏名全大写带项目前缀；标准宏优先复用，别自己另造一套：
  - `` `STRINGIFY(x) `` 把宏参数转成字符串。别自己用反引号加双引号拼接的办法实现——部分工具不支持。
  - `` `BOUNDED_LOOKUP(arr, idx) `` 做越界安全的下标取用：数组本身只有一个元素时返回 `arr[$high]`，越界返回 `'0`，否则丢高位后取元素。裸写 `arr[idx]` 越界会得到 `'X`。
  - `` `X_OF_TYPE(type) `` 造 `'X` 值：`type'({$bits(type){1'bx}})`。
  - 断言用现成宏（`` `ASSERT(name, prop, clk, rst) ``、`` `ASSERT_KNOWN(name, expr, clk, rst) ``、`` `ASSERT_STATIC(name, expr) ``）：并发断言里带 `disable iff` 与 `posedge clk`，静态断言在 elaborate 期检查参数。
- 编译失败用 `` `DIE("原因") `` 宏，而不是各种奇技淫巧——它不依赖任何宏文件，还能被不支持预处理的工具（代码搜索、IDE 大纲）解析。
- **不用**会让仿真与综合不一致的 pragma（`translate_off`/`translate_on`、`synthesis_off`/`synthesis_on`、`read_comments_as_hdl on` 一类）。
- 可综合代码里不用 `#delay`（见上）。

## 时序基准与状态机

- **timescale 每个项目统一一种写法**，由项目定死；个人不许自己搞一次性方案。需要时用 `timeunit`/`timeprecision` 声明，和 `` `timescale `` 一致，别一个文件两种。
- 状态机三件套：一个 `enum` 声明状态、一个组合块（`always_comb`）算下一状态与组合输出、一个时序块（`always_ff`）更新状态。状态描述注释写在 `case` 分支里，不写在 `enum` 上。
- reusable IP 要三种复位方式都能实现（同步复位、异步复位、配置期初始化），非首选方式可被关掉。

## 设计约定

- **流控统一用 Ready/Valid 语义**。没有流控的接口必须在注释里说明为什么不需要流控与背压。
- 用行业标准协议时沿用该协议的术语；自造协议里控制方叫 `requester`，服务方叫 `completer`。
- **CDC 同步器用现成库，不许自己写**。含 CDC 的模块要把每个时钟域的逻辑拆到独立子模块里；同一层次里不许既例化 CDC 又有该域的组合/时序逻辑。
- **寄存输出而不是输入**：模块边界寄存器优先放在输出侧。非平凡模块的输出没寄存时，必须在头注释里写清。顶层模块的输入输出都要寄存，以便布线。
- **顶层只做例化**：顶层不放逻辑与寄存器，只有子模块实例与简单的端口映射。

## 验证代码

- 断言用 `assert property` / SVA，别用 `$display` 当检查；断言写进 RTL 文件，紧贴相关逻辑。
- 断言表达的是**永远成立**的行为，不是「仿真时可能出现的错误条件」。
- 断言覆盖要求：块的所有输入端口（时钟、复位、test、debug、不受约束的数据端口除外）至少进一条讲协议的断言；所有输出端口（test/debug 除外）至少进一条讲功能与协议的断言；块内**每个综合出来的功能寄存器**都要落在某条断言的影响锥里，且与断言相距不超过三级静态逻辑；重要的端到端行为、性能下限也要有断言（必要时加性能统计的 debug 逻辑）。
- 断言式 monitor 用 `bind` 挂在待测模块上；给全是输入端的模块做 bind 时可以用 `.*` 隐式端口声明（例化端口里不许用 `.*`，两处规则不同）。
- **不用 `program`/`endprogram`**——它给人虚假的安全感。避免 DUT 竞争用 `module` + clocking block。
- `wait fork` / `disable fork` 必须放在隔离用的 `fork ... join` 块里，否则会等/杀掉不相关的 fork。
- 不许对有用返回值的调用做 void cast（`void'(randomize(...))`、`void'(uvm_config_db#(...)::get(...))`、`void'(uvm_hdl_read(...))` 都不行），要检查返回值。
- plusarg 必须带值（`+en_foo=1`），不许用 `$test$plusargs`，要用 `$value$plusargs`。
- 打印数字时**带上进制前缀**（`4'hF`、`8'd12`、`0b1010`），别让人猜；字符串类型格式化用 `$sformatf()`，别用 `$display()` 格式化 `string` 变量（各仿真器对 `$display` 处理 string 的语义不一致）。`$display` 里格式化**字符串字面量**是允许的。
- 能用 `foreach` 就用 `foreach`（比 `for (int i = 0; i <= size; i++)` 这类少写错边界的循环安全）。
- **断言里不许放有副作用的表达式**：最典型的是 `assert(item.randomize() with {...})`——断言被 `$assertoff`/`$assertkill` 关掉后，表达式根本不求值，对象就没随机化。要先赋值再断言：

```systemverilog
ret = item.randomize() with {<constraints>};
assert (ret);
```

  同理别在断言里调有副作用的函数。
- **禁用这些系统任务/函数**：
  - `$psprintf` —— 不在语言参考手册里，用 `$sformatf`。
  - `$random` 与 `$dist_*` —— 不属于 SystemVerilog 随机稳定性模型，会破坏仿真可复现性，用 `$urandom` 或 `randomize()`。
  - `$srandom` —— 非标准，用 `process::self().srandom()`。
- UVM 几条硬规则：
  - 日志**只用** `` `uvm_info(ID, msg, verbosity) ``、`` `uvm_error(ID, msg) ``、`` `uvm_fatal(ID, msg) ``；不要直接调 `uvm_report_*` 一类底层函数（宏才能统一控制 verbosity、时间戳、组件标识）。
  - **不用 `` `uvm_warning ``**：消息要么是信息（info），要么是需要处理的问题（error/fatal）。建议把基础设施配置成把 warning 当 error。
  - UVM 宏调用**不加分号**。
  - 覆写 phase 方法时必须调 `super.<phase_name>(phase)`（基类就是直接继承 UVM 组件的除外）。
  - 对象与组件用 `create()` 工厂方法建，不要直接 `new()`；用 `type_id::create()` 时那个字符串名字参数必须与接收它的变量名一致。
  - 派生自 `uvm_object` 的类，构造器参数 `name` 默认值为 `""`；派生自 `uvm_component` 的类，构造器**不许**写默认值。
  - `run_test()` **不许传参数**，用 `+UVM_TESTNAME=<test>` 指定测试。
  - `randomize() with {}` 这类调用要检查返回值，别 `void'()` 掉。
- 断言库能统一实现就用现成的，别各处自己造一套宏（如 `` `ASSERT(name, prop, clk, rst) ``、`` `ASSERT_KNOWN ``）。
- 单测模块名以 `_test` 结尾（`dma_controller_test`）。共享库与 reusable IP 要求穷尽覆盖每个特性；其余设计块至少要过「designer test」三关：能 elaborate 且过 lint、复位后输出上没有 X、至少发一笔事务并正确观测到。
- 测试与设计分离，testbench 不进综合。
- 其余不可综合的系统任务/函数按项目 lint 规则处理。

## 提交前自查

- 行宽 100、缩进 2 空格、无 Tab、无行尾空白；跨行的 `begin`/`end` 都在，`end else begin` 同行。
- 文件每行（含最后一行）以换行符结尾；模块头/实例的名字与列表之间都有空格。
- 打包维度两侧有空格，维度之间与标识符后没空格；相关行做了空格对齐（没用 Tab）。
- 分支预处理指令顶格，正文正常缩进；归约运算符都加了括号隔离。
- 没拿反斜杠续接字符串字面量（用 `{}` 拼接）；逗号后都有空格。
- 文件有头注释，一个文件一个设计元素；扩展名正确。
- 时序 `<=`、组合 `=`，组合逻辑无 latch；X 没被静默压掉，可综合代码无 don't-care、无 `#delay`。
- 有符号与无符号混算/比较都显式 `signed'` 转过；有符号数右移用的是 `>>>`。
- 信号带时钟域前缀（多时钟时），后缀语义正确；`clk`/`rst`/`arst` 命名规范。
- 类型都 `typedef` 具名（`_t`/`_e` 后缀），枚举指定了四态存储类型，位宽全部显式。
- 端口与实例用具名连接，位宽外部显式无隐式截断；模块头时钟在前、复位紧随。
- 包名带 `_pkg`，无循环依赖，没有全局 import；`include` 只用于 include 片段或包。
- generate 块都带 `gen_` 前缀，实例名以模块名开头；没有裸的 `begin...end` 生成块。
- 断言里没放 `randomize()` 或任何有副作用的调用；能 `foreach` 的地方没写手算边界的 `for`。
- timescale 用项目统一写法，没自造；状态机是三件套结构。
- 没有 `program` 块，没有 `$psprintf`/`$random`/`$dist_*`/`$srandom`，没有 `alias`，没有 `[*]` 关联数组。
- 没有 `casex`；用 `casez` 的地方通配符写 `?`；`unique case` 都有 `default` 且 default 里把输出置 `'X`；`case` 项与 `default` 的冒号前后空白对。
- 多比特信号没进布尔上下文（都显式 `!= '0`）；单比特逻辑运算用 `&&`/`||`/`!`；packed 小端、unpacked 大端、下标都非负。
- 端口没写默认值，实例端口位宽精确匹配、没用的端口显式空连/接地，参数用具名；没做递归例化。
- UVM 只用三个日志宏、宏调用不带分号、phase 里调了 `super`、组件走 `create()`、`run_test()` 没传参。
- 没有注释掉的死代码；宏续行右对齐；标签与调用的冒号/括号空白对。
- 没有 `defparam`；宏名 `ALL_CAPS` 且带前缀；标准宏（`STRINGIFY`/`BOUNDED_LOOKUP`/`X_OF_TYPE`/`ASSERT*`）都复用了现成的；`ifdef` 只在允许的例外里用，且技术切换有 `else` 分支与单测。
- 函数有显式返回类型或 `void`；`timeunit`/`timeprecision` 与项目 timescale 一致。
- 该加括号的地方（优先级、归约运算符邻接）都加了。
