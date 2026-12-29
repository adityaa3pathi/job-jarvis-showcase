# Job Jarvis

An AI agent that finds jobs, ranks them against your profile, and helps you prepare honest applications. You always press Submit or Send yourself.

This is a public snapshot of a private project. Personal data, deployment workflows and history are left out, and the example profile is fictional.

## What it does

- **Finds jobs:** reads job boards, public job APIs, RSS feeds and company career pages. Repeats are merged and off-target posts are dropped, each with a reason.
- **Ranks them:** combines embeddings, keyword rules and an LLM judge, with limits on experience and location.
- **Tailors a resume:** every line must trace back to a fact sheet you confirmed. A separate checker blocks invented tools, numbers and seniority.
- **Helps with forms and outreach:** a browser extension suggests answers from saved facts, and drafts wait for your approval.
- **Reports:** a daily Telegram digest, a tracker, interview prep, and an MCP server for AI assistants.

## Stack

Python 3.12, FastAPI, LangGraph, Gemini with an Amazon Bedrock fallback, FastEmbed, SQLite or Turso, Next.js, TypeScript, Playwright, Docker, GitHub Actions.

## Where to look

| Path | What is there |
|---|---|
| `src/jobagent/discovery` | One adapter per job source |
| `src/jobagent/rank.py` | Ranking |
| `src/jobagent/truth.py` | The checker that blocks unsupported claims |
| `src/jobagent/resume` | Resume tailoring |
| `evals` | Scored evals, including a held-out set for the checker |
| `web` | Next.js interface |
| `extension` | Browser extension |

## Run the tests

```bash
uv sync --all-extras
cp facts.example.yaml facts.yaml
uv run pytest -q
```

Secrets go in `~/.config/jobagent/secrets.env`; `.env.example` lists the names.

## Source access

`policy.yaml` controls every source. Sites that restrict automated access are off by default. Check a site's terms before switching one on.
