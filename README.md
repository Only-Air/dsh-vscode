# dsh-vscode — DSH × VS Code 伴侣 bundle

给 DeepSeek Harness 的 profile 加一个 `vscode-workspace` 技能，教 agent 使用 [VS Code 扩展](https://github.com/Only-Air/dsh-vscode-bridge) 通过 MCP 暴露的编辑器 / 终端 / 调试工具：

- `mcp__vscode__get_editor_context` —— 当前文件、语言、选中内容、诊断、打开的编辑器
- `mcp__vscode__open_file` —— 在 VS Code 里打开文件并跳到指定行
- `mcp__vscode__show_diff` —— 把整文件修改以并排 diff 展示
- `mcp__vscode__get_diagnostics` / `get_selection`
- `run_in_terminal` / `get_terminal_output` / `start_debugging`

它只加技能，不建立连接，也不带工具；连接和工具都在 VS Code 扩展里。

## 安装

前置：DSH（Tauri 桌面端或 CLI profile）能正常启动。

1. 从 [Releases](https://github.com/Only-Air/dsh-vscode/releases) 下载 `dsh-vscode-0.1.0.zip`，解压后把里面的 `dsh-vscode` 目录放到固定位置，例如 `%USERPROFILE%\.dsh\bundles\dsh-vscode`。
2. 在要装技能的 profile 里建 junction（桌面端用 `desktop`，CLI ACP 用 `acp`）：

```powershell
$bundle  = "$env:USERPROFILE\.dsh\bundles\dsh-vscode"
$profile = "$env:USERPROFILE\.dsh\profiles\desktop"
New-Item -ItemType Directory -Path "$profile\node_modules\@local" -Force | Out-Null
New-Item -ItemType Junction -Path "$profile\node_modules\@local\dsh-vscode" -Target $bundle | Out-Null
```

3. 编辑 `$profile\package.json`，在现有 JSON 里追加（不要覆盖已有的 dependencies / bundles）：

```json
{
  "dependencies": {
    "@local/dsh-vscode": "link:C:/Users/你的用户名/.dsh/bundles/dsh-vscode"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@local/dsh-vscode"
      ]
    }
  }
}
```

4. 重启 DSH（Tauri 桌面端重启一次；CLI 重开 profile）。
5. 验证：新会话问「列出你能用的技能」，应出现 `vscode-workspace`。

## 说明

- 技能只有在 VS Code 扩展运行、且 DSH 已连上它的 MCP 端点时才有实际效果；否则 agent 会缺工具。
- 本 bundle 通过 `cordis.patch.yml` 挂 `vscode-workspace` 技能目录，不改 DSH 默认技能目录，也不复制技能文件。
- 扩展负责把 MCP 端点写进 `desktop` profile 的 `cordis.patch.yml`；详见[扩展仓库](https://github.com/Only-Air/dsh-vscode-bridge)。
