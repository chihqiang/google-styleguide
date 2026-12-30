# Python Style Guide

上游：<https://google.github.io/styleguide/pyguide.html>

## 硬指标

- 行宽 80 字符。例外：长的 import、注释里的 URL/路径/长 flag、不含空白的长字符串常量（URL、路径）、`# pylint: disable=` 行。
- 缩进 4 空格，禁止 Tab。
- 不用反斜杠续行，用括号内的隐式续行。
- 语句结尾不加分号。一般一行一条；测试与动作能塞进一行且整行放得下时可以写 `if foo: bar(foo)`，但**绝不能**带 `else`，`try`/`except` 也永远不行。
- 文件名 `.py`，不许出现连字符。
- 空行：模块级定义（函数、类）之间**两个空行**；方法之间、类 docstring 与第一个方法之间**一个空行**；`def` 行后面不空行。函数内部按需用单个空行分组。
- 括号要克制：元组外层的括号可加可不加；`return` 和条件语句里**不加**多余括号（除非用于隐式续行或表达元组）。

## 空白与对齐

- 括号内、方括号内、花括号内两侧不加空格：`spam(ham[1], {'eggs': 2}, [])`。
- 逗号、分号、冒号**前**不加空格，**后**加一个空格（行尾除外）。
- 调用、索引、切片的开括号前不加空格：`spam(1)`、`dict['key']`，不写 `spam (1)`、`dict ['key']`。
- 赋值、比较（`== < > != <= >= in "not in" is "is not"`）与布尔运算符（`and or not`）两侧各一个空格；算术运算符凭判断。
- 关键字参数传参与默认值定义里 `=` 两侧**不加**空格，**唯一例外**是同时写了类型注解时加空格：

```python
Yes: def complex(real, imag=0.0): ...
Yes: def complex(real, imag: float = 0.0): ...
No:  def complex(real, imag: float=0.0): ...
```

- 不要用空格做垂直对齐（`: `、`#`、`=` 都一样），维护成本太高。
- 不留行尾空白。

## 换行与缩进

- 隐式续行（括号里）两种排法都行：
  1. 与开括号**对齐**；
  2. **悬挂缩进 4 空格**，且第一行括号后不写内容。

```python
Yes: foo = long_function_name(var_one, var_two,
                             var_three, var_four)

     foo = long_function_name(
         var_one, var_two, var_three,
         var_four)
```

- 闭合括号可以跟在最后一个元素后面，也可以单独一行（单独一行时与开括号所在行同缩进）。
- 第一行写了一半就折行、悬挂缩进 2 空格，都不行：

```python
No:  foo = long_function_name(var_one, var_two,
         var_three, var_four)

     foo = long_function_name(
       var_one, var_two)
```

- **尾逗号**：最后一个元素与 `]`/`)`/`}` 不在同一行时建议加；单元素元组必须加。Black/Pyink 会把带尾逗号的容器排成一行一个。

```python
Yes: golomb4 = [
         0,
         1,
         4,
         6,
     ]

No:  golomb4 = [
         0,
         1,
         4,
         6,]
```

## 语言规则

### Lint 与格式

- 用 pylint（仓库根有 `pylintrc` 就跟着走），并跑 Black 或 Pyink 自动格式化。
- 抑制告警必须窄范围（优先行尾注释），用符号名（`# pylint: disable=invalid-name`）而不是编号；新写法是 `disable`，不用过时的 `disable-msg`。理由不明显时补一句说明，这样以后能搜出来复查。
- 用不上的参数：优先在函数开头 `del` 掉并加注释（`del beans, eggs  # Unused by vikings.`）；用 `_` 或 `unused_` 前缀也可以但不鼓励——那会破坏按关键字传参的调用方，也没真正保证参数没用上。

### 嵌套类与函数

闭包捕获局部变量时（且捕获的不是 `self`/`cls`），嵌套的局部函数或类完全可以用；内部类也没问题。**但别为了把函数藏起来而嵌套**——在模块级加 `_` 前缀就好，测试还能访问到。嵌套函数与类没法直接测试，嵌套太深也不好读。

### Import

- 只 import 包和模块，不 import 单个类或函数。例外：`typing`、`collections.abc`、`typing_extensions` 里为静态分析与类型检查而用的符号，可以从模块里直接 import。
- `import x`；`from x import y`（`x` 是包前缀，`y` 是模块名）；`from x import y as z` 仅在重名、名字过长或过于通用时用。
- `import y as z` 只在 `z` 是标准缩写时用（`import numpy as np`）。
- 不用相对 import，一律写全包路径。用模块的**完整包路径**导入，别假设主程序所在目录在 `sys.path` 里——`import jodie` 应当被理解为第三方或顶层包 `jodie`，而不是同目录的 `jodie.py`。
- 一行一个 import（`typing`、`collections.abc` 的多符号导入是例外）：`import os, sys` 不行。
- 位置：模块 docstring 之后、模块级变量与常量之前。
- 分组从最通用到最不通用，各组之间空一行：
  1. `from __future__ import ...`
  2. 标准库
  3. 第三方包
  4. 代码仓库内的子包（应用自身的同顶层包导入已不再特殊对待，按普通子包处理）
- 组内按模块完整包路径**忽略大小写**做字典序。

### 异常

- 用内置异常表达对应语义：违反前置条件用 `ValueError`。
- `assert` 不许承担控制流或校验职责——代码不依赖 `assert` 结果才允许用（去掉 `assert` 程序仍正确）。pytest 里 `assert` 是例外。
- 自定义异常要继承已有异常类，名字以 `Error` 结尾，别重复命名（`foo.FooError` 错）。
- 禁 `except:` 裸捕获，禁捕 `Exception`/`StandardError`，除非是重新抛出或在隔离点记录后吞掉。
- `try` 块要小：块越大越可能掩盖真正的错误。
- 清理逻辑放 `finally`。

### 全局状态

避免可变的全局状态。模块级常量可以，模块级可变对象不行。

### 推导式与生成器

- 推导式可以用，但**不允许多个 `for` 子句或多个过滤表达式**；为可读性优化，别为简洁牺牲可读性。
- 简单场景用生成器（`yield`）替代手写迭代器类。
- 支持默认迭代器的类型（list、dict、file）直接用默认迭代器与运算符，别写 `for k in d.keys()`、`for line in f.readlines()` 这种；优先这些方法而不是返回列表的方法，但**别边迭代边改容器**。
- 简单场景可以用条件表达式（`x if cond else y`），前提是三段各自都能放在一行；稍微复杂就写完整 `if`。嵌套条件表达式别写。
- lambda 可以用，但只用于单行表达式；函数体跨多行或超过 60~80 字符就改成普通嵌套函数。常见的小操作别写 lambda，直接用 `operator` 模块的函数（`operator.mul` 优于 `lambda x, y: x * y`）。
- 优先生成器表达式与推导式，代替 `map()`/`filter()` 配 `lambda` 的写法。

### 别用「高级特性」

自定义元类、访问字节码、运行时编译、动态继承、对象重新挂父类、import hack、`getattr()` 一类反射、改系统内部结构、用 `__del__` 做清理——这些一律避免。它们让代码更难读、更难调，收益通常只是「写的时候短一点」。

例外：标准库里内部用了这些特性的模块可以正常用（`abc.ABCMeta`、`dataclasses`、`enum`）。

### 装饰器与作用域

- 装饰器有明显好处时才用。**避免 `staticmethod`**（只有为对接既有库的 API 非用不可时才用），`classmethod` 也少用。
- 装饰器本身**别依赖外部资源**（文件、socket、数据库连接）——它可能在 import 期就求值，那时 `pydoc` 之类工具也在跑；带合法参数的装饰器要保证各种情况下都成功、行为正确。
- 词法作用域可以放心用。

### 默认参数与属性

- 默认参数值不许是可变对象（`[]`、`{}`）。
- `@property` 要用 `@property` 装饰器做；手写 property descriptor 算高级特性。property 的行为必须符合普通属性访问的预期。别用 property 实现子类将来想覆写扩展的计算——继承加 property 的行为不显然。
- 访问器只在**存取本身有实际行为或成本**时才写（现在或有理由预期将来如此）。如果一对 getter/setter 只是读写一个内部属性，就把属性改成 public，别包一层；如果 set 会作废/重建别的状态，才用 `set_foo()`——函数调用本身就在提示「这里可能有名堂」。逻辑简单时也可以用 `@property`，或重构到不再需要访问器。
- 取名按命名规范：`get_foo()`、`set_foo()`。
- 以前能通过属性访问的，改成 getter/setter 后**不要**再把它们绑回属性名——旧写法的代码应当直接报错，让调用方意识到复杂度变了。

### 真值判断

- 用隐式布尔：`if not x:`、`if seq:`，别写 `if len(seq) == 0` 或 `if x == False`；**永远别拿布尔变量跟 `False` 用 `==` 比**。经验法则是「空」即假：`0`、`None`、`[]`、`{}`、`''` 在布尔上下文里都是假。
- 判断 `np.array` 是否为空用 `.size` 属性（`if not users.size`），别用 `len()`。
- 唯一该显式比较 `None` 的地方：`if x is None:` / `if x is not None:`。

### 线程

- **不要依赖内建类型的原子性**。dict 之类看起来操作是原子的，但 `__hash__`/`__eq__` 用 Python 方法实现时会破坏这个假设；变量赋值同样不能赖。
- 线程间传数据首选 `queue.Queue`；否则用 `threading` 模块的锁原语，**条件变量优先用 `threading.Condition`**，别自己拿低层锁写轮询。

### 字符串与格式化

- 格式化用 f-string、`%` 或 `.format()`，参数全是字符串也一样。单次 `+` 拼接可以，**别用 `+` 做格式化**（`first + ', ' + second` 错）。
- **循环里别用 `+`/`+=` 累加字符串**：可能是二次复杂度（CPython 某些情形会优化，但那是实现细节）。改成收集到 list 最后 `''.join(...)`，或写进 `io.StringIO`。
- 引号在文件内保持一致（选 `'` 或 `"`，别混）；字符串里有引号时用另一种引号避免转义。
- 多行字符串优先 `"""` 而非 `'''`（docstring 必须 `"""`）。多行字符串不跟随代码缩进，需要去缩进时用 `textwrap.dedent()`，别手工对空格。

### 日志

- 用带 `%` 占位符的日志函数时，**第一个参数必须是字符串字面量**（不能是 f-string），参数跟在后面传：`logging.info('TensorFlow Version is: %s', tf.__version__)`。
- 理由有两条：有些实现会把未展开的模板串当可查询字段收集；另外不会为「根本没有 logger 输出」的消息白做字符串渲染。

### 错误信息

错误信息（异常消息、给用户看的提示）要满足三条：

1. 精确匹配实际的错误条件，别猜原因。
2. 插值部分要一眼能认出是插值。
3. 便于自动化处理（可以 grep）。

```python
if not 0 <= p <= 1:              # 好：NaN 也能被抓住
  raise ValueError(f'Not a probability: {p=}')
```

反例：`if p < 0 or p > 1` 漏掉 `float('nan')`；把「目录已删除」写死成失败原因（实际可能因为别的原因失败）；把变量值直接拼进句子导致 `workdir='deleted'` 时出现「The deleted directory could not be deleted.」。

### 资源关闭

- 文件、socket、数据库连接、`mmap`、`h5py` 文件、matplotlib figure 这类有状态资源，用完**显式关闭**（`with` 优先）。留着不关会耗掉文件描述符等有限资源。

### 现代 Python

- 需要新版本语义时用 `from __future__ import ...` 逐文件开启。

### 类型注解

- 新代码与被改动的代码要加类型注解，公开 API 必须完整。
- 用现代写法：内建泛型（`list[str]`）、`X | None`。`None` 是合法类型，参数可为 `None` 就必须标出来，别指望 `a: str = None` 被推导成 `str | None`。
- `self`、`cls` 一般不注解；确实需要正确类型信息时用 `Self`。`__init__` 返回值不用标。
- **参数可以为 `None` 就必须标**：`NoneType` 在类型系统里是一等类型，`None` 只是它的别名。新代码用 `X | None`（3.10+），老代码 `Optional[X]`/`Union[X, None]` 也行；**别指望** `a: str = None` 被推导成 `str | None`。
- 类型变量（`TypeVar`、`ParamSpec`）要起描述性名字，除非它既不可见也不受约束（那种才能叫 `_T`、`_P`）。受约束的写 `AddableType = TypeVar("AddableType", int, float, str)`，带上界的写 `AnyFunction = TypeVar("AnyFunction", bound=Callable)`。
- 文本数据用 `str`、二进制用 `bytes`；别再用 `typing.Text`（那是 Py2/3 兼容遗产）。一个函数里几个字符串类型始终是同一个类型时（如返回类型与入参同型），用 `AnyStr`。
- 测试模块不要求模块级 docstring；`unittest.TestCase` 的子类不要求类 docstring，其中的 `test_` 方法也不要求方法 docstring。
- 类型实在表达不出来时用 `Any`（并尽量说明为什么）。
- 前向引用：用 `from __future__ import annotations`，或把类型写成字符串。
- 长签名：参数一行一个，最后一个参数后加逗号，让返回类型也独占一行；闭括号与 `def` 对齐。
- 类型太长先给类型起别名，最后一招才在冒号后折行并缩进 4 空格。
- 类型别名：名字 `CapWords`，只在模块内用就加 `_` 前缀；必须标成 `typing.TypeAlias`（跟普通全局变量区分）。**别拿类型别名替代 `from x import SomeSymbol`**（那样的 import 本来就不允许）。
- 类型注解尽量写在源文件里；只有第三方模块或扩展模块的注解可以放在 `.pyi` 存根里。用 pyrefly 一类工具在构建期做类型检查。
- 忽略类型检查用 `# type: ignore`，尽量窄到单行；能指定具体错误码就别一把梭。
- 带类型的列表只能装一种类型：`list[int]`；元组 `tuple[int, ...]` 是同构，`tuple[int, str, float]` 是定长异构（常作返回类型）。
- 泛型类型在参数表里要把类型参数写全，否则那些参数会被当成 `Any`。
- **注解函数签名时优先抽象容器类型**：`collections.abc.Sequence` 优于 `list`。要用具体类型时优先内建泛型（`tuple`）而不是 `typing.Tuple` / `typing.List` 这类别名。
- `typing` / `collections.abc` 里的符号**直接导入符号本身**（允许一行导入多个），并且把它当作关键字看待——别在自己代码里重定义同名符号；撞名时 `from typing import Any as AnyType`。
- 只在类型检查需要、运行时必须避免的导入才放进 `if TYPE_CHECKING:` 块（这是下策，优先重构让顶层导入可行）。块里只放纯类型用途的实体（含别名），引用它们时写成字符串；块紧跟普通 import 之后，内部不留空行、按普通 import 规则排序。
- 类型层面的循环依赖是坏味道，优先重构；确实绕不开时用字符串前向引用。

## 命名

| 对象 | 规则 | 例 |
|---|---|---|
| 包 / 模块 | `lower_with_under` | `file_system` |
| 类 / 异常 | `CapWords` | `HttpServerError` |
| 函数 / 方法 | `lower_with_under()` | `send_message()` |
| 全局/类常量 | `CAPS_WITH_UNDER` | `MAX_RETRIES` |
| 全局/类变量 | `lower_with_under` | `default_timeout` |
| 实例变量 | `lower_with_under`（保护成员前缀 `_`） | `_cache` |
| 参数 / 局部变量 | `lower_with_under` | `query_proper_noun` |

- 内部成员用单下划线前缀；禁用 `__dunder__` 命名自家成员（那不是真私有，还伤可读性与可测性）。
- 单字符名字只允许：计数器 `i`/`j`/`k`、异常 `e`、文件句柄 `f`、无约束私有 TypeVar。
- 禁止：名字带连字符、无意义缩写、删字母的缩写、需要类型的名字（`id_to_name_dict`）、冒犯性词汇。
- 描述性与可见范围成正比：`i` 在 5 行块里没问题，在多层嵌套里就太含糊。
- 相关的类与顶层函数放在同一个模块里（不像 Java 要一个文件一个类）；模块名用 `lower_with_under.py`，别用 `CapWords.py`——`import StringIO` 还是 `from StringIO import StringIO` 会让人愣一下。
- 缩写按 PEP 8：`HTTPServerError` 优于 `HttpServerError`（全大写缩写保留）。
- 测试文件命名 `test_<method_under_test>_<state>` 风格，或 `test<MethodUnderTest>_<state>`。
- **豁免**：与外部非 Python 代码紧耦合时（比如 C++ 的 FFI），跟着对方那套命名走也算一致。
- **数学记号**：数学密集的代码里，与论文/算法既有记号一致的短名优先于本规范。用的时候要：在注释或 docstring 里给出出处（最好带链接）；公开 API 仍用符合 PEP 8 的描述性名字；用**窄范围**的 `pylint: disable=invalid-name`（少数几个变量就写在各自行尾，多了才在代码块开头写一行）。

## 文档

### 模块

文件开头放 license boilerplate，然后是描述内容与用法的 docstring：

```python
"""模块或程序的一行摘要，句号结尾。

空一行。这里写整体描述，可包含导出的类、函数简介与用法示例。

典型用法示例：

  foo = ClassFoo()
  bar = foo.function_bar()
"""
```

### 函数与方法

以下任一成立就必须写 docstring：属于公开 API、体量不小、逻辑不显然。docstring 要写到「不看实现也能写出调用」。

```python
def connect_to_next_port(self, minimum: int) -> int:
  """Connects to the next available port.

  Args:
    minimum: A port value greater or equal to 1024.

  Returns:
    The new minimum port.

  Raises:
    ConnectionError: If no available port is found.
  """
```

- 用 `"""` 三双引号（PEP 257）。
- 首行摘要一行、80 字符内、以句号/问号/叹号结尾；之后空一行再写正文。
- 正文与首行起始引号对齐。
- 描述式（`"""Fetches rows from a Bigtable."""`）与祈使式（`"""Fetch rows from a Bigtable."""`）都行，同一文件保持一致；`@property` 的 docstring 按属性描述写（`"""The Bigtable path."""`），不写成 "Returns the ..."。
- 章节：`Args:`、`Returns:`、`Raises:`，每个章节标题以冒号结尾，内容悬挂缩进 2 或 4 空格（文件内统一）。函数名与签名已足够说明时可以只写一行摘要。
- 参数逐个列出，名字后跟冒号再写描述；没有类型注解时要在描述里写类型；`*args`/`**kwargs` 就写成 `*foo`/`**bar`。

### 类

类定义下方要有 docstring 描述这个类（实例代表什么），**公开属性**（property 除外）在 `Attributes:` 章节里逐个说明，格式同函数的 `Args:`：

```python
class SampleClass:
  """Summary of class here.

  Attributes:
    likes_spam: A boolean indicating if we like SPAM or not.
  """
```

- 首行摘要写「这个类的实例代表什么」，别写「这是一个类」。异常子类就写这个异常代表什么，不写它可能出现的上下文。
- 覆写基类方法时，只要能加上 `@override`（`typing.override`）就可以不写 docstring——除非覆写**实质改变了基类契约**，那就只写差异部分。

### 注释

- `TODO` 注释用于临时方案、短期解、够用但不完美的地方。格式是 `TODO` 全大写 + 括号里放能提供上下文的资源（最好是 bug 号，带跟进记录）+ 冒号 + 说明：`# TODO(example.com/12345): Investigate cpufreq optimizations.`。目的是让 TODO 能一把搜出来。
  - 老写法 `# TODO: example.com/12345 - 说明` 新代码别再用。
  - 别把 TODO 挂在某个人或团队身上当上下文。
  - 「将来某天要做」型的 TODO 必须给具体日期（「Fix by 2009-11」）或具体事件（「等所有客户端都能处理 XML 响应就删掉」），最好挂到 issue 上。
- 注释的标点、拼写、语法要讲究——写得好的注释更好读。按叙述文来写：该大写就大写、该带标点就带标点；完整句子往往比句子片段更清楚。行尾短注释可以随意些，但同一文件风格要一致。
- 注释讲为什么，不复述代码。

## 函数长度

函数保持小而聚焦。没有硬性长度限制，但超过约 40 行就该想想能否拆分而不破坏结构。只有一个调用点的私有辅助函数完全合理——它让代码更好读。

## 主入口

可执行脚本要把逻辑放进 `main()`，并检查：

```python
if __name__ == '__main__':
  main()
```

- 用 absl 时改用 `app.run(main)`。
- 顶层代码在 import 时就会执行：别在模块顶层调函数、建对象、做不该在 `pydoc` 或单测 import 时发生的事。`pydoc` 与单测都要求模块可 import，这就是要包 `main()` 的原因。
- shebang 只给**直接执行**的主文件写，用 `#!/usr/bin/env python3`（兼容 virtualenv）或 `#!/usr/bin/python3`。多数 `.py` 文件不需要 shebang。想让命令不带扩展名也能跑，用符号链接或一行 `exec "$0.py" "$@"` 的 bash 包装，别去掉 `.py`。

## 一致性

**BE CONSISTENT**。改别人的代码时先花几分钟看周围怎么写的：他们用 `_idx` 后缀就用 `_idx`，他们的注释带框就照样带框。规范存在的意义是让大家有共同词汇，注意力能放在「说什么」而不是「怎么说」上。

## 提交前自查

- Black/Pyink 格式化过，pylint 干净。
- 行宽 80，没有反斜杠续行，没有分号。
- import 全路径、模块级，无 `from x import SomeClass`（`typing`/`collections.abc`/`typing_extensions` 的类型符号除外）。
- 异常没有裸捕获，没有拿 `assert` 当校验。
- 公开函数有完整 docstring（Args/Returns/Raises）与类型注解。
- 空行：模块级两个、方法间一个、`def` 后不空。
- 没有拿 `+` 做字符串格式化或循环累加字符串，资源都显式关闭，没依赖内建类型的原子性。
- import 一行一个、四组分组、组内忽略大小写排序。
- 空白对表：括号内不加空格、`:` 前不加空格、带注解的默认值 `=` 两侧加空格、没有垂直对齐。
- 折行用对齐或 4 空格悬挂缩进，没有「首行写一半 + 2 空格缩进」的写法；多行容器的尾逗号符合规则。
- 没有元类/字节码操作/`__del__` 一类高级特性；`None` 类型都显式标了。
- 类有 docstring，公开属性写在 `Attributes:` 里；覆写方法要么有 `@override`，要么写了 docstring。
- 日志用字面量模板串 + 占位符参数，没写成 f-string；错误信息精确、可 grep。
- 类型别名标了 `TypeAlias`，签名里优先用抽象容器类型，`typing` 符号直接导入。
- 只有真带逻辑/成本的存取才写 getter/setter，纯读写内部属性的包一层已改成 public 属性；`@property` 是用装饰器写的。
- 可为 `None` 的参数都显式标了 `| None`，没有靠 `a: str = None` 蒙；类型变量起了描述性名字（除非既不可见也不受约束）。
- 条件表达式每段都在一行内；默认迭代器直接 `for k in d:`，没边迭代边改容器。
- 测试模块与 `unittest.TestCase` 子类不硬塞模块/类 docstring；覆写方法要么有 `@override` 要么写了 docstring。
- 一句一行、`if foo: bar(foo)` 只在无 `else`、且无 `try`/`except` 时用；泛型类型参数写全了。
- 抑制告警用符号名 `# pylint: disable=xxx`（不是 `disable-msg`）；没用上的参数在函数开头 `del` 掉并写了注释。
- lambda 都在一行内；常见小操作用了 `operator` 模块而不是 lambda；装饰器没依赖外部资源。
