# Vim script Style Guide

上游：<https://google.github.io/styleguide/vimscriptguide.html>；
扩展部分见 <https://google.github.io/styleguide/vimscriptfull.html>

> 总则：**拿不准时就按 Python 风格处理**。

## 通用准则

- **少给用户发消息**：只在长时间任务开始、或发生错误时提示。
- **类型检查要严格**：Vim script 有反直觉行为（`0 == 'foo'` 为真）。比较字符串字面量用 `is#`；其它情况用显式 `type()` 检查或 `maktaba#value#IsEqual`。可能变类型的变量（尤其循环内赋值的）用 `:unlet` 清掉。
- Python 少用：只有 vimscript 做不到（如线程）时才用 `python`。
- 不要用 ruby/lua 等其它语言——不能保证用户 Vim 编译时带这些支持。
- 用 [maktaba](https://github.com/google/maktaba) 消除样板代码（插件创建、错误处理、依赖检查）。

## 插件布局

- 一个插件一个目录/仓库，名字带 `vim-` 前缀或 `.vim` 后缀均可。
- 按需拆 `plugin/`、`autoload/`、`ftplugin/` 等子目录，元数据写 `addon-info.json`。
- 功能模块化，别把所有东西塞进一个文件。

### 函数

- 放 `autoload/`，定义时带 `[!]` 和 `[abort]`。autoload 让启动更快并强制命名空间。
- 脚本内私有函数也放 `autoload/`，由 autoload 函数调用。
- 非库插件应暴露**命令**而不是函数，命令逻辑抽到 autoload 函数里。
- `[!]` 让开发者能重载函数；`[abort]` 让函数遇错立即停止。

### 命令

- 放 `plugin/commands.vim`（通用）或 `ftplugin/`（按文件类型），**不带** `[!]`。
- 不带 `[!]` 可避免静默覆盖用户已有命令，冲突交给用户解决。

### 自动命令

- 放 `plugin/autocmds.vim`，**一律**包在 augroup 里。
- augroup 名唯一，用插件名或加插件名前缀。
- 定义前先用 `autocmd!` 清空该 augroup，保证可重复进入。

### 映射

- 放 `plugin/mappings.vim`；前缀用 `maktaba#plugin#MapPrefix` 取。
- `<Plug>` 部分映射放 `plugin/plugs.vim`。

### 设置

- 用 `:setlocal` 与 `&l:`，不用 `:set` 与 `&`（除非有明确理由全局改）。

## 命名

| 对象 | 形式 | 例 |
|---|---|---|
| 插件名 | 短横线连接 | `plugin-names-like-this` |
| 函数 | PascalCase | `FunctionNamesLikeThis` |
| 命令 | PascalCase | `CommandNamesLikeThis` |
| augroup | 下划线连接 | `augroup_names_like_this` |
| 变量 | 下划线连接 | `variable_names_like_this` |

- 脚本私有函数加 `s:` 前缀；autoload 函数不带 scope 前缀。
- **不要创建全局函数**，用 autoload 函数。
- 命令名优先简洁，别硬套常见前缀。
- **变量必须带 scope 前缀**：`g:`（全局）、`s:`（脚本）、`a:`（参数）、`l:`（函数局部）、`v:`（Vim 预定义）、`b:`/`w:`（缓冲区/窗口局部）。`g:`、`s:`、`a:` 必须写；`b:`/`w:` 按语义需要写；`l:`、`v:` 建议写（新代码加上，老代码不必刻意补）。

## 格式

- 缩进 2 空格，禁 Tab。
- 运算符两侧空格——但命令参数例外（`command -range=% MyCommand` 保持原样）。
- 不主动制造行尾空白；不必特意清理已有行尾空白。为等待用户输入的映射保留行尾空格是允许的（`noremap <leader>gf :grep -f `）。
- 行宽 80 列。
- 续行缩进 4 空格，续行以 `\` 开头：

```vim
let l:something = SomeReallyLongFunctionName(
    \ 'arg1', 0, ['XXXXX'], {'somekey': 9999999999})
```

- 不要对齐命令参数（`command -bang X` 与 `command Y` 别按列对齐）。

## 扩展篇（vimscriptfull）

上游 `<https://google.github.io/styleguide/vimscriptfull.html>` 补了通用规范没写的几块：

- **库与功能分离**：只提供库（autoload 函数）的插件与只提供用户功能（命令、autocmd）的插件分开。这样别人能只引库、不被迫吃进命令和设置改动。
- **别覆盖用户设置**：能配置的都留给用户配（这本来就是 Vim 的精神）。用 maktaba flags 做插件配置，用户通过 `:Glaive` 改。设置前先判断存在：

```vim
if !exists('g:myplugin_option')
  let g:myplugin_option = 1
endif
```

- **设置用长名 + setlocal**：`tabstop` 而非 `ts`；用 `setlocal` 与 `&l:` 而非 `set` 与 `&`（除非确实要改全局）。
- **字符串优先单引号**：正则一定用单引号（`'\s*'` 与 `"\s*"` 不等价，单引号省掉一堆反斜杠）；单引号字符串里用 `''` 表示一个 `'`。需要 `\n`、`\t` 这类转义时才用双引号。
- **依赖声明的两处都要**：`addon-info.json` 里声明依赖（让 VAM 一类插件管理器装上），运行时再调 `maktaba#library#Require` 确认已装、且没混进非库文件。
- **文档用 vimdoc 生成** help 文件，`addon-info.json` 里写全 `description`、`author` 等字段。
- **statusline**：用 `<plugin-name>#status#Status()` 或更细粒度的变体；只有在改 statusline 就是这个插件的唯一目的时（powerline 之类）才动用户的 statusline。
- **vi 兼容模式**：不支持就别硬撑，但要体面降级。兼容模式下会禁掉不少特性，最常影响脚本作者的是续行。要支持就在每个插件文件开头存下兼容选项、清掉、末尾恢复（见 `:help use-cpo-save`）。

### 命令续行与注释

- **续行断在语义边界上**：`command SomeLongCommand` 之后换行接 `\ call some#function()`，而不是把命令名与参数拆开。能不用多行命令就不用，改成函数调用更好。
- 表示续行的 `\` 后**跟一个空格**；同一个多行命令里也可以用 `\|` 代替这个空格来串联语句。
- 行注释 `"` 后跟一个空格再写文字；**不要用行内注释**——有些命令把它当注释、有些当没闭合的引号，边界情况多到不值得维护，写在上面一行。注释块里的空行也要带引号。

### 禁用命令与替代

- 不用 `:match`、`:2match`、`:3match`（留给用户与 Vim 自己），插件里用 `matchadd()`。
- 不用 `echoerr`：它不会打出你以为的那个红条，而是打错误消息加调用上下文，只适合调试。要红条用 `echohl` 配 `echomsg`。
- 用 `echomsg` 而不是 `echo`：前者可用 `:messages` 回看，后者的消息一重绘就没了。
- 简写用 `catch` 而不是 `catch /.*/`；返回值无语义时 `return` 而不是 `return 0`。

### 文件内分节

如果适用，`plugin/` 下的文件按「脚本常量 → 配置变量 → 其它声明（命令、autocmd）」分节，节间空两行；`autoload/` 下的文件按「`maktaba#library#Require` 调用 → 脚本局部变量 → 脚本局部函数 → 私有 autoload 函数 → 公开 autoload 函数」分节。这是推荐约定，不强制。

## 可移植性

### 字符串

- **优先单引号**：双引号字符串语义不同（会解释转义，正则会被吃掉）。需要 `\n` 这类转义、或要嵌入单引号时，才用双引号。
- 字符串比较用 `=~#`/`=~?` 家族，别用 `=~`——后者受用户 `ignorecase`/`smartcase` 影响。除非你就是要尊重用户的设置。

### 正则

- **所有正则加 `\m\C` 前缀**，让 magic 与大小写行为确定，不受用户 `nomagic`/`ignorecase` 影响。
- 想用别的魔法级别（`\v`）或大小写敏感度（`\c`）可以，但必须是**有意**且**显式**的。

### 危险与脆弱命令

- 避免有意外副作用的命令。`:s[ubstitute]` 会移动光标、会打错误消息，脚本里优先用更合适的函数（如 `search()`）；很多 vim 命令都有副作用更小的函数版本（`:help function-list`）。
- 依赖用户设置的命令一律避免。**永远用 `normal!` 而不是 `normal`**——后者会走用户的键映射，能干出任何事。
- 危险命令（`:!`、`:%!`）与脆弱命令（依赖当前 buffer/窗口状态）先确认上下文。

### 异常

- 异常处理用 `try`/`catch`/`finally`。
- **匹配错误码，不要匹配错误文本**——文本受 locale 影响。

## 提交前自查

- 缩进 2 空格，行宽 80，无 Tab，续行 `\` + 4 空格。
- 函数在 `autoload/` 且带 `[!] [abort]`，命令不带 `[!]`。
- 自动命令都在 augroup 内且先 `autocmd!`。
- 变量都带 scope 前缀，没有全局函数。
- 字符串比较用 `is#`，类型先检查。
- 正则都带 `\m\C`；用了 `normal!` 而不是 `normal`；`catch` 匹配的是错误码。
- 没有行内注释；多行命令断在语义边界、`\` 后带空格；没有 `:match`/`echoerr`，提示用 `echomsg`。
- 只在该提示用户时 `echom`/`echoerr`（长任务开始、出错），没有到处刷消息。
- 正则与普通字符串用单引号，设置用长名 + `setlocal`，没覆盖用户配置。
