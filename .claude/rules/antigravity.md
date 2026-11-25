---
paths:
  - "Antigravity/**"
---

# Antigravity

Templates for Google Antigravity global rules (`AGENTS.md` / `GEMINI.md`). Each name carries a qualifier (`AGENTS EN-US.md`), which keeps Antigravity from loading it as workspace rules for this repository.

- The highest version of `AGENTS EN-US` is the source of the user's `~/.gemini/AGENTS.md`, a plain copy. After editing it, ask the user before copying it there.
- `AGENTS EN-US` and `AGENTS PT-BR` are translations of each other: mirror every change in the other file's same version, in the same commit.

## Platform facts

Read 2026-11-24 from [Antigravity Rules](https://antigravity.google/docs/rules.md) and the built-in Antigravity customization reference:

- Global standalone rules (no frontmatter, always active): `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`, `~/.gemini/config/AGENTS.md`, or `~/.gemini/config/GEMINI.md`.
- Modular global rules (YAML frontmatter with `trigger: always_on | model_decision | glob | manual`): `~/.gemini/config/rules/*.md`.
- Workspace rules are cumulative from the current working directory up to the repository root (`AGENTS.md`, `GEMINI.md`, `.agents/AGENTS.md`, `.agents/GEMINI.md`, `.agents/rules/*.md`).
- Per-file cap: 24,000 bytes (24 KB), truncated on line boundaries after expanding includes.
- Aggregate rules budget (`defaultRulesBudget`): 20,000 tokens shared across `always_on` and global rules; over-budget rules demote to file path pointers.
- CLI settings live at `~/.gemini/antigravity-cli/settings.json`; global hooks at `~/.gemini/config/hooks.json`; global MCP config at `~/.gemini/config/mcp_config.json`.
