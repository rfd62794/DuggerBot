# DuggerBot

Personal AI agent infrastructure for one person, running on two home machines. DuggerBot is an MCP server that lets Claude and other coding agents ask which LLM provider to use, check spend and project state, keep notes between sessions and hand small coding jobs to a local agent. It was the successor to [TowerBot](https://github.com/rfd62794/TowerBot) (PrivyBot) and the step before [AgentFlow](https://rfditservices.com/projects/agentflow/).

> **Status: stopped (June 2026).** Development stopped at Phase 4b. The design was intentionally narrow (one user, one Telegram channel, no public API, per ADR-006), and its ideas moved into AgentFlow. The code and its design records are kept public as a reference.

## What's in it

| Part | What it does | Code |
|---|---|---|
| Provider router | Walks an ordered provider chain per task type (default: Gemini → Groq → Ollama → OpenRouter → Claude), skips any provider that fails its health check, and returns the first one available. | `duggerbot/router/` |
| Usage ledger | Records calls per provider per day in SQLite and enforces a hard daily cap on paid Claude API spend ($0.25/day, ADR-005). Over the cap, Claude is skipped. | `router/ledger.py` |
| MCP server | FastAPI + SSE on port 8001, bearer-token auth required from day one (ADR-007). A second token identifies a Devin session as a separate caller. | `duggerbot/mcp/` |
| Twin protocol | Two instances (a production tower and a dev laptop) see each other's presence and usage over a small REST API, and the production twin decides which one takes a task. | `duggerbot/twins/` |
| Context store | A SQLite key-value store exposed as MCP tools, used to keep notes and directive completion history between agent sessions. | `context_store.py` |
| Developer tools | MCP tools to verify a test floor, check coverage, read project state and open issues, read logs, and dispatch a job to a local Cline subprocess (300 s timeout). | `mcp/dev_tools.py` |
| RALPH loop | A heartbeat-driven research loop with "ponds" for YouTube, blog, Dev.to, calendar, GA4 and itch.io data, assembled into a morning round-up sent to Telegram. | `duggerbot/ralph/`, `heartbeat.py` |

Note on the router tools: `research`, `fast_lookup` and `local_inference` return the routing decision (provider, model, fallback chain tried, budget left), not a completion. The heartbeat loop makes the actual calls, through Gemini first and OpenRouter as the fallback.

## Design records

The decisions are written down rather than implied:

- `docs/sdd/SDD-001-DuggerBot.md`: the system design, problems and phase plan
- `docs/adr/`: ten ADRs, including the $0.25/day hard cap, auth tokens from day one, and "personal infrastructure, not a platform"
- `docs/issues/`: known issues, left open where they were open
- `docs/state/current.md`: the last recorded state

## Running it

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/rfd62794/DuggerBot
cd DuggerBot
uv sync --extra dev
cp .env.example .env.local      # fill in provider keys and MCP_AUTH_TOKEN
uv run python -m duggerbot.main # MCP server on :8001, SSE at /sse
```

Tests:

```bash
uv run pytest
```

258 tests, with an 80% coverage floor enforced in `pyproject.toml`. The last recorded run was 258 passed with 96 to 97% coverage on the router, MCP and twin modules (June 20, 2026).

## Known limits

- Built for one owner's Windows machines (NSSM service, Tailscale). It is not packaged for anyone else to deploy.
- Open issues at the stop: router coverage debt, and self-update failing under the Windows service account.
- The handlers are written to keep a Devin caller off the paid Claude provider, but that exclusion is computed and never applied to the route, and the server does not pass the caller through. Treat it as unfinished.
- The routing map lists five providers, but only the Gemini and OpenRouter clients are wired for the heartbeat's calls.

## License

MIT
