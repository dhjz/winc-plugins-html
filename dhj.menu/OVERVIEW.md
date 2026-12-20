# 在终端打开XX

在项目名、文件、目录与编辑区的右键菜单中添加「在终端打开 OpenCode」与「在终端打开 Codex」。点击后在项目目录或所选目录新建 Winc 终端标签并启动对应命令行工具，直接进入其交互界面。

- 在**目录**上右键：在该目录中启动（工作目录为所点目录）。
- 在项目名、文件或编辑区右键：在项目根目录启动。

## 所需程序

- 需在「设置 → 模块」中开启终端模块，命令在 Winc 内置终端中运行。
- 需已安装 OpenCode 或 Codex，并能在 `PATH` 中找到；也可以在插件设置中填写命令名或完整路径。
- 首次使用时批准 `sh`（macOS/Linux）或 `powershell`（Windows）进程权限。
- 仅用于本地项目。远程项目（SSH / WSL）中不显示这些入口，因为命令会在远端主机上执行，本机的命令名与路径不适用。

## 菜单

| 菜单项 | 位置 | 工作目录 | 命令 |
| --- | --- | --- | --- |
| 在终端打开 OpenCode | 项目名、文件、编辑区右键菜单 | 项目根目录 | `dhj.menu.open-opencode` |
| 在终端打开 OpenCode | 目录右键菜单 | 所点目录 | `dhj.menu.open-opencode-folder` |
| 在终端打开 Codex | 项目名、文件、编辑区右键菜单 | 项目根目录 | `dhj.menu.open-codex` |
| 在终端打开 Codex | 目录右键菜单 | 所点目录 | `dhj.menu.open-codex-folder` |

命令面板中对应四个命令：「OpenCode：在终端中打开项目」「OpenCode：在终端中打开所选目录」「Codex：在终端中打开项目」「Codex：在终端中打开所选目录」。

## 设置

### 在哪里填

**推荐：** Winc 里打开「设置 → 插件 → dhj.menu → 设置」，填写「OpenCode 命令」和「Codex 命令」两个输入框，立即生效，不用改文件。

也可以直接改 Winc 数据目录下 `config.json` 的 `plugins.settings.dhj.menu`（便携版是 `data\config.json`）：

```jsonc
"plugins": {
  "settings": {
    "dhj.menu": {
      "opencodeCommand": "C:\\Tools\\opencode\\opencode.exe",
      "codexCommand": "codex"
    }
  }
}
```

### 在 plugin.json 里的字段

| 用途 | plugin.json 字段 | OpenCode | Codex |
| --- | --- | --- | --- |
| 定义设置项 | `contributes.settings[].key` | `opencodeCommand` | `codexCommand` |
| 默认值（界面没填时使用） | `contributes.settings[].default` | `""`（空 = 用 `opencode`） | `""`（空 = 用 `codex`） |
| 输入框占位提示 | `contributes.settings[].placeholder` | `opencode` | `codex` |
| macOS/Linux：作为 `$1` 传给 `sh` 脚本 | `contributes.commands[].args.default` 最后一项 | `${setting:opencodeCommand}` | `${setting:codexCommand}` |
| Windows：作为 PowerShell 环境变量 | `contributes.commands[].env.windows` | `PLUGIN_OPENCODE: "${setting:opencodeCommand}"` | `PLUGIN_CODEX: "${setting:codexCommand}"` |

对应结构（只保留相关字段）：

```jsonc
// dhj.menu/plugin.json
"contributes": {
  "settings": [
    {
      "key": "opencodeCommand",     // 设置项 ID，命令里用 ${setting:opencodeCommand} 引用
      "type": "string",
      "default": "",                // 改这里可改默认值；设置页填过的值会覆盖它
      "placeholder": "opencode"
    }
  ],
  "commands": [
    {
      "id": "open-opencode",
      "args": {
        "default": ["-c", "…", "sh", "${setting:opencodeCommand}"],   // macOS/Linux 读取为 $1
        "windows": ["-NoProfile", "-Command", "… $env:PLUGIN_OPENCODE …"]
      },
      "env": {
        "windows": {
          "PLUGIN_OPENCODE": "${setting:opencodeCommand}"             // Windows 读取为 $env:PLUGIN_OPENCODE
        }
      }
    }
  ]
}
```

改 `default` 只影响“从未在设置页填过”的情况，改完需要重新打包/重装插件。设置页填的值保存在 `config.json` 的 `plugins.settings.dhj.menu` 里，不会被 `default` 覆盖。

### 可以填什么

| 设置 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `opencodeCommand` | 字符串 | 空 | 启动 OpenCode 的命令名或完整路径。留空时使用 `opencode`，在 `PATH` 中查找。 |
| `codexCommand` | 字符串 | 空 | 启动 Codex 的命令名或完整路径。留空时使用 `codex`，在 `PATH` 中查找。 |

两个设置都可以填写：

- `opencode` —— `PATH` 中的命令；Windows 下 PowerShell 包装脚本会解析到 `opencode.cmd`。
- `opencode.cmd` —— 明确指定 npm 生成的命令包装文件。
- `C:\Tools\opencode\opencode.exe` 或 `~/bin/opencode` —— 完整路径。

只填写要启动的程序，不支持附加参数。

## 添加更多工具

菜单项在 `plugin.json` 中静态声明。要增加其他工具，复制 OpenCode 对应的配置：

1. 在 `contributes.settings` 中增加一个 `string` 设置，例如 `cursorCommand`。
2. 在 `contributes.commands` 中增加两个命令：一个 `cwd` 为 `${project:root}`（项目、文件、编辑区菜单用），一个 `cwd` 为 `${file:dir}`（目录菜单用，在目录上右键时 `${file:dir}` 即所点目录）。把两段脚本里的默认命令名 `opencode` 换成新命令名，并把环境变量 `PLUGIN_OPENCODE` 换成新名称。
3. 在 `contributes.menus` 中增加两条菜单项：项目根目录命令用 `"where": ["project", "file", "editor"]`，目录命令用 `"where": ["folder"]`。

---

# Open XX in Terminal

Adds "Open OpenCode in Terminal" and "Open Codex in Terminal" to the project, file, folder and editor context menus. Each entry starts the matching command-line tool in the project folder or the selected folder in a new Winc terminal tab, so its interactive interface is ready to use right away.

- Right-clicking a **folder** starts the tool in that folder.
- Right-clicking the project name, a file or the editor starts the tool in the project root.

## Requirements

- The Winc terminal module must be enabled (Settings → Modules). The commands run in Winc's integrated terminal.
- OpenCode or Codex must be installed and available on `PATH`, or its command name or full path must be configured in the plugin settings.
- On first use, approve the `sh` (macOS/Linux) or `powershell` (Windows) process permission.
- Local projects only. The entries are hidden in remote projects (SSH / WSL) because the command would run on the remote host, where the local command name or path does not apply.

## Menus

| Menu entry | Where | Working folder | Command |
| --- | --- | --- | --- |
| Open OpenCode in Terminal | Project name, file and editor context menus | Project root | `dhj.menu.open-opencode` |
| Open OpenCode in Terminal | Folder context menu | The clicked folder | `dhj.menu.open-opencode-folder` |
| Open Codex in Terminal | Project name, file and editor context menus | Project root | `dhj.menu.open-codex` |
| Open Codex in Terminal | Folder context menu | The clicked folder | `dhj.menu.open-codex-folder` |

The command palette lists four commands: "OpenCode: Open Project in Terminal", "OpenCode: Open Folder in Terminal", "Codex: Open Project in Terminal" and "Codex: Open Folder in Terminal".

## Settings

### Where to set it

**Recommended:** in Winc open Settings → Plugins → dhj.menu → Settings and fill in the "OpenCode command" and "Codex command" fields. The values take effect immediately; no file needs to be edited.

You can also edit `plugins.settings.dhj.menu` in `config.json` inside Winc's data folder (`data\config.json` for the portable build):

```jsonc
"plugins": {
  "settings": {
    "dhj.menu": {
      "opencodeCommand": "C:\\Tools\\opencode\\opencode.exe",
      "codexCommand": "codex"
    }
  }
}
```

### Where it lives in plugin.json

| Purpose | plugin.json field | OpenCode | Codex |
| --- | --- | --- | --- |
| Setting definition | `contributes.settings[].key` | `opencodeCommand` | `codexCommand` |
| Default value (used when the field is empty) | `contributes.settings[].default` | `""` (empty = `opencode`) | `""` (empty = `codex`) |
| Input placeholder | `contributes.settings[].placeholder` | `opencode` | `codex` |
| macOS/Linux: passed as `$1` to the `sh` script | last item of `contributes.commands[].args.default` | `${setting:opencodeCommand}` | `${setting:codexCommand}` |
| Windows: PowerShell environment variable | `contributes.commands[].env.windows` | `PLUGIN_OPENCODE: "${setting:opencodeCommand}"` | `PLUGIN_CODEX: "${setting:codexCommand}"` |

The matching structure (only relevant fields):

```jsonc
// dhj.menu/plugin.json
"contributes": {
  "settings": [
    {
      "key": "opencodeCommand",     // setting ID, referenced as ${setting:opencodeCommand}
      "type": "string",
      "default": "",                // change this to change the default; a value set in Settings overrides it
      "placeholder": "opencode"
    }
  ],
  "commands": [
    {
      "id": "open-opencode",
      "args": {
        "default": ["-c", "…", "sh", "${setting:opencodeCommand}"],   // read as $1 on macOS/Linux
        "windows": ["-NoProfile", "-Command", "… $env:PLUGIN_OPENCODE …"]
      },
      "env": {
        "windows": {
          "PLUGIN_OPENCODE": "${setting:opencodeCommand}"             // read as $env:PLUGIN_OPENCODE on Windows
        }
      }
    }
  ]
}
```

Changing `default` only affects installs where the field has never been filled in, and requires repacking/reinstalling the plugin. Values entered in the settings page are stored in `config.json` under `plugins.settings.dhj.menu` and are not overwritten by `default`.

### Accepted values

| Setting | Type | Default | Meaning |
| --- | --- | --- | --- |
| `opencodeCommand` | string | empty | Command name or full path used to start OpenCode. Empty uses `opencode`, looked up in `PATH`. |
| `codexCommand` | string | empty | Command name or full path used to start Codex. Empty uses `codex`, looked up in `PATH`. |

Either setting accepts:

- `opencode` — a command on `PATH`; on Windows the PowerShell wrapper resolves `opencode.cmd` as well.
- `opencode.cmd` — an explicit npm command shim.
- `C:\Tools\opencode\opencode.exe` or `~/bin/opencode` — a full path.

The value names the program to start only; arguments are not supported.

## Adding another tool

Menu entries are declared statically in `plugin.json`. To add another tool, copy the OpenCode blocks:

1. Add a `string` setting such as `cursorCommand` under `contributes.settings`.
2. Add two commands under `contributes.commands`: one with `cwd` set to `${project:root}` (for the project, file and editor menus) and one with `cwd` set to `${file:dir}` (for the folder menu, where `${file:dir}` is the clicked folder). Replace the default name `opencode` in both scripts and rename the `PLUGIN_OPENCODE` environment variable.
3. Add two menu entries under `contributes.menus`: the project-root command with `"where": ["project", "file", "editor"]`, and the folder command with `"where": ["folder"]`.
