# Agent Manager

> Personal Claude Code configuration — behavior rules, skills, and workflow shortcuts for software engineering and learning.

This is **not an app**. It's a prompt-engineering repo that configures how Claude Code behaves when run inside this directory (or when these files are copied into another project).

---

## What's in here

| File / Folder | Purpose |
|---|---|
| `CLAUDE.md` | Entry point — auto-loaded by Claude Code in every session |
| `AGENTS.md` | Behavior rules (role, principles, code standards) — imported into CLAUDE.md via `@AGENTS.md` |
| `skills/coding/` | On-demand references: debugging, JavaScript, Java, system design, devops, cmd |
| `skills/personal/` | On-demand references: learning, productivity, career, AI usage |
| `skills/language-learning/` | On-demand references: Korean |
| `CLAUDE_COMMANDS.md` | Personal Claude Code workflow cheatsheet |

---

## How it works

1. You run `claude` inside this directory.
2. Claude Code auto-loads `CLAUDE.md`.
3. `CLAUDE.md` imports `AGENTS.md` via `@AGENTS.md` — behavior rules are inlined into context.
4. Skills are **not** preloaded. When a task matches the tables in `CLAUDE.md`, Claude reads the relevant skill file on demand.

This keeps context lean while guaranteeing the rules always fire.

---

## 👥 Team Workflow (Multi-Agent Simulation)

You can trigger a simulated multi-agent team to solve complex problems:

1. Open a session.
2. Prefix your prompt with `TEAM:` or say `"Let the team handle this"`.
3. Claude will load `skills/coding/team-workflow.md` and simulate a debate between an **Architect**, a **Developer**, and a **QA Engineer** before outputting the final, error-free code.

---

## 🔎 Custom Slash Commands

Project-local commands live in `.claude/commands/`. They're auto-discovered by Claude Code when run inside this directory.

| Command | What It Does |
|---|---|
| `/research [topic]` | Runs a 3-phase workflow: intake questions → research (with web subagents) → structured report. See `.claude/commands/research.md`. |

To add a new command: drop a markdown file in `.claude/commands/` with YAML frontmatter (`description`, `argument-hint`) and the prompt body. Filename becomes the command name.

---

## Verify the boot sequence

After editing `CLAUDE.md` or `AGENTS.md`, open a fresh session and ask:

```
What's your 5-step debugging workflow?
```

**Expected**: Claude cites the exact sequence from `AGENTS.md` — REPRODUCE → ISOLATE → IDENTIFY → FIX → VERIFY.
**If generic**: the `@AGENTS.md` import didn't fire — check `CLAUDE.md` line 11.

---

## Extending

- **New behavior rule** → edit `AGENTS.md`.
- **New skill** → add `skills/<category>/<name>.md` and register it in the table in `CLAUDE.md`.
- **Never** add content directly to `CLAUDE.md` — it's the entry point, not a dumping ground.
