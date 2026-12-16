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
└── javascript/        # JavaScript 与 TypeScript 工具链（id: winc.javascript）
    ├── plugin.json
    ├── OVERVIEW.md
    ├── CHANGELOG.md
    ├── icons/         # lint.svg / test-file.svg
    ├── locales/
    └── snippets/      # common / javascript / react / typescript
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

### javascript — JavaScript 与 TypeScript

版本 1.1.0，要求 Winc `>=0.2.713`，声明了 `node`、`npm`、`pnpm`、`yarn`、`bun`、`sh`、`powershell` 等进程权限，首次启用时需在 Winc 中确认。

- **运行**：`JavaScript: Run File`（工具栏按钮 / `ctrl+alt+n`）、带参数运行，TypeScript 可用 Node.js `--experimental-strip-types`、`tsx` 或 `ts-node` 运行。
- **测试**：`Test Current File` 与 `Run Test at Cursor`，按设置或项目 `node_modules` 自动选用 Vitest、Jest 或 `node --test`。
- **项目脚本**：按锁文件（`pnpm-lock.yaml` → `yarn.lock` → `bun.lock(b)` → npm）选择包管理器，执行 install / test / start / build / 任意 script。
- **检查与格式化**：`tsc --noEmit` 类型检查、ESLint 检查与修复、Prettier 格式化，诊断直接显示在编辑器中。
- **设置**：`typescriptRunner`（`node` / `tsx` / `ts-node`）、`testRunner`（`auto` / `vitest` / `jest` / `node`）、`lintOnSave`。
- **片段**：28 条 JS/TS 通用片段，另加 JavaScript 5 条、TypeScript 13 条、React（JS 与 TSX）5 条。

各插件的完整命令、设置、所需程序与已知限制见各自的 `OVERVIEW.md`（中英双语）；版本变更见 `CHANGELOG.md`。

## 安装与使用

1. 安装 Winc（见 [winc.si](https://winc.si)），确认版本满足插件的 `winc` 字段要求。
2. 克隆本仓库：

   ```sh
   git clone https://cnb.cool/dhjzz/winc-plugins.git
   ```

3. 在 Winc 中打开 **Settings → Plugins**，选择 **Add plugin → Choose ZIP Archive**，指向打包后的单个插件目录（例如 `dhj.html` 压缩成的 zip）；也可将插件目录注册为本地开发插件，改动即时生效。
4. 启用插件并按提示批准它请求启动的程序（`dhj.html` 无需批准任何程序）。
5. 在对应语言的文档中输入片段前缀，从补全列表中选择，或在命令面板中使用「插入代码片段」；`javascript` 插件的命令同时出现在工具栏、右键菜单与命令面板中。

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
