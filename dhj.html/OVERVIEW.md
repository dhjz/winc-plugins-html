# HTML, CSS & Emmet Snippets

Provides common HTML5, CSS and VS Code-aligned Emmet code snippets for HTML, Vue and CSS/SCSS/Less documents, with no external dependencies.

## Requirements

None. This plugin contributes snippets only.

## Snippets

Type a prefix and choose the snippet from the completion list, or use Insert Snippet in the command palette. HTML documents receive 117 snippets, Vue single-file components receive 96 shared Emmet and HTML element snippets, and CSS/SCSS/Less documents receive 103 CSS snippets.

| Group | Language | Prefixes |
| ----- | -------- | -------- |
| HTML5 document & head | `html` | `!`, `html:5`, `html5`, `doc`, `meta:utf`, `meta:vp`, `viewport`, `meta:desc`, `meta:kw`, `meta:compat`, `meta:og`, `og`, `link`, `link:css`, `link:favicon`, `favicon`, `link:icon`, `link:apple`, `link:manifest`, `link:preload`, `script`, `script:src`, `script:module`, `script:defer`, `style`, `base`, `noscript` |
| Emmet shorthand & links | `html`, `vue` | `.`, `div.class`, `#`, `div#id`, `div#id.class`, `span.class`, `p.class`, `a`, `a:link`, `a:blank`, `a:mail`, `a:tel`, `img`, `img:lazy`, `pic`, `picture`, `lorem`, `lorem10`, `c`, `comment` |
| Emmet forms & inputs | `html`, `vue` | `form`, `form:get`, `form:post`, `input`, `input:text`, `input:password`, `input:email`, `input:number`, `input:checkbox`, `checkbox`, `input:radio`, `radio`, `input:submit`, `input:reset`, `input:button`, `input:file`, `input:hidden`, `input:date`, `input:time`, `input:range`, `input:search`, `input:tel`, `input:url`, `input:color`, `btn`, `button`, `btn:submit`, `btn:reset` |
| Basic structure & text | `html`, `vue` | `div`, `span`, `p`, `h1`–`h6`, `strong`, `em`, `code`, `pre`, `precode`, `blockquote`, `bq`, `hr`, `br` |
| Lists & tables | `html`, `vue` | `ul`, `ol`, `li`, `dl`, `table`, `thead`, `tbody`, `tr`, `th`, `td` |
| HTML5 semantic & component tags | `html`, `vue` | `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `details`, `dialog`, `time`, `mark`, `template`, `slot` |
| Form controls & media | `html`, `vue` | `label`, `fieldset`, `textarea`, `select`, `option`, `optgroup`, `datalist`, `progress`, `meter`, `video`, `audio`, `source`, `iframe`, `canvas`, `svg` |
| CSS reset, variables & at-rules | `css`, `scss`, `less` | `reset`, `:root`, `root`, `var`, `@import`, `@i`, `@media`, `@m`, `@keyframes`, `@kf`, `@font-face`, `@ff`, `/*`, `cmt`, `!i`, `!important` |
| CSS layout, positioning & box model | `css`, `scss`, `less` | `d`, `db`, `di`, `dib`, `dn`, `df`, `dif`, `dg`, `pos`, `pos:r`, `posr`, `pos:a`, `posa`, `pos:f`, `posf`, `pos:st`, `post`, `t`, `r`, `b`, `l`, `inset`, `z`, `fxd`, `fxw`, `jc`, `jcc`, `jcsb`, `ai`, `aic`, `flex`, `gap`, `flex-center`, `flex-between`, `gtc`, `gtr`, `place-center`, `m`, `m0`, `ma`, `m:a`, `mt`, `mr`, `mb`, `ml`, `p`, `p0`, `pt`, `pr`, `pb`, `pl`, `w`, `h`, `maw`, `miw`, `mah`, `mih`, `bxz` |
| CSS typography, visual & effects | `css`, `scss`, `less` | `c`, `fz`, `fw`, `fwb`, `ff`, `lh`, `ta`, `tac`, `td`, `tdn`, `tt`, `whs`, `ellipsis`, `line-clamp`, `bg`, `bgc`, `bgi`, `bgr`, `bgp`, `bgsz`, `bd`, `bdn`, `bdt`, `bdr`, `bdb`, `bdl`, `bdrs`, `bxsh`, `op`, `ov`, `ovh`, `ova`, `lisn`, `cur`, `curp`, `us`, `pe`, `trs`, `trf`, `ani`, `objf` |

## 中文

为 HTML、Vue 与 CSS/SCSS/Less 文档提供常用的 HTML5、CSS 及对齐 VS Code 习惯的 Emmet 风格代码片段，无需任何外部程序依赖。

### 所需程序

无。本插件仅提供代码片段。

### 代码片段

输入前缀后在补全列表中选择片段，或在命令面板中使用「插入代码片段」。HTML 文档提供 117 个片段（默认 `lang="zh-CN"`，输入 `!` / `html5` 后首光标位于 `<title>`），Vue 单文件组件共享其中的 96 个 Emmet 与常用标签片段，CSS/SCSS/Less 文档提供 103 个 CSS 代码片段。

| 分组 | 适用语言 | 前缀 |
| ---- | -------- | ---- |
| HTML5 文档骨架与头部标签 | `html` | `!`、`html:5`、`html5`、`doc`、`meta:utf`、`meta:vp`、`viewport`、`meta:desc`、`meta:kw`、`meta:compat`、`meta:og`、`og`、`link`、`link:css`、`link:favicon`、`favicon`、`link:icon`、`link:apple`、`link:manifest`、`link:preload`、`script`、`script:src`、`script:module`、`script:defer`、`style`、`base`、`noscript` |
| Emmet 快捷缩写与链接 | `html`、`vue` | `.`、`div.class`、`#`、`div#id`、`div#id.class`、`span.class`、`p.class`、`a`、`a:link`、`a:blank`、`a:mail`、`a:tel`、`img`、`img:lazy`、`pic`、`picture`、`lorem`、`lorem10`、`c`、`comment` |
| Emmet 表单与输入框 | `html`、`vue` | `form`、`form:get`、`form:post`、`input`、`input:text`、`input:password`、`input:email`、`input:number`、`input:checkbox`、`checkbox`、`input:radio`、`radio`、`input:submit`、`input:reset`、`input:button`、`input:file`、`input:hidden`、`input:date`、`input:time`、`input:range`、`input:search`、`input:tel`、`input:url`、`input:color`、`btn`、`button`、`btn:submit`、`btn:reset` |
| 基础结构与文本标签 | `html`、`vue` | `div`、`span`、`p`、`h1`–`h6`、`strong`、`em`、`code`、`pre`、`precode`、`blockquote`、`bq`、`hr`、`br` |
| 列表与表格 | `html`、`vue` | `ul`、`ol`、`li`、`dl`、`table`、`thead`、`tbody`、`tr`、`th`、`td` |
| HTML5 语义化与组件标签 | `html`、`vue` | `header`、`nav`、`main`、`section`、`article`、`aside`、`footer`、`figure`、`details`、`dialog`、`time`、`mark`、`template`、`slot` |
| 表单控件与多媒体 | `html`、`vue` | `label`、`fieldset`、`textarea`、`select`、`option`、`optgroup`、`datalist`、`progress`、`meter`、`video`、`audio`、`source`、`iframe`、`canvas`、`svg` |
| CSS 重置、变量与 @ 规则 | `css`、`scss`、`less` | `reset`、`:root`、`root`、`var`、`@import`、`@i`、`@media`、`@m`、`@keyframes`、`@kf`、`@font-face`、`@ff`、`/*`、`cmt`、`!i`、`!important` |
| CSS 布局、定位与盒模型 | `css`、`scss`、`less` | `d`、`db`、`di`、`dib`、`dn`、`df`、`dif`、`dg`、`pos`、`pos:r`、`posr`、`pos:a`、`posa`、`pos:f`、`posf`、`pos:st`、`post`、`t`、`r`、`b`、`l`、`inset`、`z`、`fxd`、`fxw`、`jc`、`jcc`、`jcsb`、`ai`、`aic`、`flex`、`gap`、`flex-center`、`flex-between`、`gtc`、`gtr`、`place-center`、`m`、`m0`、`ma`、`m:a`、`mt`、`mr`、`mb`、`ml`、`p`、`p0`、`pt`、`pr`、`pb`、`pl`、`w`、`h`、`maw`、`miw`、`mah`、`mih`、`bxz` |
| CSS 排版、外观与动效 | `css`、`scss`、`less` | `c`、`fz`、`fw`、`fwb`、`ff`、`lh`、`ta`、`tac`、`td`、`tdn`、`tt`、`whs`、`ellipsis`、`line-clamp`、`bg`、`bgc`、`bgi`、`bgr`、`bgp`、`bgsz`、`bd`、`bdn`、`bdt`、`bdr`、`bdb`、`bdl`、`bdrs`、`bxsh`、`op`、`ov`、`ovh`、`ova`、`lisn`、`cur`、`curp`、`us`、`pe`、`trs`、`trf`、`ani`、`objf` |
