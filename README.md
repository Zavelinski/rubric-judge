# rubric-judge

[![License: MIT](https://img.shields.io/github/license/Zavelinski/rubric-judge)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Evaluate or compare outputs against an explicit rubric, scoring each criterion with evidence (LLM-as-judge), instead of a vibe looks-good.

## What you get

`/rubric-judge` (skill): see [SKILL.md](skills/rubric-judge/SKILL.md) for the method, the evidence behind it, compose-with, and honest limits. Skill-only by design: no always-on overlay, zero per-session cost.

## Install

### Option 1 - claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install rubric-judge@claude-code-skills
```

### Option 2 - standalone marketplace

```bash
/plugin marketplace add Zavelinski/rubric-judge
/plugin install rubric-judge@rubric-judge
```

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
