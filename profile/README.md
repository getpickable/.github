<p>
  <img src="../assets/pickable-mark.svg" alt="Pickable mark" width="40" height="40" align="absmiddle" />
</p>

# Pickable

Deterministic, read-only AI agent-readiness checks for public websites, APIs, and MCP servers. Every finding includes the observed evidence and how to reproduce it.

## Ways to use Pickable

| Surface | Entry point | What it does |
| --- | --- | --- |
| **Web scanner** | [pickable.dev](https://pickable.dev) | Scan any public site, inspect per-check evidence and free fix prompts, or browse the [leaderboard](https://pickable.dev/leaderboard). |
| **CLI & local MCP** | [`pickable` on PyPI](https://pypi.org/project/pickable/) | Run checks against `localhost`, staging, or production (`Python 3.10+`, standard library only, no account or telemetry). |
| **Hosted MCP & A2A** | `https://pickable.dev/mcp` · [`io.github.getpickable/pickable`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable) · [A2A agent card](https://pickable.dev/.well-known/agent-card.json) | No key needed for read-only checks, stored public reports, and site comparisons. |
| **CI & coding agents** | [`getpickable/agent-readiness-action`](https://github.com/getpickable/agent-readiness-action) · [`getpickable/plugins`](https://github.com/getpickable/plugins) | Gate pull requests on regressions and connect Claude Code, Cursor, VS Code, Codex, Gemini CLI, OpenCode, Windsurf, and more. |

## Quickstart

### CLI & local MCP

```bash
uvx pickable test --url http://localhost:3000
uvx pickable test --mcp http://localhost:3001/mcp
uvx pickable mcp --allow-origin http://localhost:3000
```

### Coding agents

Claude Code:

```text
/plugin marketplace add getpickable/plugins
/plugin install pickable@pickable
```

Codex and Gemini CLI (hosted server, no key required):

```bash
codex mcp add pickable --url https://pickable.dev/mcp
gemini mcp add --transport http pickable https://pickable.dev/mcp
```

### GitHub Actions

```yaml
- uses: getpickable/agent-readiness-action@v1
  with:
    url: https://preview.example.com
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Evidence & scope

Every finding reports what was observed along with a reproducible command or request evidence. `UNKNOWN`, `NA`, `UNMEASURED`, and `WARNING` are kept separate from `FAIL`—a check that could not be measured is never reported as a failure or a pass. These checks evaluate published technical signals and do not guarantee AI task completion, referrals, search rankings, or revenue.

## Links

- [pickable.dev](https://pickable.dev)
- [Documentation](https://pickable.dev/docs)
- [Agent integration guide](https://pickable.dev/docs/agent-scan)
- [llms.txt](https://pickable.dev/llms.txt)
- [PyPI](https://pypi.org/project/pickable/)
- [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable)
- [Contact (`yunus@pickable.dev`)](https://pickable.dev/contact)
