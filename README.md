# NeCL Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-9370DB.svg)](./LICENSE)
[![Built by NeCL](https://img.shields.io/badge/Built_by-NeCL-9370DB)](https://neclco.com)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Skills-9370DB)](https://claude.com/claude-code)

> **Production-tested Claude Code Skills by [NeCL](https://neclco.com).** Extracted from how we run our own content, outreach, and engineering — not theory, not demos.

We build production AI systems for clients (RAG, voice agents, Telegram bots, content engines). These skills are the patterns we use ourselves, packaged so you can drop them into Claude Code and get the same outcomes.

## Skills in this repo

| Skill | What it does | Audience |
|---|---|---|
| [necl-content-poster](./necl-content-poster/) | One draft → three posts: Telegram (RU), LinkedIn (EN), Threads (EN). Hook formulas, anti-AI-marker rules, character-counted lengths. | Founders, marketers, anyone posting across channels |

More skills coming. Star the repo to follow.

## How to use these skills

These are **Claude Code Skills** — they live in `.claude/skills/{skill-name}/SKILL.md` and Claude picks them up automatically when relevant.

### Option 1 — install one skill into your project

```bash
# from your project root
mkdir -p .claude/skills
git clone https://github.com/adjacentai/necl-skills.git /tmp/necl-skills
cp -r /tmp/necl-skills/necl-content-poster .claude/skills/
```

Now in Claude Code: just describe what you want ("write a post about X") — Claude will see the skill and apply it.

### Option 2 — install personally for all your projects

```bash
mkdir -p ~/.claude/skills
cp -r /tmp/necl-skills/necl-content-poster ~/.claude/skills/
```

### Option 3 — fork and customize

Each skill is a single `SKILL.md`. Fork the repo, edit the file, plug in your company context.

## Verify

In Claude Code, ask:

```
What Skills are available?
```

You should see `necl-content-poster` (or whichever skills you installed) in the list.

## Built by NeCL

[neclco.com](https://neclco.com) — production-grade AI engineering. RAG systems, voice agents, Telegram bots, automation pipelines.

**Need a custom Skill or MCP?** [Book a call](https://calendly.com/neclcompany/30min?utm_source=marketplace&utm_medium=github&utm_campaign=necl-skills) — we build skills, MCPs, and full AI workspaces for companies that need more than generic prompts.

Pair these skills with our MCP servers:
- [necl-hn-mcp](https://github.com/adjacentai/necl-hn-mcp) — Hacker News tools for AI agents

## License

MIT — see [LICENSE](./LICENSE). Use, fork, ship. Attribution appreciated but not required.

---

Follow NeCL: [Telegram](https://t.me/necl_company) · [LinkedIn](https://www.linkedin.com/company/107986921) · [X](https://x.com/neclco) · [Site](https://neclco.com)
