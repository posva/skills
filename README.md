# posva-skills

Agent skills for Claude Code and Codex.

## Install

Requires Node.js 22.20 or later.

```sh
npx skills add posva/skills
```

## Local development

Skills live in `skills/`, linked for both CLIs:

- `.agents/skills -> ../skills` for Codex
- `.claude/skills -> ../skills` for Claude Code

Start `codex` or `claude` from this repo, check `/skills`, then invoke one with
`$name` (Codex) or `/name` (Claude Code). Edit `skills/` directly; start a new
session to pick up changes.
