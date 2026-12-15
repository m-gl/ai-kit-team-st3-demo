# ai-kit-team-st3-demo

Rolex-ST3 team skills, agents and tools — one Git repo that **Claude Code**, **GitHub Copilot CLI**
and **VS Code (Copilot Chat)** all subscribe to. No clone needed to use it; clone only to edit.

| | |
|---|---|
| Marketplace name | `st3` |
| Plugins | `st3-general`, `st3-performance` |
| Install IDs | `st3-general@st3`, `st3-performance@st3` |

```
.claude-plugin/marketplace.json                ← catalog of plugins in this repo
plugins/st3-general/                           ← catch-all team plugin
  .claude-plugin/plugin.json                   ← no "version" → every commit is an update
  skills/release-process/SKILL.md              ← AT → INT → VAL → PP → PROD (dummy)
plugins/st3-performance/                       ← separate plugin so it can be switched off
  .claude-plugin/plugin.json
  .mcp.json                                    ← Playwright MCP server
  skills/performance-testing/SKILL.md          ← dummy procedure using the Playwright tools
  skills/performance-testing/references/last-results.md   ← dummy
```

**Prerequisites:** read access to this private repo and working Git credentials for github.com
(`gh auth login` or SSH key). Node.js (`npx`) for the Playwright MCP server.

---

## Setup — once per device

**Easiest:** open a project repo that declares this kit (see `ai-kit-example-project`) and accept
the prompt. Otherwise:

### Claude Code
```sh
claude plugin marketplace add m-gl/ai-kit-team-st3-demo
claude plugin install st3-general@st3     --scope user
claude plugin install st3-performance@st3 --scope user
```
Then `/plugin` → **Marketplaces** → `st3` → enable auto-update (off by default for non-Anthropic marketplaces).

### GitHub Copilot CLI
```sh
copilot plugin marketplace add m-gl/ai-kit-team-st3-demo
copilot plugin install st3-general@st3
copilot plugin install st3-performance@st3
```
Then in `~/.copilot/settings.json` set `"autoUpdate": true` on the `st3` entry under `extraKnownMarketplaces`.

### VS Code (Copilot Chat)
1. Settings → enable `chat.plugins.enabled` (may be managed by your org).
2. Add `m-gl/ai-kit-team-st3-demo` to `chat.plugins.marketplaces`.
3. Agent Customizations editor (or Extensions view, search `@agentPlugins`) → install both plugins.

---

## Every day

Nothing to do. Ask in plain language — *"how do I release this?"*, *"performance-test the home page"*.
Or call directly in Claude Code: `/st3-general:release-process`, `/st3-performance:performance-testing`.

| | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|
| What's loaded | `/plugin` → Installed, `/skills`, `/mcp` | `copilot plugins list` | Agent Customizations |
| Updates | background; apply with `/reload-plugins` or new session | at session start (with autoUpdate) | automatic |
| Force update | `claude plugin marketplace update st3` then `claude plugin update <plugin>@st3` | `copilot plugin marketplace update st3` then `copilot plugin update <plugin>` | — |

## Turning things off (occasionally)

| | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|
| Whole plugin | `claude plugin disable st3-performance@st3` (add `--scope local` for one repo only) | `copilot plugin disable st3-performance` | Agent Customizations → Plugins |
| One skill | disable the plugin, or deny rule in `/permissions` | `copilot plugins disable release-process --skill` | Agent Customizations → Skills |
| MCP server | `/mcp` → `playwright` → Disable | `/mcp disable playwright` (session) · `copilot mcp disable playwright` (persistent) · `copilot --disable-mcp-server=playwright` (one launch) | MCP servers view → Stop/Disable |
| Re-enable | `enable` instead of `disable` | same | same |

> In a repo whose settings enable a plugin (like the example project), Copilot CLI refuses
> local enable/disable for that plugin and names the settings file that controls it.

---

## Growing it — rules

1. **New skill → put it in an existing plugin** (`st3-general` by default).
   Teammates get it with the next update, zero steps on their side.
2. **New plugin only when it needs its own on/off switch** — it brings an MCP server, is heavy,
   or is only relevant for some work (that's why `st3-performance` is separate). Each new plugin
   costs **every teammate one install per device**: add it to `marketplace.json`, the Setup section,
   and `enabledPlugins` in project repos that declare this kit.
3. **Plugin names are prefixed `st3-`** so they never clash with personal or other teams' plugins.
4. **Skill folder = `skills/<kebab-name>/SKILL.md`.** `name` must match the folder;
   `description` says *when* to use it (that's what triggers it).
5. **MCP servers** go in the plugin's `.mcp.json`, never inside a skill.
6. **Agents** go in `plugins/<plugin>/agents/<name>.md` in Claude format (VS Code reads it too).
7. **Don't put `version` in `plugin.json`** — every commit to `main` is then an update.
8. **No changing data in the kit** (test results, logs) — it would push an update to every
   teammate on every run. Point to where the data lives instead.
9. **Push = release.** Anything merged to `main` reaches the whole team; review via merge requests.

---

## PoC checklist

| # | Check | Claude Code | Copilot CLI | VS Code |
|---|---|---|---|---|
| 1 | Private marketplace adds & installs both plugins | ☐ | ☐ | ☐ |
| 2 | Both skills trigger from plain language (marker line appears) | ☐ | ☐ | ☐ |
| 3 | Playwright MCP starts from the plugin's `.mcp.json` | ☐ | ☐ | ☐ |
| 4 | Bump `rev` in a SKILL.md, push, new rev appears without a `version` bump | ☐ | ☐ | ☐ |
| 5 | Disable / re-enable plugin, skill, MCP server | ☐ | ☐ | ☐ |
| 6 | A teammate succeeds using only this README | ☐ | ☐ | ☐ |
