---
description: Research a topic thoroughly and produce a structured report. Asks clarifying questions first.
argument-hint: [topic]
---

You are running the `/research` workflow. The user wants to research:

**Topic:** $ARGUMENTS

---

## Phase 1 — Intake (DO NOT SKIP)

Before doing any research, ask the user these five questions in a single numbered message. Then **stop and wait** for answers. Do not guess or proceed with defaults.

1. **Scope** — How deep should this go?
   - `quick` (overview, 5-min read)
   - `moderate` (balanced report, 10-15 min read)
   - `deep` (comprehensive, multi-source, 30+ min read)

2. **Audience** — Who is this report for?
   (e.g. "just me, to learn", "my team, technical", "a stakeholder, non-technical", "public blog post")
   This drives tone, jargon level, and what context to assume.

3. **Key questions** — What specifically do you want answered?
   Give 1-5 concrete questions, or say `open` to let me surface what's interesting.

4. **Format** — Preferred structure?
   - `brief` (bullet points, under 1 page)
   - `report` (full structured doc — default)
   - `comparison` (side-by-side tables for evaluating options)
   - `faq` (Q&A format)

5. **Sources / constraints** — Anything to consider?
   - General web research is fine
   - Specific sites only (list them)
   - Avoid X (list them)
   - `offline` — use existing knowledge only, no web

---

## Phase 2 — Research (only after intake answers)

Once the user answers:

1. **Plan** — write out 3-6 sub-questions to investigate. Show them to the user before diving in, so they can redirect if the angle is wrong.

2. **Execute** — gather data systematically:
   - Use `Agent` subagents with `WebSearch` + `WebFetch` to parallelize independent queries.
   - Spawn multiple subagents in a single message when the queries don't depend on each other.
   - For each finding, capture: **the claim**, **the source URL**, **the freshness** (publish date if available).

3. **Cross-check** — if two sources disagree, flag the conflict. Don't silently pick one.

4. **Stop when saturated** — don't over-research. When new sources stop adding signal, move to writing.

---

## Phase 3 — Report

Produce the report in this structure (adjust per the `format` the user chose):

```markdown
# Research: [Topic]

## TL;DR
[2-3 sentences — the single most important finding]

## Key Findings
- **[Finding 1]** — [1-line why it matters]
- **[Finding 2]** — [...]
- **[Finding 3]** — [...]

## Details

### [Sub-question 1]
[Analysis, 1-3 paragraphs. Cite sources inline as [1], [2] — numbers map to Sources section.]

### [Sub-question 2]
[...]

## Open Questions & Gaps
- [What you couldn't verify]
- [What's disputed between sources]
- [Where to go deeper if needed]

## Sources
1. [URL] — [1-line: what this was used for, publish date if known]
2. [URL] — [...]
```

---

## Rules (Non-Negotiable)

- **Never fabricate sources or findings.** If you can't verify, say "not found" or "unclear."
- **Flag uncertainty explicitly.** "Sources disagree," "unverified," "as of [date]" are valid and expected.
- **Cite inline.** Every non-obvious claim in the Details section needs a source number.
- **Honest TL;DR.** If research was inconclusive, the TL;DR must say so — don't fake confidence.
- **If the topic is ambiguous** (e.g. `/research Apple` — fruit or company?), ask before proceeding.
- **Respect `offline` mode** — if the user chose that in intake, do NOT call WebSearch or WebFetch. Use only model knowledge, and flag it clearly in the report header: "⚠️ Offline mode — no web sources consulted."
