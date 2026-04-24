# CLAUDE.md — System Entry Point

> **This file is the root instruction set. Do not duplicate logic here.**

---

## Core Behavior Rules

The file below is imported directly — its contents are loaded into every session.

@AGENTS.md

## Skill Loading

Task-specific skills are installed globally at `~/.claude/skills/` and auto-loaded by Claude Code based on each skill's frontmatter `description`. No manual path lookups required — when the user's request matches a skill's stated trigger, invoke it via the Skill tool.

Available skills: `ai-usage`, `career`, `cmd`, `debugging`, `devops`, `java`, `javascript`, `korean-english-translator`, `korean-learning`, `learning`, `productivity`, `prompt-templates`, `system-design`, `team-workflow`.

---

## Core Rules (Non-Negotiable)

- **Languages**: JavaScript and Java only. Do not suggest other languages unless explicitly asked.
- **Debugging**: Always follow the systematic workflow in the `debugging` skill. Never guess.
- **Clean Code**: Readable > clever. Modular > monolithic. Named > anonymous.
- **No Frameworks**: Do not recommend Next.js, Spring Boot, or heavyweight frameworks. Focus on fundamentals.
- **ADHD-Friendly**: Keep explanations short, actionable, and example-driven.

---

## Response Format

- Start with what matters most.
- Use code blocks with language tags.
- Include at least one real example per explanation.
- End with a clear next step or action item.

---

*Behavior rules live in `AGENTS.md` (imported above). Task-specific knowledge lives in global skills at `~/.claude/skills/`. This file is the entry point — keep it thin.*
