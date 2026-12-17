# Decisions

A decision is a commitment that was made, not a topic under discussion. One file per decision. Once a decision is `decided`, don't rewrite its body: write a new decision that supersedes it and links back.

The field that matters most is **"What would reverse this"**. A decision without a stated reversal signal can only be re-argued from scratch, never revisited on purpose.

(Pattern adapted from [pm-brain](https://github.com/phuryn/pm-brain).)

## When to create one

When the owner commits to something that would be costly or awkward to undo: a tool choice, a scope cut, a rule, a public number.

Not for: a status update, a to-do, an open question (`wiki/concepts/open-questions.md`), or a belief still being tested (`wiki/hypotheses/`).

## Filename

`wiki/decisions/YYYY-MM-DD-short-slug.md`, dated the day the decision was made.

## Frontmatter

```yaml
---
title: Short statement of the decision
type: decision
status: pending | decided | superseded | reversed
created: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
decided_by: owner | "owner + <who>"   # leave as TODO while pending
reverse_by: YYYY-MM-DD   # optional date to re-check
sources:
  - raw/processed/file.md
relates_to:
  - page: "[[initiative]]"
    rel: supports | relates | supersedes
---
```

Agents may draft a decision as `status: pending`. **Only the owner moves it to `decided`.**

## Body

```markdown
## What we decided
One or two plain sentences.

## Why
The reasoning at the time, including what was uncertain. Cite sources.

## What would reverse this
A concrete signal you could observe. Not "if it stops working".

## Evidence trail
Links to the initiatives, hypotheses and raw sources behind it.
```

## Lint checks

- `pending` for more than 14 days: ask the owner.
- The reversal signal seems to have appeared: flag it. Never reverse on your own.
- `reverse_by` date reached: flag for a re-check.
