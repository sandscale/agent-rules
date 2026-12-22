# Sandscale rules and MCP configuration for coding agents

Sandscale gives every coding agent its own machine: isolated Firecracker microVM sandboxes, reached through the hosted Sandscale MCP server `https://mcp.sandscale.dev/mcp`. This repository holds, for each agent that has no Sandscale plugin, two things:

- a short rule (or instructions file) that tells the agent when to move heavy or risky work (full builds, whole test suites, installs, Docker, untrusted code, long jobs, browsers, parallel experiments) to a Sandscale box, and which tools to use;
- the one MCP entry that connects the agent to Sandscale. Every agent signs in with OAuth in the browser; no key or token goes in any file.

Using Claude Code, Codex, Cursor or Gemini CLI? Use the plugin instead:

| Agent | Install |
| - | - |
| Claude Code | `/plugin marketplace add sandscale/plugins`, then `/plugin install sandscale@sandscale` |
| Codex CLI | `codex plugin marketplace add sandscale/plugins`, then `codex plugin add sandscale@sandscale` |
| Cursor | `git clone https://github.com/sandscale/cursor-plugin ~/.cursor/plugins/local/sandscale` |
| Gemini CLI | `gemini extensions install https://github.com/sandscale/gemini-cli-sandscale` |

## How to use this repository

Each folder is one agent. Files outside `home/` go in your project at the path shown. Files under `home/` go in your home directory at the path shown. A file that holds `<!-- sandscale:begin -->` and `<!-- sandscale:end -->` is a section: paste it into the file of that name (create the file if you have none). A JSON file shows the one entry to add: merge the `sandscale` entry into the file you have and keep your other entries.

From your project folder, with this repository cloned next to it (`git clone https://github.com/sandscale/agent-rules`):

| Agent | Rule or instructions | MCP server | Sign in |
| - | - | - | - |
| OpenCode | paste `agents_md/AGENTS.md` into `AGENTS.md` | merge `opencode/opencode.json` into `opencode.json` | `opencode mcp auth sandscale` |
| Cline | copy `cline/.clinerules/sandscale.md` to `.clinerules/` | merge `cline/home/.cline/data/settings/cline_mcp_settings.json` (CLI), or add the same entry from the MCP Servers panel (IDE) | from the MCP Servers panel |
| Goose | paste `goose/.goosehints` into `.goosehints` | add the entry in `goose/home/.config/goose/config.yaml` under `extensions:` in `~/.config/goose/config.yaml` | on first use |
| GitHub Copilot | paste `copilot/.github/copilot-instructions.md` into `.github/copilot-instructions.md` | merge `copilot/home/.copilot/mcp-config.json` into `~/.copilot/mcp-config.json` | on first use |
| VS Code (agent mode) | copy `vscode/.github/instructions/sandscale.instructions.md` to `.github/instructions/` | merge `vscode/.mcp.json` into `.mcp.json` | when VS Code asks, or from the server's Start action |
| VSCodium | copy `vscodium/.github/instructions/sandscale.instructions.md` to `.github/instructions/` | merge `vscodium/.vscode/mcp.json` into `.vscode/mcp.json` | from the server's Start action |
| Windsurf (Devin Desktop) | copy `windsurf/.devin/rules/sandscale.md` to `.devin/rules/` | merge `windsurf/home/.config/devin/mcp_config.json` into `~/.config/devin/mcp_config.json` | from the MCPs tab, or `devin mcp login sandscale` |
| Kiro | copy `kiro/.kiro/steering/sandscale.md` to `.kiro/steering/` | merge `kiro/home/.kiro/settings/mcp.json` into `~/.kiro/settings/mcp.json` | when Kiro asks |
| Antigravity | copy `antigravity/.agents/rules/sandscale.md` to `.agents/rules/` | merge `antigravity/home/.gemini/config/mcp_config.json` into `~/.gemini/config/mcp_config.json` | when Antigravity asks |
| Cursor (rule and MCP only) | copy `cursor/.cursor/rules/sandscale.mdc` to `.cursor/rules/` | merge `cursor/home/.cursor/mcp.json` into `~/.cursor/mcp.json` | Connect on `sandscale` in Cursor's MCP settings |
| Zed | paste `agents_md/AGENTS.md` into `AGENTS.md` (Zed uses the first of `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `AGENTS.md`; if your project has one of the earlier files, paste the section there) | add the `sandscale` entry of `zed/home/.config/zed/settings.json` under `context_servers` in `~/.config/zed/settings.json` (or Settings, AI, MCP Servers, Add Remote Server, with the URL `https://mcp.sandscale.dev/mcp` and no header). The settings file usually holds comments: edit it by hand in Zed (`zed: open settings file`); do not run it through a JSON tool | Zed asks you to sign in when the server first starts |
| Any agent that reads AGENTS.md (Codex, Amp, Jules and others) | paste `agents_md/AGENTS.md` into `AGENTS.md` | the agent's own MCP setup, with the address `https://mcp.sandscale.dev/mcp` | the agent's own OAuth sign-in |

Any other MCP client: `generic/mcp.json` has the `sandscale` entry in the `mcpServers` shape most clients read (`type: http`, `url`). If your client uses another file or key, add a remote (streamable HTTP) server at `https://mcp.sandscale.dev/mcp` and sign in with OAuth when the client asks.

Not here yet: Roo Code and Trae. Neither signs in to a remote MCP server with OAuth today, and Sandscale puts no key in any file.

## Data

These files are Markdown, JSON and YAML only. They run no code on your computer. When the agent calls a Sandscale tool, the request goes to `mcp.sandscale.dev` and runs as you, with your plan and permissions. Every limit and permission is decided by the server.

## Links

- Docs: https://sandscale.dev/docs/guides/connect-claude-chatgpt
- Product: https://sandscale.dev/sandboxes/mcp
- Sign up: https://cloud.sandscale.dev/auth/signup
- Support: https://sandscale.dev/support
- Privacy: https://sandscale.dev/privacy
- Terms: https://sandscale.dev/terms

## License

MIT. These files are generated from Sandscale's plugin source; changes made here directly are replaced by the next release. Sandscale the product is a service of Sandscale, Inc.; using it is covered by the [Sandscale terms](https://sandscale.dev/terms).
