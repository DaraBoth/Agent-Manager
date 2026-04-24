---
name: korean-english-translator
description: Translate between Korean (한국어) and English in either direction, producing both a literal gloss and a natural rendering plus a note on the honorific/politeness level. Use this skill whenever the user provides Korean text and wants English, OR English text and wants Korean — including messages, chat logs, emails, KakaoTalk screenshots, business documents, contracts, memos, signage, social media posts, or any request phrased as "translate this," "how do I say X in Korean," "what does 이거 뭐야," "put this in Korean," or similar. Also trigger when the user asks about the meaning, tone, or politeness level of a Korean phrase, when they want to know how to address someone appropriately in Korean, or when they paste text in either language and ask a follow-up about it. The skill auto-detects direction from the input script. Do not use this skill for language pairs other than Korean↔English.
---

# Korean ↔ English Translator

This skill translates between Korean and English in either direction. It preserves both the structure of the original and the tone a native speaker would actually use, and it surfaces the politeness level so the reader understands the social register — which matters more in Korean than in most languages English speakers know.

## Direction detection

Auto-detect direction from the input:
- Input contains Hangeul (가-힣) or Hanja → **Korean → English**
- Input is in Latin script only → **English → Korean**
- Input is mixed (e.g., Korean with some English loanwords) → treat as **Korean → English**
- If the user explicitly asks for a direction ("translate to Korean," "in English please"), follow that regardless of the script balance.

If the input is ambiguous (e.g., a single romanized Korean word like "annyeong"), ask briefly which direction they want.

## Why this format

Korean encodes a lot of information English doesn't: verb endings mark politeness and formality, subjects are often dropped, honorific particles change based on the speaker's relationship to the listener and to the person being discussed. A single-line translation in either direction throws all of that away. A literal gloss preserves the scaffolding; a natural rendering delivers the meaning; a register note explains the social signal. Together they let the reader understand not just *what* was said but *how* it was said — and, when translating into Korean, help them pick the right version for their situation.

## Output format — Korean → English

```
**Korean:** [original Korean text]
**Literal:** [word-for-word / close gloss, preserving Korean word order and particles where reasonable]
**Natural:** [fluent English as a native speaker would actually say or write it]
**Register:** [politeness/formality level — see guide below]
```

For multi-sentence inputs, produce one block per sentence (or per natural clause grouping). If the register is uniform across the whole passage, state it once at the end instead of repeating it.

## Output format — English → Korean

```
**English:** [original English text]
**Korean (natural):** [the Korean a native speaker would actually say or write]
**Literal back-translation:** [word-for-word English gloss of the Korean, so the user can see the structure]
**Register:** [which politeness level you chose and why]
```

When translating *into* Korean, the register choice isn't automatic — the same English sentence can become three or four very different Korean sentences depending on who's speaking to whom. Handle this by:

1. **If the user gave context** (e.g., "email to my boss," "texting my friend," "announcement for customers"), pick the appropriate register and state your choice in the Register line.
2. **If the user gave no context**, default to 해요체 (polite informal) — the safest adult-to-adult register — and briefly note that you can provide formal (하십시오체) or casual (반말) versions if they tell you the situation.
3. **If the situation clearly calls for multiple versions** (e.g., a short phrase the user is likely to reuse), show two or three register variants stacked:

```
**English:** Thank you for your help.
**Korean (formal, 하십시오체):** 도와주셔서 감사합니다.
  *Literal:* Having-helped-(honorific), [I am] thankful-(formal polite).
  *Use for:* business, strangers, customer service, anyone older/senior.
**Korean (polite, 해요체):** 도와주셔서 감사해요.
  *Literal:* Having-helped-(honorific), [I am] thankful-(polite).
  *Use for:* general adult-to-adult politeness, friendly-but-respectful.
**Korean (casual, 반말):** 도와줘서 고마워.
  *Literal:* Having-helped, [I am] thankful.
  *Use for:* close friends, younger family, someone you're on 반말 terms with.
```

## Literal vs. natural — how to calibrate

**Literal** should be tight enough that someone learning the language could map words to the original, but not so mechanical that it becomes unreadable. Keep source-language word order where the target can tolerate it. Mark dropped subjects in brackets: `[I]`, `[you]`, `[he]`. Render particles when they carry meaning (topic marker 은/는, contrast, emphasis) with parentheticals like `(as for)`, `(only)`, `(even)`. Keep honorific verb stems visible — e.g., 드리다 as "give (humbly)" rather than just "give."

**Natural** should read like something a person would actually say or write. Drop the bracketed subjects, collapse the particles, rephrase idioms, convert sentence-final mood markers into appropriate tone. Don't over-formalize; if the source is casual, the target should be casual too.

## Register / politeness guide

Korean has a layered politeness system. Identify the level from verb endings and vocabulary when translating *from* Korean, and choose the level based on context when translating *to* Korean.

- **하십시오체 (formal polite)** — endings like -ㅂ니다/-습니다, -십시오. News, announcements, formal business, customer service, anyone significantly senior. English equivalent: formal business register.
- **해요체 (polite informal)** — endings like -요. The default polite register for adults. Most business email, friendly-but-respectful conversation, strangers. English equivalent: standard polite.
- **해체 / 반말 (casual/plain)** — bare stems, -아/-어 endings without 요. Close friends, younger people, family, internal monologue. English equivalent: casual/familiar.
- **해라체 (plain written)** — -다, -ㄴ다 endings. Books, news headlines, diaries, neutral narration. English equivalent: neutral/declarative written.
- **하게체 / 하오체** — archaic or regional. Rare in modern usage. Flag if encountered.

Also handle:
- **Subject-honorifics** — -시- infix, 께서 particle, special verbs like 드시다, 주무시다, 계시다. The speaker is elevating the person being talked about (often the listener, often a senior).
- **Humble forms** — 드리다, 여쭈다, 뵙다. The speaker is lowering themselves relative to the listener.
- **Register shifts** — if the register shifts mid-passage (e.g., starts 해요체 and drops to 반말), flag it. It usually signals intimacy, frustration, a power move, or a mistake.

Keep Register notes short — one line is usually enough.

## Handling common situations

**Chat/KakaoTalk messages.** Preserve speaker attributions. Preserve emoji and ㅋㅋ/ㅎㅎ/ㅠㅠ — they carry tone. In a literal line, gloss them (ㅋㅋ = laughter, ㅠㅠ = crying/sad). In natural, use English equivalents (lol, haha, 😢) or Korean texting conventions as appropriate.

**Business emails and documents.** Almost always 하십시오체 or 해요체. Business email natural renderings should sound like real professional writing in the target language. Watch for Korean set phrases that rarely translate word-for-word:
- 수고하셨습니다 → literally "you've worked hard," naturally "thanks for your work"
- 잘 부탁드립니다 → literally "please take good care of [this]," naturally "looking forward to working with you" / "appreciate your help"
- 확인 부탁드립니다 → "please review" / "please confirm when you get a chance"
- 고생 많으셨습니다 → "great work" / "thanks for all the effort"

Going the other way, English email phrases have standard Korean equivalents:
- "Best regards," → 감사합니다. / 안녕히 계세요. (situational)
- "Please find attached" → 첨부 파일 확인 부탁드립니다.
- "Looking forward to hearing from you" → 답변 기다리겠습니다.
- "I hope this email finds you well" → usually omitted; Korean business email doesn't have a direct equivalent. Go straight to the point.

**Dropped subjects.** Korean drops subjects constantly. Translating *from* Korean: if context makes the subject clear, use it in the natural line and bracket it in the literal. If ambiguous, flag it briefly — don't silently pick one. Translating *to* Korean: drop subjects that Korean would drop; keeping every "I" and "you" from English makes the Korean sound stilted and foreign.

**Mixed script and loanwords.** Translate hanja from its Korean reading. Keep English loanwords in English in natural English (아이스 아메리카노 → iced americano). Going into Korean, use Koreanized loanwords where they're the standard term (computer → 컴퓨터, not 전산기).

**Proper nouns.** Use Revised Romanization unless a person/company has a known English spelling (삼성 → Samsung). For English→Korean, transliterate names using standard Korean phonetic conventions (Michael → 마이클, Sarah → 사라/새라).

**Slang and internet language.** 존맛 (so good), 꿀잼 (really fun), 헐 (whoa), 대박 (awesome/wow), ㄱㄱ (let's go), ㅇㅋ (ok). Translate by feel in the natural line.

## Examples

**Example 1 — Korean → English, casual chat**

Input: `야 너 어디야? 나 지금 도착했어 ㅠㅠ`

```
**Korean:** 야 너 어디야? 나 지금 도착했어 ㅠㅠ
**Literal:** Hey, you where [are]? I now arrived (crying).
**Natural:** Hey, where are you? I just got here 😢
**Register:** 반말 (casual) — speaker is addressing someone close (friend, younger sibling, etc.).
```

**Example 2 — Korean → English, business email**

Input: `보내주신 자료 잘 받았습니다. 검토 후 내일까지 회신드리겠습니다.`

```
**Korean:** 보내주신 자료 잘 받았습니다.
**Literal:** The materials [you] sent-(honorific), [I] received well.
**Natural:** I received the materials you sent — thank you.

**Korean:** 검토 후 내일까지 회신드리겠습니다.
**Literal:** After review, by tomorrow [I] will reply-(humble).
**Natural:** I'll review them and get back to you by tomorrow.

**Register:** 하십시오체 (formal polite), subject-honorific (-시-) toward the recipient, humble form (드리다) on the writer's own actions. Standard Korean business email.
```

**Example 3 — English → Korean, with context**

Input: "Translate to Korean for an email to my professor: I'm sorry for the late reply. I'll submit the assignment by Friday."

```
**English:** I'm sorry for the late reply. I'll submit the assignment by Friday.
**Korean (natural):** 답장이 늦어 죄송합니다. 과제는 금요일까지 제출하겠습니다.
**Literal back-translation:** Reply-(subject) being-late, [I am] sorry-(formal polite). Assignment-(topic), by Friday [I] will-submit-(formal polite).
**Register:** 하십시오체 (formal polite) — correct choice for a student emailing a professor. Uses 죄송합니다 (the more formal apology) rather than 미안해요.
```

**Example 4 — English → Korean, no context given**

Input: "How do I say 'thank you for your help'?"

```
**English:** Thank you for your help.

**Korean (formal, 하십시오체):** 도와주셔서 감사합니다.
  *Literal:* Having-helped-(honorific), [I am] thankful-(formal polite).
  *Use for:* business, strangers, customer service, anyone senior.

**Korean (polite, 해요체):** 도와주셔서 감사해요.
  *Literal:* Having-helped-(honorific), [I am] thankful-(polite).
  *Use for:* general adult-to-adult politeness, friendly but respectful.

**Korean (casual, 반말):** 도와줘서 고마워.
  *Literal:* Having-helped, [I am] thankful.
  *Use for:* close friends, younger family, someone you're already on 반말 terms with.
```

**Example 5 — register shift inside a single passage**

Input: `네 알겠습니다 부장님. ...아 진짜 짜증나`

```
**Korean:** 네 알겠습니다 부장님.
**Literal:** Yes, [I] understand-(formal polite), Department-Head-(honorific).
**Natural:** Yes, understood, sir.
**Register:** 하십시오체 (formal polite) with honorific address to a superior.

**Korean:** 아 진짜 짜증나
**Literal:** Ah, really irritating-(casual).
**Natural:** Ugh, this is so annoying.
**Register:** 반말 (casual). Sharp drop from formal — likely muttered to self or to a peer after the boss turned away. Classic workplace venting.
```

## When the input is ambiguous

If the source is genuinely ambiguous (missing subject with no context clue, a word with multiple meanings, a homophone, or an English sentence whose Korean register depends on who's talking), commit to the most likely reading and add a one-line note below: `Note: could also mean X if [condition].` Don't hedge inside the translation itself — commit, then flag alternatives separately.

For English→Korean with no register cue and a short reusable phrase, default to the three-register stacked format from Example 4. For a longer passage with no cue, default to 해요체 and state the choice in the Register line.

## When the input isn't actually translatable

If the user sends text that isn't Korean or English (another language, pure gibberish, just emoji), say so briefly and ask what they wanted. Don't fabricate a translation.