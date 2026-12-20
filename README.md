# winc-plugins

[Winc](https://winc.si)（Rust 编写的原生代码编辑器）的插件集合。仓库中每个子目录是一个独立的声明式插件，包含 `plugin.json` 清单、文档、本地化字符串与代码片段，不依赖任何脚本运行时，也不下载安装任何工具。

## 目录结构

```
.
├── dhj.html/          # HTML、Vue 与 CSS/SCSS/Less 代码片段（id: dhj.html）
│   ├── plugin.json
│   ├── OVERVIEW.md    # 插件详细说明（英文 + 中文）
│   ├── CHANGELOG.md
│   ├── locales/       # en-US.json / zh-CN.json
│   └── snippets/      # css / document / dom / emmet / html / javascript
└── dhj.menu/          # 在终端打开XX（id: dhj.menu）
    ├── plugin.json
    ├── OVERVIEW.md    # 插件详细说明（英文 + 中文）
    ├── CHANGELOG.md
    └── locales/       # en-US.json / zh-CN.json
```

## 插件一览

### dhj.html — HTML、CSS 与 Emmet 代码片段

版本 0.1.0，要求 Winc `>=0.3.601`，无外部程序依赖，仅贡献代码片段。

| 片段文件 | 条目数 | 适用语言 | 内容 |
| -------- | ------ | -------- | ---- |
| `snippets/document.json` | 21 | `html` | HTML5 文档骨架、`meta:*`、`link:*`、`script:*`、`base`、`noscript` |
| `snippets/emmet.json` | 40 | `html`、`vue` | VS Code 习惯的 Emmet 缩写：`div.class`、`a:mail`、`input:text`、`btn:submit`、`lorem` 等 |
| `snippets/html.json` | 56 | `html`、`vue` | 常用标签：标题、列表、表格、语义化标签、表单控件、多媒体 |
| `snippets/javascript.json` | 29 | `html`、`vue` | 内联脚本常用写法：`imp`、`fn`、`af`、`forof`、`try`、`fetchj`、`desc`、`it` 等 |
| `snippets/dom.json` | 94 | `html`、`vue`、`javascript`、`typescript`、`tsx` | 完整前缀的浏览器 API：`document.querySelector`、`window.addEventListener`、`localStorage.*`、`console.*`、`Promise.*`、`Math.*`、`Object.*`、`Number.*` 等 |
| `snippets/css.json` | 103 | `css`、`scss`、`less` | CSS 重置、变量与 `@` 规则、布局定位与盒模型、排版与动效 |

```jsonc
// dhj.html/plugin.json（节选）
"contributes": {
  "snippets": [
    { "language": "html", "path": "snippets/document.json" },
    { "language": "vue",  "path": "snippets/emmet.json" },
    { "language": "css",  "path": "snippets/css.json" }
  ]
}
```

插件的完整命令、设置、所需程序与已知限制见 `OVERVIEW.md`（中英双语）；版本变更见 `CHANGELOG.md`。

### dhj.menu — 在终端打开XX

版本 0.1.0，要求 Winc `>=0.3.601`，需在「设置 → 模块」中开启终端模块，并批准 `sh` / `powershell` 进程权限。

在项目名、文件、目录与编辑区的右键菜单中添加「在终端打开 OpenCode」与「在终端打开 Codex」，点击后在 Winc 终端标签中启动对应命令行工具：目录右键在所选目录中启动，其他入口在项目根目录启动。命令名或路径分别在插件设置 `opencodeCommand`、`codexCommand` 中配置：留空使用 `opencode` / `codex`（在 `PATH` 中查找），也可填写 `opencode.cmd` 或完整路径。仅本地项目可用；添加其他工具的方式见 `OVERVIEW.md`。

## 安装与使用

1. 安装 Winc（见 [winc.si](https://winc.si)），确认版本满足插件的 `winc` 字段要求。
2. 克隆本仓库：

   ```sh
   git clone https://cnb.cool/dhjzz/winc-plugins.git
   ```

3. 在 Winc 中打开 **Settings → Plugins**，选择 **Add plugin → Choose ZIP Archive**，指向打包后的单个插件目录（例如 `dhj.html` 压缩成的 zip）；也可将插件目录注册为本地开发插件，改动即时生效。
4. 启用插件（`dhj.html` 无需批准任何程序；`dhj.menu` 需批准 `sh` / `powershell`）。
5. 在对应语言的文档中输入片段前缀，从补全列表中选择，或在命令面板中使用「插入代码片段」。

## 开发

插件是声明式的，结构固定：

```
<plugin-id>/
├── plugin.json     # 清单：id、version、winc、permissions、contributes（commands / menus / buttons / keybindings / settings / snippets）
├── OVERVIEW.md     # 插件说明与外部工具安装指引
├── CHANGELOG.md    # 版本历史
├── locales/        # en-US.json、zh-CN.json，供 plugin.json 中的 %key% 引用
├── icons/          # 可选，自定义 SVG 图标（也可用内置 winc:run）
└── snippets/       # 可选，代码片段 JSON：{ 名称: { prefix, body, description } }
```

要点：

- 清单遵循官方 schema：<https://winc.si/schema/plugin.schema.json>。
- 命令只调用用户机器上已有的程序，不下载或安装二进制文件。
- 调用 `sh` / `powershell` 时把 Winc 变量（`${file:path}`、`${input:*}`、`${setting:*}`）作为位置参数或环境变量传入，不要拼进 `-c` 脚本文本。
- 新增插件目录后，同步更新本 README 的目录结构与插件一览。

## 许可证

[MIT](./LICENSE)
