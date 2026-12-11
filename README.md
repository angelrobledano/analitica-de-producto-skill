# Product Analytics Skill

**English** · [Español](./README.es.md)

An AI agent skill that audits your product analytics: tracking plans, events, funnels, retention, North Star, dashboards, experiments and metric definitions. Every finding comes prioritized by impact and with a concrete fix.

It follows the open [Agent Skills](https://agentskills.io) standard (`SKILL.md`), so it works in Claude, Claude Code, Codex, Antigravity, Cursor, Gemini CLI, GitHub Copilot and any compatible tool.

Two versions, same content:

| Folder | Language | Commands |
|---|---|---|
| `skills/product-analytics/` | English | `/tracking` `/plan` `/funnel` `/retention` `/northstar` `/dashboard` `/experiment` `/metric` |
| `skills/analitica-de-producto/` | Spanish | `/tracking` `/plan` `/funnel` `/retencion` `/northstar` `/dashboard` `/experimento` `/metrica` |

Install the one that matches the language you work in. Created by [Ángel Robledano](https://angelrobledano.com).

## Commands

| Command | What it does |
|---|---|
| `/tracking` | Audits your instrumentation: naming, duplicates, properties, identity, orphan events |
| `/plan` | Designs a tracking plan from scratch, starting from business questions |
| `/funnel` | Diagnoses where and why conversion drops |
| `/retention` | Analyzes retention curves, cohorts and the aha moment |
| `/northstar` | Defines or reviews your North Star and its input tree |
| `/dashboard` | Checks whether a dashboard actually helps you decide something |
| `/experiment` | Validates an A/B test and recommends ship, discard or keep running |
| `/metric` | Reviews a metric definition (and its SQL, if any) |

It also understands natural language: "why does conversion drop between step 2 and step 3?" or "can I stop this test now?".

Outside Claude, the commands are not registered as native slash commands. That's fine: type them in the chat with the skill active and the agent understands them, because they are defined in the instructions.

## Installation

In every case you install the skill folder (with its `SKILL.md` inside). Clone the repo first:

```bash
git clone https://github.com/angelrobledano/analitica-de-producto-skill.git
cd analitica-de-producto-skill
```

The examples below use the English version. For the Spanish one, swap `product-analytics` for `analitica-de-producto`.

### Claude (web and desktop app)

1. Download [`product-analytics.skill`](./product-analytics.skill) (Spanish: [`analitica-de-producto.skill`](./analitica-de-producto.skill)).
2. In Claude, open Settings and find the skills section.
3. Upload the file and enable it.

### Claude Code

```bash
# All your projects
cp -r skills/product-analytics ~/.claude/skills/
# One project only
cp -r skills/product-analytics .claude/skills/
```

### OpenAI Codex (CLI, IDE and app)

```bash
# All your projects
cp -r skills/product-analytics ~/.agents/skills/
# One project only
cp -r skills/product-analytics .agents/skills/
```

Invoke it with `$product-analytics` or `/skills`, or let Codex pick it on its own.

### Google Antigravity

```bash
# All your projects
cp -r skills/product-analytics ~/.gemini/antigravity/skills/
# One project only
cp -r skills/product-analytics .agents/skills/
```

Invoke it with `/product-analytics`.

### Gemini CLI

```bash
cp -r skills/product-analytics ~/.gemini/skills/
# or in the project: .gemini/skills/
```

### Cursor

```bash
cp -r skills/product-analytics ~/.cursor/skills/
# or in the project: .cursor/skills/
```

Cursor also reads `~/.claude/skills/`, so if you already have it in Claude Code you don't need to copy it again.

### GitHub Copilot (CLI, coding agent and VS Code agent mode)

```bash
cp -r skills/product-analytics ~/.copilot/skills/
# or in the project: .github/skills/
```

### With the `skills` installer (any tool)

```bash
npx skills add angelrobledano/analitica-de-producto-skill
```

> Paths change from time to time. If your tool doesn't detect the skill, check its skills documentation and restart the agent.

## What it needs to work

It doesn't look at your product from the outside. Give it what you have: an event export (CSV), dashboard screenshots, your tracking plan, a SQL query or experiment results. If something is missing, it will ask.

Before sharing company data, check what you're allowed to send, and anonymize user and account IDs if in doubt.

## Contributing

Missing an audit or a check? Open an issue or a pull request. I'll keep improving it with your feedback.

## License

[MIT](./LICENSE)
