# AGENTS.md

Repo instructions for agents editing these skills. See `README.md` for how the
skills are loaded and tested locally.

## Skill invocation flags

Each CLI gates invocation in a different place, so a user-only skill needs both:

| Harness | Where | Setting |
| --- | --- | --- |
| Claude Code | `SKILL.md` frontmatter | `disable-model-invocation: true` |
| Codex | `<skill>/agents/openai.yaml` | `policy: { allow_implicit_invocation: false }` |

- User-invoked only: both of the above. The description is human-facing.
- Model-invocable (default): omit both; Codex allows implicit invocation when the
  `policy` block is absent.
- Keep the two in sync: a skill is user-only in both CLIs or neither.
- `user-invocable: true` is Claude's default and is not required.
- `allowed-tools`, `argument-hint`, and `user-invocable` are Claude-only
  frontmatter; Codex ignores them.

Docs:

- Claude Code skills: https://code.claude.com/docs/en/skills
- Codex skills and `agents/openai.yaml`: https://learn.chatgpt.com/docs/build-skills
- Agent Skills specification: https://agentskills.io/specification

## Layout

```
skills/<name>/
├── SKILL.md
└── agents/openai.yaml   # Codex-only metadata; present for user-only skills
```
