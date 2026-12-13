<p align="center"><img src="assets/icon.png" width="112" height="112" alt="PCB chip with a terminal prompt"></p>

<h1 align="center">EasyEDA Pro · Codex Skill</h1>

<p align="center">
  Use Codex with the desktop client's built-in CLI or MCP to edit schematics and PCBs, check designs, and export manufacturing files.
</p>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>
<p align="center">
  <a href="SKILL.md"><img alt="Codex Skill" src="https://img.shields.io/badge/Codex-Skill-24292f?style=flat-square"></a>
  <a href="https://github.com/easyeda/easyeda-client-cli"><img alt="EasyEDA Pro 4.1.70 or newer" src="https://img.shields.io/badge/EasyEDA%20Pro-4.1.70%2B-0969da?style=flat-square"></a>
  <a href="#3-register-mcp-optional"><img alt="MCP over stdio" src="https://img.shields.io/badge/MCP-stdio-8250df?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-1a7f37?style=flat-square"></a>
</p>

<p align="center">
  <a href="#installation">Get started</a> · <a href="#example-prompts">Example prompts</a> · <a href="#troubleshooting">Troubleshooting</a> · <a href="#reference">Reference</a>
</p>

This community-maintained skill provides Codex workflows and reference material. The EasyEDA Pro desktop client supplies the editor, CLI, and MCP server.

## Installation

### 1. Check the desktop client

Install **EasyEDA Pro desktop V4.1.70 or later** and open the editor. The local bridge and editor sessions require the desktop client. The international executable is `easyeda-pro`, and the mainland China executable is `lceda-pro`. These examples use the international executable. If your terminal cannot find it, add its directory to `PATH` and reopen the terminal, or use the executable's absolute path. [Official desktop downloads](https://easyeda.com/page/download)

~~~powershell
# Windows PowerShell
$eda = (Get-Command easyeda-pro -CommandType Application -ErrorAction Stop).Source
& $eda doctor | Out-String
& $eda session list | Out-String
~~~

~~~bash
# macOS or Linux, with the executable on PATH
easyeda-pro doctor
easyeda-pro session list
~~~

### 2. Install the skill

In PowerShell, Bash, or Zsh, clone the repository into your Codex user skills directory.

~~~shell
git clone https://github.com/MeteorCodes/easyeda-pro-cli.git "$HOME/.agents/skills/easyeda-pro-cli"
~~~

You can also [download the ZIP](https://github.com/MeteorCodes/easyeda-pro-cli/archive/refs/heads/main.zip) and extract the whole directory to either location below. Keep the `agents/` and `references/` directories alongside `SKILL.md`.

| Scope | Installed file |
| --- | --- |
| User | `~/.agents/skills/easyeda-pro-cli/SKILL.md` |
| Project | `<repository-root>/.agents/skills/easyeda-pro-cli/SKILL.md` |

If the skill is already installed, update the existing directory. Select `$easyeda-pro-cli` in Codex. Restart Codex if the skill does not appear. [Codex skill discovery locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

### 3. Register MCP (optional)

The skill also supports the terminal CLI. To call the MCP tools from Codex, register the desktop client's stdio server. If a server with the same name is already enabled and points to your current client, continue to verification.

~~~powershell
# Windows PowerShell
codex mcp get easyeda-pro
$eda = (Get-Command easyeda-pro -CommandType Application -ErrorAction Stop).Source
codex mcp add easyeda-pro -- $eda --mcp stdio
codex mcp get easyeda-pro
~~~

~~~bash
# macOS or Linux, with the executable on PATH
codex mcp get easyeda-pro
eda="$(command -v easyeda-pro)" && codex mcp add easyeda-pro -- "$eda" --mcp stdio
codex mcp get easyeda-pro
~~~

> [!TIP]
> For the mainland China build, use `lceda-pro` as the executable. The name immediately after `codex mcp add` is the server label and may stay `easyeda-pro`. Restart Codex Desktop or start a new Codex CLI session after registration.

### 4. Verify the connection

Try the following prompt in Codex.

> Use $easyeda-pro-cli to run doctor and session.list through the EasyEDA Pro MCP and list the current editor sessions.

Check that `connected` and `versionMatch` are `true`. Use `session.list` to identify an active session for the target project. If the list is empty, open the project in the desktop editor and check again. If the session's `path` is empty, confirm the target through the project tree or the current-project API.

## Example prompts

| Task | Prompt |
| --- | --- |
| Inspect a project | Use `$easyeda-pro-cli` to list the schematic sheets and PCBs in the current project. |
| Edit a schematic | Use `$easyeda-pro-cli` to place the components on the specified sheet, wire them using my pin table, and verify the resulting nets. |
| Run design checks | Use `$easyeda-pro-cli` to run DRC on the current PCB and summarize the findings by severity. |
| Export manufacturing files | Use `$easyeda-pro-cli` to export Gerber and pick-and-place files for the selected PCB to my output directory. |
| Validate source files | Use `$easyeda-pro-cli` to validate my `.esch2` file and summarize errors and warnings. |

Depending on the installed API, you can also export netlists, BOMs, and STEP files or validate source files such as `.epcb2` and `.epan2` in an `.eprj3` folder project.

## Troubleshooting

> [!NOTE]
> Codex MCP `doctor` and `session.list` were verified on Windows ARM64 with the mainland China desktop build `4.1.128.eafc08c8`. The macOS and Linux examples follow the official CLI usage. Check the installed `--help` or MCP `help` for version-specific commands and parameters.

| Symptom | What to check |
| --- | --- |
| The terminal cannot find the command | Reopen the terminal and check `PATH` and the executable name for your edition. |
| PowerShell shows no CLI output | Collect the output with `& $eda doctor \| Out-String`. |
| Codex does not list the MCP tools | Restart Codex and check the MCP configuration and executable path. |
| `connected: false` | Open the desktop client and compare the result of `doctor` in a regular user terminal. If it behaves differently in a sandbox, check access to the client log directory. |
| Version mismatch or stale session | Confirm which installation Codex launches, restart the relevant processes, and list sessions again. |

## Reference

The skill instructions and repository reference files are written in Simplified Chinese.

| Skill file | Contents |
| --- | --- |
| [SKILL.md](SKILL.md) · [Codex skill metadata](agents/openai.yaml) | Skill entry point, workflow, and default prompt |
| [CLI and MCP](references/cli-mcp.md) | Commands, modes, responses, and connection diagnostics |
| [Extension API](references/api-reference.md) | API entry points for projects, schematics, PCBs, and exports |
| [Development and verification](references/development-guidelines.md) | Editing, synchronization, inspection, and extension packaging |
| [Project file formats](references/project-formats.md) | `.eprj3` folder projects and source file validation |

- [Official CLI and AI guides](https://github.com/easyeda/easyeda-client-cli) · [AI workflow guide](https://github.com/easyeda/easyeda-client-cli/blob/main/cli-for-ai.md)
- [Extension API reference](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) · [Project file format overview](https://github.com/easyeda/easyeda-client-cli/blob/main/easyeda-format.md)
- [Codex MCP configuration](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

## Contributing and license

Use [Issues](https://github.com/MeteorCodes/easyeda-pro-cli/issues) to report problems or suggest improvements. Include your OS and architecture, client version, CLI command or MCP command path, and sanitized output. Verify new examples against the target version's help or a live call.

The skill and documentation are licensed under [MIT](LICENSE). The EasyEDA Pro client and its bundled components are subject to their own terms.
