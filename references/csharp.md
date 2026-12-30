# C# Style Guide

上游：<https://google.github.io/styleguide/csharpguide.html>

> 命名规则以 [Microsoft C# 命名准则](https://learn.microsoft.com/dotnet/standard/design-guidelines/naming-guidelines)
> 为准，Microsoft 未覆盖的部分（私有字段、局部变量）取 [CoreFX 编码规范](https://github.com/dotnet/runtime/blob/main/docs/coding-guidelines/coding-style.md)。

## 硬指标

- 缩进 2 空格，禁 Tab。
- 列宽 100。
- 一行一条语句，一条语句一次赋值。
- 大括号不换行；`}` 与 `else` 之间不换行。
- 即使可选也必须写大括号。
- `if`/`for`/`while` 后空一格；逗号后空一格；开括号后、闭括号前不空格。
- 一元运算符与其操作数之间不空格；其它运算符两侧一个空格。
- 续行一般缩进 4 空格；带大括号的换行（初始化器、lambda）不算续行。函数声明/调用的参数放不下时按第一个参数对齐，放不下再改成 4 空格续行缩进。

## 命名

| 对象 | 形式 | 例 |
|---|---|---|
| 类、方法、枚举、公共字段/属性、命名空间 | `PascalCase` | `MyClass` |
| 局部变量、参数 | `camelCase` | `myLocal` |
| 私有/受保护/内部字段与属性 | `_camelCase` | `_bar` |
| 接口 | `I` 前缀 | `IMyInterface` |
| 文件名、目录名 | `PascalCase` | `MyFile.cs` |

- 修饰符（`const`、`static`、`readonly` 等）不影响命名。
- 大小写里的「词」指不含内部空格的任何单位，缩写也算：`MyRpc`，不是 `MyRPC`。
- 文件名尽量与其中主类同名，一个文件一个核心类。

## 组织

- 修饰符顺序：`public protected internal private new abstract virtual override sealed static readonly extern unsafe volatile async`。
- `using` 放在命名空间之前、文件顶部；`System` 开头的排最前，其余按字母序。
- 类成员顺序：
  1. 嵌套类、枚举、委托、事件
  2. 静态、const、readonly 字段
  3. 字段与属性
  4. 构造器与终结器
  5. 方法
- 每组内部按可见性排：`public` → `internal` → `protected internal` → `protected` → `private`。
- 接口实现尽量集中放一起。

## 编码准则

- 能 `const` 就 `const`；不行则 `readonly`。用命名常量替代魔法数字。
- 容器类型：入参用能力最小的类型（`IReadOnlyCollection`）；只有在实现最多遍历一次时才用 `IEnumerable`。出参若转移所有权给调用方，用能表达足够能力的接口（`IList` 优于 `List`）。
- 生成器 vs 容器：生成器代码通常更难读；只处理部分结果、惰性求值时才有性能优势；`ToList()` 直接落容器比直接填充更慢。
- 属性：单行只读属性优先表达式体（`=>`）；其它用 `{ get; set; }`。
- 表达式体：lambda 与属性可适度用；方法只在单语句（转发、抛异常）时用。
- 结构体：几乎总是用 `class`；只有当类型像值类型（小、短命、常被内嵌，如 `Vector3`、`Quaternion`、`Bounds`）才考虑 `struct`。
- lambda：非平凡（超过两三句）或多处复用时改成命名方法。
- 字段初始化器：鼓励使用。
- 扩展方法：只在拿不到原类源码、或改动不可行时用；加入的功能必须是「核心通用」能力；只放在到处都引用的核心库里。扩展方法会让调用点变隐晦，能不写就不写。
- `out` 用于额外返回值，放参数列表最后；`ref` 只用于确实需要变更入参或替换整个容器实例；不要用 `ref` 传结构体当性能优化。
- LINQ：优先单行 LINQ 与命令式代码，避免长链式 LINQ 混搭（命令式与重链式 LINQ 混着写最难读）；优先成员扩展方法（`myList.Where(x)`）而非 SQL 风格关键字（`myList where x`）；`ForEach` 只用于单语句。
- 数组 vs `List<>`：公开变量/属性/返回值优先 `List<>`；大小固定已知时用数组；多维数组用数组。
- 目录结构：与项目一致，能扁平就扁平。
- 返回元组：优先具名类，复杂返回类型别用 `Tuple<>`。
- 字符串拼接：`String.Format()`、`String.Concat`、`operator+`、插值**以可读性为先**（日志、断言消息尤其如此）；链式 `+` 慢且内存抖动明显；多次拼接又在意性能时用 `StringBuilder`。
- `using` 别名别用来给长类型名打掩护——`using RecordList = List<Tuple<int, float>>` 往往说明该建个类。`using` 只在文件内可见，外部用户拿不到。
- 对象初始化器：适合「纯数据」类型；有构造器的类型别用；跨行时缩进一级。
- 命名空间：一般不超过 2 层；别为迁就命名空间去改目录结构；共享库代码用命名空间，叶子应用代码（如 `unity_app`）不必；新的顶层命名空间名必须全局唯一可辨识。
- 结构体返回值：优先「成功布尔 + `out` 结构体」；对可空结构体要谨慎，它强化了 Google 想避免的「null 即失败」模式。
- 遍历中删除容器元素：只需按条件删除时用 `someList.RemoveAll(predicate)`；还要做别的事就在循环外建新容器，循环结束再替换。
- 调用委托：用 `SomeDelegate?.Invoke()`，调用点和空检查都清楚。
- `var`：能让代码更可读时鼓励用（类型明显、只是转手传递的临时变量）；基础类型、编译器推导的数值表达式、读者需要知道类型时不用。
- 特性（Attribute）：放在成员上一行，各自单独一行，方便增删与搜索。

## 注释

- 每个非显而易见的类都要写用途与用法注释：说清怎么用、什么时候用，以及正确使用需要知道的前提。
- **几乎每个方法都要有紧贴其上的注释**，只有简单显然的（如简单访问器）可省。注释以「This method」为隐含主语、**动词短语开头**：`Opens the file`，不是 `Open the file`。要写：输入输出是什么、方法结束后是否还持有参数、参数能否为 null、用法有无性能影响。别啰嗦、别复述显然的事。
- 覆写方法的注释只写覆写本身特有的部分，别抄父类那份；很多时候覆写压根不需要注释。构造器注释别写「创建这个对象」这种废话。
- 类数据成员的用途必须清楚；类型与名字表达不了的不变量（特殊值、成员间关系、生命周期要求）必须注释，类型与名字够用就不用写。
- 注释面向下一个维护者，讲为什么；命名好的代码优于靠注释解释的晦涩代码。
- 方法实参含义不显然时，按顺序试：把重复出现的字面量提成命名常量（顺带把「它们其实是同一个值」的约定显式化）；把 `bool` 参数换成 `enum`；把复杂嵌套表达式提取成命名变量；调用点用命名实参；配置项多时收进一个 options 类（顺带减参，以后加选项不用改调用点）。

## 示例骨架

```c#
using System;                          // using 在命名空间外、文件顶部

namespace MyNamespace {                // 命名空间 PascalCase，缩进其内容
  public interface IMyInterface {      // 接口 I 前缀
    public int Calculate(float value, float exp);  // 方法 PascalCase
  }

  public class MyClass {
    public int Foo = 0;                // 公共字段 PascalCase
    private Results _results;          // 私有字段 _camelCase

    public void DoWork() {
      _results = new Results {
        NumPositiveResults = 1,
      };
    }
  }
}
```

## 提交前自查

- 缩进 2 空格、列宽 100、大括号都在行尾。
- 命名对表：公共 PascalCase、私有 `_camelCase`、接口 `I` 前缀、缩写按词处理。
- 修饰符顺序正确，`using` 在命名空间之前且 `System` 优先。
- 类成员按分组与可见性排列。
- 没有可 `const` 却未 `const` 的值，没有魔法数字。
