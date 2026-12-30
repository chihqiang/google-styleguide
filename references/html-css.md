# HTML/CSS Style Guide

上游：<https://google.github.io/styleguide/htmlcssguide.html>

## 通用规则

- 嵌入资源一律用 HTTPS（`https:`），不写协议相对 URL（`//...`）也不写 `http:`。
- 缩进 2 空格，不用 Tab，不混用空格与 Tab。
- 全部小写：元素名、属性名、属性值（`text/CDATA` 例外）、CSS 选择器、属性、属性值（字符串例外）。
- 去掉行尾空白。
- 编码 UTF-8（无 BOM），HTML 用 `<meta charset="utf-8">` 声明；CSS 不声明编码。
- 注释说明代码的用途与结构：这段管什么、有什么目的、为什么选这个方案。不必强求逐段注释，看项目复杂度与习惯。
- 标记 TODO 用 `TODO` 全大写，格式 `TODO(上下文)` + 冒号 + 说明，上下文优先放 bug 号（有跟进）：`{# TODO(b/12345): Revisit centering. #}`。目的是能一把搜出来。
- 能靠工具（validator、linter）发现的问题别靠人眼。

## HTML 风格

- 文档以 `<!doctype html>` 开始，进入 no-quirks 模式。
- 用合法的 HTML（W3C validator 通过）。
- 按语义使用元素：标题用 `h1`–`h6`，段落用 `p`，链接用 `a`；不要用 `div` + `onclick` 冒充链接。
- 多媒体提供替代内容：`img` 有 `alt`，`video`/`audio` 有回退。
- 可用性优先：`alt`、`label`、`for` 等都不省。
- **不用实体引用**（`&mdash;`、`&rdquo;`、`&#x263a;`）：文件与编辑器统一用 UTF-8，直接写字符。只有 HTML 里本身有特殊含义的字符（`<`、`&`）和不可见/控制字符（不换行空格）才用实体。
- **可选标签能省就省**：为了文件体积与可扫读性，可以省掉 `html`、`head`、`body` 这类可选标签（省就整体省，别只省一部分）。最小合法文档就是：

```html
<!doctype html>
<title>Saving money, saving bytes</title>
<p>Qed.
```

- **不给 stylesheet / script 写 `type` 属性**：HTML5 已经隐含 `text/css` 与 `text/javascript`。唯一例外是用 `<script>` 加载 ES module 时**必须**写 `type="module"`。
- **不写不必要的 `id` 属性**：样式用 `class`，脚本用 `data-*`。确实必须用 `id` 时，值里**一定要带连字符**（`user-profile` 而不是 `profile`/`userProfile`）——浏览器会把无连字符的 `id` 挂成 `window` 上的具名属性，容易撞车。
- 关注点分离：结构（HTML）与行为（JS）、表现（CSS）分开，不在 HTML 里写内联事件处理器与内联样式（除非确有必要）。

## HTML 格式

- 每个块、列表、表格元素各占新行，并正确缩进子元素。
- 属性值一律用双引号，不用单引号。
- lint 优先于人眼：能靠工具发现的排版问题不要让评审去挑。
- HTML 没有官方列宽建议；行太长且换行能显著提升可读性时才换行。换行时续行缩进要能区分「换行属性」与「子元素」，同一项目内保持一致，最好交给格式化工具。
- 列表项之间空白出问题时，允许把多个 `li` 写在一行（lint 给警告而非错误）。

```html
<!doctype html>
<meta charset="utf-8">
<title>Test</title>
<article>
  <h1>标题</h1>
  <p>正文。</p>
</article>
```

## CSS 风格

- 用合法 CSS（W3C CSS validator 通过）。
- 类名要有意义或通用：反映用途（`.gallery`、`.login`）而非表现（`.button-green`、`.clear`）。
- 类名尽可能短但足够表达（`.nav` 优于 `.navigation`，`.author` 优于 `.atr`）。
- 类名里的词用连字符分隔：`.video-id`、`.ads-sample`；不用下划线、不连写。
- 大项目或要嵌入别处的代码给选择器加应用前缀（`.adw-help`、`.maia-note`）。
- 避免用类型选择器限定类名（`.example` 而非 `ul.example`）。
- **避免 ID 选择器**（`#example`）；用 class。
- 能用简写属性就用（`font`、`padding`、`margin`、`border`）。
- `0` 值不带单位（`flex-basis` 等确实需要单位的场景除外）。
- 颜色值用小写并尽量简写（`#e5e5e5`，可用 `#eee` 时用短形式）。
- 用 `/* 段落注释 */` 给样式表分节，节之间空行。
- **值在 -1 与 1 之间时补前导 0**：`0.5em` 而不是 `.5em`。
- **避免 `!important`**：它破坏层叠、让样式难组合，用选择器特异性解决。
- **避免浏览器探测与 CSS hack**（`*html`、滤镜绕行、UA 判断）：都是最后手段，放宽一次就会越用越多。

## CSS 格式

- 声明块：`{` 与选择器同行，`}` 单独一行；声明一条一行，缩进 2 空格。
- 每条声明以分号结尾，最后一条也不例外。
- 属性名后跟 `: `，值前一个空格；选择器与 `{` 之间一个空格。
- 每个选择器与每条声明各自起新行；规则之间空一行（两个换行）。
- 声明按字母序排列是**推荐**做法（不是强制）：在项目内保持一致即可，字母序最容易学、容易记、手工也好维护。vendor 前缀不参与排序，但同一属性的多个前缀要保持成组且顺序（`-moz` 在 `-webkit` 前）。
- 块内内容（规则嵌套、声明）都要缩进。

```css
/* Header */

.adw-header {
  background: #fff;
  color: #444;
  padding: 0 1em 2em;
}

.adw-header .nav {
  margin: 0;
}
```

## 提交前自查

- HTML 通过 validator，CSS 通过 validator。
- 全小写、双引号属性、2 空格缩进、无行尾空白。
- 资源用 `https:`，`img` 有 `alt`。
- 没有 ID 选择器，类名用连字符且语义化。
- 属性选择器与属性值用单引号；`url()` 里不加引号（`@charset` 例外，必须双引号）。
- 每条声明都有分号，`0` 不带单位，`-1`~`1` 之间的值带前导 0，属性简写优先，没有 `!important`。
- 声明顺序在项目内一致（或字母序）；vendor 前缀同组且 `-moz` 在前。
- 没有实体引用、没写多余的 `type` 属性、`id` 值带连字符。
