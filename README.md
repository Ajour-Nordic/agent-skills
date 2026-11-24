# Ajour agent skills

Agent skills for the [Ajour Public API](https://docs.ajour.dk). A skill teaches an AI coding agent (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and others) how to use the API safely.

| Skill | What it does |
|---|---|
| [`ajour-api`](skills/ajour-api/SKILL.md) | Read your Ajour sales, products and report figures with the read-only public API v1. |

## Install

```sh
npx skills add Ajour-Nordic/agent-skills
```

Or straight from the docs site:

```sh
npx skills add https://docs.ajour.dk
```

You need an API key from the Ajour back office (Settings → API keys). Keep it in the `AJOUR_API_KEY` environment variable. See the [docs](https://docs.ajour.dk/agent-skills/) for more.

The source of these files is the Ajour docs site. Changes are made there and copied here.

Copyright © Ajour Nordic ApS.
