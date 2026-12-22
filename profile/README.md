<p>
  <img src="../assets/pickable-mark.svg" alt="Pickable mark" width="40" height="40" align="absmiddle" />
</p>

# Pickable

Pickable runs deterministic, read-only AI agent-readiness checks for public websites, APIs, and MCP servers. Zero Docker, zero account, no API key needed for read-only checks. Every finding carries the observed request/response evidence and a command to reproduce it.

## Surfaces

| Surface | Entry point | What it does |
| --- | --- | --- |
| **Web scanner** | [pickable.dev](https://pickable.dev) | Scan any public site, inspect per-check evidence and fix prompts, or browse the [leaderboard](https://pickable.dev/leaderboard). |
| **CLI & local MCP** | [`pickable` on PyPI](https://pypi.org/project/pickable/) [![PyPI version](https://img.shields.io/pypi/v/pickable)](https://pypi.org/project/pickable/) | `uvx pickable` checks `localhost`, staging, or production (`Python 3.10+`, standard library only, no account or telemetry). |
| **Hosted MCP & A2A** | `https://pickable.dev/mcp` · [`io.github.getpickable/pickable`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable) · [A2A agent card](https://pickable.dev/.well-known/agent-card.json) | Keyless read-only checks, stored public reports, and site comparisons. |
| **CI gate** | [`getpickable/agent-readiness-action`](https://github.com/getpickable/agent-readiness-action) | Gate pull requests on regressions with baselines, sticky PR comments, and check runs. |
| **Client plugins** | [`getpickable/plugins`](https://github.com/getpickable/plugins) | Claude Code and Cursor marketplaces, plus templates for 12 coding clients. |

Planned: `@pickable/edge` middleware.

## Quickstart

### CLI

Check a site or MCP server, gate on a baseline, reproduce a single finding, or run the local stdio MCP server:

```bash
uvx pickable test --url http://localhost:3000
uvx pickable test --mcp http://localhost:3001/mcp
uvx pickable test --url http://localhost:3000 --save-baseline
uvx pickable diff --baseline .pickable/baseline.json --url http://localhost:3000
uvx pickable test --url http://localhost:3000 --out run.json
uvx pickable reproduce PCK-CONT-003 --run run.json
uvx pickable mcp --allow-origin http://localhost:3000
```

### Coding agents

Claude Code plugin:

```text
/plugin marketplace add getpickable/plugins
/plugin install pickable@pickable
```

Or register the local MCP server directly:

```bash
claude mcp add pickable -- uvx pickable mcp --allow-origin http://localhost:3000
```

Codex (hosted, or local):

```bash
codex mcp add pickable --url https://pickable.dev/mcp
codex mcp add pickable -- uvx pickable mcp --allow-origin http://localhost:3000
```

Gemini CLI:

```bash
gemini mcp add --transport http pickable https://pickable.dev/mcp
```

Cursor: [Add to Cursor](https://cursor.com/en/install-mcp?name=pickable&config=eyJ1cmwiOiJodHRwczovL3BpY2thYmxlLmRldi9tY3AifQ%3D%3D)

VS Code: [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=pickable&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fpickable.dev%2Fmcp%22%7D)

Other clients: [12 client config templates](https://github.com/getpickable/plugins/tree/main/clients) for OpenCode, VS Code, Windsurf, Antigravity, Codex, Zed, Cline, Roo Code, Continue, Kiro, JetBrains Junie, and GitHub Copilot cloud agent.

### GitHub Actions

```yaml
- uses: getpickable/agent-readiness-action@v1
  with:
    url: https://preview.example.com
    baseline: .pickable/baseline.json
    github-token: ${{ secrets.GITHUB_TOKEN }}
    check-run: true
```

## Evidence

| Status | Meaning |
| --- | --- |
| `PASS` | The check ran and the observed response met the rule. |
| `WARNING` | The check ran and found a weak or partial signal worth fixing. It is not a failure. |
| `FAIL` | The check ran and the observed response violated the rule. The finding includes evidence and a reproduce command. |
| `UNKNOWN` / `NA` / `UNMEASURED` | The check could not be measured or does not apply. These stay separate from `FAIL` and never count as `PASS`. |

Scope: checks evaluate published technical signals. They do not guarantee AI task completion, referrals, search rankings, or revenue.

## Links

- [pickable.dev](https://pickable.dev)
- [Documentation](https://pickable.dev/docs)
- [Agent integration guide](https://pickable.dev/docs/agent-scan)
- [llms.txt](https://pickable.dev/llms.txt)
- [MCP server card](https://pickable.dev/.well-known/mcp/server-card.json)
- [A2A agent card](https://pickable.dev/.well-known/agent-card.json)
- [PyPI (`pickable`)](https://pypi.org/project/pickable/)
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable)
- [Security policy](../SECURITY.md)
- [Contributing](../CONTRIBUTING.md)
- [Contact (`yunus@pickable.dev`)](https://pickable.dev/contact)
