# JSON Style Guide

上游：<https://google.github.io/styleguide/jsoncguide.html>

> 文件名 `jsoncguide` 是历史上的「JSON with comments」，但规范本身**禁止注释**。这是给 API 设计用的
> JSON 规范，不只是格式规范。

## 通用

- **JSON 对象里不写注释**。文档里的注释只为举例说明，实际数据不带。
- 一律用双引号：属性名必须双引号包裹，字符串值必须双引号；布尔、数字不加引号。
- 有意义的属性名，语义要能定义清楚。
- 数据尽量「扁平」，**不要为了方便就随手分组**。只有当这组属性确实代表一个整体结构、分组在语义上成立时才用嵌套（如地址各字段：`address.line1`、`address.city`）。

## 属性名

- 必须 lowerCamelCase 的 ASCII 字符串。
- 首字符：字母、`_` 或 `$`；后续字符可加数字。
- 避免 JavaScript 保留字（上游 Appendix A 列了全表）：那些词用点号访问不了，客户端只能退化到方括号。
- 目的是让 JS 客户端能用点号访问（`result.thisProperty`）。
- **用作 map/关联数组时例外**：map 的 key 可以是任意 Unicode 字符，客户端用方括号访问（`result.thumbnails["72"]`）。API 文档要说明哪个对象是 map。
- 复数规则：数组属性用复数（`items`、`siblings`），其它用单数。`totalItems` 这种是可接受的（可理解为 total of items），但 `itemCount` 更清晰。
- 命名冲突：改新名字或给 API 加版本，别硬抢。

## 属性值

- 属性值只能是布尔、数字、Unicode 字符串、对象、数组或 `null`；**不许出现 JavaScript 表达式**（变量名、函数字面量都不行）。按语义挑最合适的类型（数字就用 number），别把布尔写成 `"true"`、整数写成浮点。
- 值要有明确类型，别用类型模糊的字符串。
- 空值/`null`：只在语义是「缺失」时用 `null`；不要用空字符串或 `0` 表达缺失。
- **可选或空值的属性，能删就删**：属性可选、或值为空/`null` 时，考虑直接从 JSON 里去掉，除非它有很强的语义理由。反例的边界：`"balance": 0` 要留着——`0` 表示「收支平衡」，是有意义的值，跟 `null` 不是一回事。
- 枚举值用字符串常量集合（Java 的 `Color.RED` 对应 `"color": "RED"`），并在文档中列出全部取值。用字符串是为了 API 演化时下游能优雅处理新增/删除。
- 日期用 RFC 3339（`2007-11-06T16:34:41.000Z`）；**时长用 ISO 8601 时长格式**（`P3Y6M4DT12H30M5S`）；经纬度按 ISO 6709，且字段名能区分（`latitude`/`longitude`）。
- 经纬度成对出现时字段名要能区分（`latitude`/`longitude`）。

## 保留属性名

服务设计要在下列名字上保持一致语义，别挪作他用：

| 位置 | 属性 | 语义 |
|---|---|---|
| 顶层 | `apiVersion` | API 版本 |
| 顶层 | `context` | 调用上下文（用户、语言、时区等） |
| 顶层 | `id` | 资源标识 |
| 顶层 | `method` | 方法名 |
| 顶层 | `params` | 参数 |
| 顶层 | `data` | 载荷 |
| 顶层 | `error` | 错误信息 |
| `data` 内 | `kind` | 数据类型标识 |
| `data` 内 | `fields` | 字段投影（部分字段请求） |
| `data` 内 | `etag` | 实体版本 |
| `data` 内 | `id` | 资源标识 |
| `data` 内 | `lang` | 内容语言 |
| `data` 内 | `updated` | 最后更新时间 |
| `data` 内 | `deleted` | 删除标记 |
| `data` 内 | `items` | 集合成员（复数） |
| 分页 | `currentItemCount` | 当前页条数 |
| 分页 | `itemsPerPage` | 每页条数 |
| 分页 | `startIndex` | 起始下标（**1 起算**，为了一致性） |
| 分页 | `totalItems` | 总条数 |
| 分页 | `pagingLinkTemplate` | 翻页链接模板 |
| 分页 | `pageIndex` | 当前页号（**1 起算**） |
| 分页 | `totalPages` | 总页数（= ceiling(totalItems / itemsPerPage)） |
| 链接 | `self` / `selfLink` | 取该项数据自身的链接 |
| 链接 | `edit` / `editLink` | 编辑该项的链接 |
| 链接 | `next` / `nextLink` | 取下一批数据的链接 |
| 链接 | `previous` / `previousLink` | 取上一批数据的链接 |

`data` 与 `error` **只能二选一**：一个响应要么有 `data` 要么有 `error`，两者都在时以 `error` 为准。

`error` 对象内部：

| 属性 | 语义 |
|---|---|
| `error.code` | 错误码（数字） |
| `error.message` | 人类可读的说明；多个错误时取第一个的 |
| `error.errors` | 附加错误信息的数组，每个元素是一个错误 |
| `error.errors[].domain` / `reason` / `message` / `location` / `locationType` | 该错误的分类、原因、说明、位置与位置类型 |
| `error.errors[].extendedHelp` / `sendReport` | 延伸帮助链接、反馈链接 |

## 格式约定

- 缩进 2 空格；对象与数组元素各占一行（除非整个结构能单行读完且很短）。
- 数组/对象最后一项不带尾逗号（JSON 不允许）。
- 顶层通常是单个对象，不要裸数组。
- 属性顺序：除了下面两条约定，属性可以任意顺序——但顺序有时能帮流式解析器（如移动端的 pull parser）少解析、省内存，值得留意。`kind` 总是父对象里的**第一个**属性；`items` 总是 `data` 里的**最后一个**属性。

```json
{
  "apiVersion": "1.0",
  "data": {
    "kind": "user",
    "id": "1234",
    "items": [
      {"name": "first"},
      {"name": "second"}
    ]
  }
}
```

## 提交前自查

- 没有注释、没有尾逗号、没有单引号。
- 属性名 lowerCamelCase，数组属性复数。
- 属性值类型都在允许集合里，没有 JavaScript 表达式；嵌套分组只在语义成立时用。
- 保留属性名语义正确，没被挪用。
- 缺失值用 `null` 而非空串；可选属性的空值能删则删；日期是 RFC 3339、时长是 ISO 8601。
- 能让 JS 客户端用点号访问（map 除外）。
- 有 `data` 没 `error`（或反之），`kind` 在首位、`items` 在末位。
