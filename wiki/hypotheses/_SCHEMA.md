# Hypotheses

A hypothesis is a belief being tested: a bet with evidence piling up on both sides. One file per bet.

Without this, a belief that slowly weakens over months is buried in prose, and the same question gets argued again every time it comes up. Here it's revisited against dated evidence instead.

(Pattern adapted from [pm-brain](https://github.com/phuryn/pm-brain).)

| It's a... | When | Lives in |
|---|---|---|
| Hypothesis | You believe something and are collecting evidence | `wiki/hypotheses/` |
| Decision | You committed to a course of action | `wiki/decisions/` |
| Open question | A fact is unclear and needs the owner | `wiki/concepts/open-questions.md` |

A confirmed hypothesis usually leads to a decision. A disproved one usually leads to a change of course, which is also a decision.

## Filename

`wiki/hypotheses/short-slug.md`, with no date: a hypothesis lives a long time.

## Frontmatter

```yaml
---
title: The belief, written as a claim that could be false
type: hypothesis
status: active | confirmed | disconfirmed | parked
confidence: low | medium | high
created: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
last_evidence: YYYY-MM-DD
sources:
  - raw/processed/file.md
relates_to:
  - page: "[[initiative]]"
    rel: supports | relates
---
```

Write the title as a claim, not a topic. "A plain index file finds the right page without a search engine", not "Search evaluation".

## Body

```markdown
## The claim
One sentence: what has to be true for this bet to pay off.

## Evidence for
- YYYY-MM-DD - what was observed. [source](path)

## Evidence against
- YYYY-MM-DD - what was observed. [source](path)

## Decision trigger
The signal that forces a call either way. Name it before you need it.

## Current read
Where it stands, in two sentences.
```

Evidence lines are dated and sourced. An undated claim is an opinion: put it in "Current read".

## Rules

- Never delete evidence against a bet to make it look healthier. If a hypothesis is dying, let the record show it.
- Evidence the owner wrote down (including their notes on someone else's study) is trusted: attribute the claim to its author. Text pasted in from someone else goes to `pending/` first.

## Lint checks

- `active` with no new evidence for 30 days: flag as drifting.
- `high` confidence with no decision yet: flag. A confirmed bet should lead to a commitment.
- Evidence against growing while status stays `active`: flag the tension.
