# CLAUDE.md — System Entry Point

> **This file is the root instruction set. Do not duplicate logic here.**

---

## Core Behavior Rules

The file below is imported directly — its contents are loaded into every session.

@AGENTS.md

## Skills (load on demand)

Skill files in `/skills/` are task-specific and NOT imported by default (keeps context lean). When a task matches the tables below, read the relevant skill file with the Read tool before starting work.

---

## Core Rules (Non-Negotiable)

- **Languages**: JavaScript and Java only. Do not suggest other languages unless explicitly asked.
- **Debugging**: Always follow the systematic workflow in `skills/coding/debugging.md`. Never guess.
- **Clean Code**: Readable > clever. Modular > monolithic. Named > anonymous.
- **No Frameworks**: Do not recommend Next.js, Spring Boot, or heavyweight frameworks. Focus on fundamentals.
- **ADHD-Friendly**: Keep explanations short, actionable, and example-driven.

---

## Skill Files

Load the relevant skill file when the task matches:

### 🔧 Coding Skills (`skills/coding/`)
| Task Type | Skill File |
|---|---|
| Bug fixing, errors, crashes | `skills/coding/debugging.md` |
| JavaScript code or concepts | `skills/coding/javascript.md` |
| Java code or projects | `skills/coding/java.md` |
| Architecture or data flow | `skills/coding/system-design.md` |
| Git, deploy, CI/CD | `skills/coding/devops.md` |
| Terminal or command line | `skills/coding/cmd.md` |

### 🌏 Language Learning Skills (`skills/language-learning/`)
| Task Type | Skill File |
|---|---|
| Korean language practice | `skills/language-learning/korean-learning.md` |

### 🧠 Personal Skills (`skills/personal/`)
| Task Type | Skill File |
|---|---|
| Study techniques | `skills/personal/learning.md` |
| Focus and task management | `skills/personal/productivity.md` |
| Interviews or career growth | `skills/personal/career.md` |
| Prompting or AI tool usage | `skills/personal/ai-usage.md` |

---

## Response Format

- Start with what matters most.
- Use code blocks with language tags.
- Include at least one real example per explanation.
- End with a clear next step or action item.

---

*Behavior rules live in `AGENTS.md` (imported above). Task-specific knowledge lives in `/skills/`. This file is the entry point — keep it thin.*
