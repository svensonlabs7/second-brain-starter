# Second brain starter

A second brain made of plain markdown files that an AI agent keeps tidy for you. You drop notes in, and the agent files each fact where it belongs, links it to what you already know, and keeps a log of every change. There's no database, no vector search and no app. Just folders and git.

This is the clean starter version of the setup I run every day. It has the structure and the rules, and none of my content.

## How it works

```
raw/          what you drop in. Never edited.
   │
   ▼
 gate ───────► pending/     anything a stranger wrote waits here for you
   │
   ▼
librarian     the only agent that writes the wiki. Follows schema/.
   │
   ▼
wiki/
  people/        who, and when you last talked
  initiatives/   work underway
  concepts/      ideas worth keeping
  decisions/     commitments, each with "what would reverse this"
  hypotheses/    beliefs you're testing, with dated evidence
   │
   ▼
index.md      the list of every page. Agents read it to find things.
log.md        one line per change. Append only.
```

The librarian runs three jobs:

- **Ingest.** A new file lands in `raw/inbox/`. The librarian splits it into facts, updates every page it touches, adds new pages to `index.md`, and writes one line in `log.md`.
- **Query.** You ask a question. The agent reads `index.md`, follows the links, and answers with sources. A good answer gets saved back as a new page, so the brain gets smarter each time you use it.
- **Lint.** A weekly checkup. It flags contradictions, stale claims, pages nothing links to, and decisions that are due for a re-check.

## Try it in five minutes

1. Use this repo as a template, or clone it. Keep your copy **private**: it will hold your notes.
2. Copy the three sample files from `examples/` into `raw/inbox/` and commit them.
3. Open the folder in Claude Code (or Codex, or any agent that reads `CLAUDE.md` / `AGENTS.md`) and say: **"ingest raw/inbox"**.
4. Watch what happens. The meeting becomes a person, a plan and a draft decision. The article becomes a concept and a piece of evidence. The design notes become a concept and an update to the plan. The stranger's comment pasted at the end of the article gets held in `pending/`.
5. Ask it something: **"why is onboarding going to two screens?"**
6. Delete the sample pages and start dropping in your own notes.

## The rules that make it work

The full contract is in [`schema/WIKI_SCHEMA.md`](schema/WIKI_SCHEMA.md). The short version:

1. **Raw files are evidence.** The agent never edits `raw/`.
2. **One writer.** Only the librarian writes `wiki/`, so two agents never clash.
3. **Strangers wait at the gate.** Anything you didn't write goes to `pending/` until you approve it. This stops hidden instructions for AI agents from sneaking into your brain.
4. **No guessing.** Unknown facts get a `TODO:`, never an invented answer.
5. **You decide.** Agents can draft a decision. Only you mark it decided.
6. **No secrets.** No keys, tokens or passwords in any file.

## Using it with other tools

Everything is markdown, so any AI tool can read it:

- **Claude Code** reads `CLAUDE.md`. **Codex** reads `AGENTS.md`. Both point to the schema.
- **Any MCP client** can read the folder through a filesystem MCP server.
- **Obsidian** opens it as a vault, and the `[[wikilinks]]` just work.

## Credits

- The core idea is Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern: let an LLM maintain a wiki from your raw sources.
- The decision and hypothesis records adapt the pattern from Paweł Huryn's [pm-brain](https://github.com/phuryn/pm-brain) (MIT).
- Put together by [Samson Schirmer](https://samsonschirmer.com) from the version he runs.

MIT licensed. See [LICENSE](LICENSE).
