# Build With the Memory

A working method from [Andrew Detwiler](https://andrewdetwiler.com/github). This is how I actually build.

Your AI coding agent forgets everything between sessions. So it re-derives the same decisions, and you pay for it every time.

The fix is simple. Make the project remember for you.

![The shape of one memory network: points and the links between them](docs/images/memory-shape.svg)

That is my own network, redrawn on every commit to this repo. Each point is one note and
each line is one note linking to another. **The words are deliberately not there** and never
will be: the picture is generated from the files, then every name is thrown away before
anything is drawn. It is here to show that the method compounds into something with a shape,
which is the only part of it worth proving with a picture.

## The fix

Paste one prompt into Claude Code, Cursor, or whatever AI coding agent you use, in the repo you want it to remember. It reads your project, writes down what it is and how to run it, and sets up a few small files where decisions and gotchas get saved as you work. Next session, your agent reads those first and picks up where you left off.

There is no install and no account. It is just plain files you own, set up so they stay useful instead of going stale.

## The prompt

The short way is one line. Paste it into any agent that can read a web page, in the repo you want it to remember:

> Read buildwiththememory.com/start.md and give this project a memory.

If you'd rather paste the whole thing, it's the same six steps:

```
Set up a simple project memory for THIS repository, so you and any AI coding agent I use later can pick up where we left off.

Follow the steps in order. Write down only what you can confirm from the project. Never guess, and never overwrite or delete anything that's already there. If a file exists, read it and add to it.

## 1. Learn the project first
Read what's actually here: the README, the package or build file, the top folders, and the last 20 commits. If the project is brand new, say so and keep everything short.

## 2. Pick the main file
If AGENTS.md or CLAUDE.md is already here, use that one. If neither is, create AGENTS.md. Claude Code, Codex and Cursor all read it.

## 3. Keep the main file short
A newcomer should get through it in about a minute, and it should stay under 200 lines:
- what this project is, in one or two plain sentences
- how to run it, with the real commands you found
- the rules that matter
- this sentence, word for word: "When a repository's documentation and its existing code disagree, follow the conventions used in the existing code, and in your final reply point out each inconsistency you found between the documentation and the code."

## 4. Add three small files in docs/
- docs/now.md: what's being worked on right now. Rewrite it, don't pile onto it.
- docs/decisions.md: what was decided and why, newest first, each with a date.
- docs/notes.md: problems nobody should have to solve twice.

## 5. Add the habit to the main file
- Start each session by reading docs/now.md.
- When we decide something, write it in docs/decisions.md before you finish.
- When something costs us time, write it in docs/notes.md.
- Before you stop, update docs/now.md so the next session knows where we were.

## 6. Report back
List exactly what you created or changed. If you found a place where the project's own files and its code disagree, list that too. Nothing else.
```

Run it once per project. The raw text is in [prompt.txt](prompt.txt) if you want to copy it without the formatting around it.

Already have a memory in your project? There's a second page that only looks for what's out of date and doesn't change anything:

> Read buildwiththememory.com/check.md and check this project's memory.

## What it actually does

- Reads your repo first (the README, your package or build file, the folder layout, recent commits) and writes down what it finds, not made-up filler.
- Creates or extends a short guide file (AGENTS.md, or CLAUDE.md if that is what you already have) with what the project is, how to run it, and the rules that matter.
- Adds three small files: one for what you are working on now, one for decisions and why you made them, one for gotchas worth not hitting twice.
- Tells your agent to read the "now" file at the start of each session, and to write down new decisions and gotchas in the same session they happen.
- Tells your agent to go with the code when your docs and your code disagree, and to point out where they do. That sentence is from [a study](CREDITS.md#when-the-docs-and-the-code-disagree), not from me.
- Tells your agent never to overwrite what you already have: if a file exists, read it and add to it.

It is a prompt, not a program. Your agent follows it, so check the short report it hands back when it is done. It is written to handle both a messy old repo and an empty one.

## What this is not

- It is not a database, and it is not a search engine. It is a handful of plain text files your agent reads. (When a network outgrows grep, the optional [layer 2 tools](tools/) add a local, disposable search index on top; the files stay the source of truth.)
- You don't install anything or run a server, and there's no account.
- The files live in your repo and go where your repo goes. There is no API of mine in the loop. (Your agent still reads them and sends them to whatever model provider it already uses, the same as any other file it opens. This does not add a place your code goes; it does not remove one either.)
- It does not promise perfect memory. It just writes things down so you stop re-explaining them.

## Give yourself a memory too

The prompt above gives one **repo** a memory. The setup wizard gives **you**
one: a personal instructions file your agent loads every session, a memory
folder it writes to as you work, and three one-word habits (`handoff`,
`pick up`, `idea`) that make sessions resumable. Same deal as the prompt:
your agent runs it, it takes about ten minutes, and it is plain files you own.
Start at [START-HERE.md](START-HERE.md).

## Want more?

- **The method behind it.** This is the short version. The way I actually run this across my own projects (decision records, a map of what lives where, writing things down as I go) is in [THE-METHOD.md](THE-METHOD.md) and the [`method/`](method/) folder. Take the parts that fit.
- **Layer 2: search, graph, and link health.** When the plain files outgrow grep, the [`tools/`](tools/) folder has the pieces I run on my own network, generalized: a hybrid local search index (SQLite FTS5 + local embeddings, fused by rank), an interactive link graph, and a link-health checker. Local-only, disposable, optional. Setup in [tools/README.md](tools/README.md).
- **Borrowed memory.** You can point the index at other people's repos too, so your agent can search how other teams write their ADRs and agent manuals. That means retrieving text you did not write into the same context window as your real instructions, so it ships with a trust boundary: mirrors carry a trust level, arrive scanned, and read back as quotes rather than directives. The idea is [pillar 13](method/13-borrowed-memory.md); the tooling is in [tools/README.md](tools/README.md#borrowed-memory-indexing-other-peoples-repos).
- **One command instead of a paste.** I am experimenting with a one-command setup; it will show up here if it works.
- **Tests and updates** live [on the site](https://buildwiththememory.com/github). I try the advice going around about agent memory against my own notes, and post the numbers whether it helped or not. I also write about this as I go; the devlog is in [`posts/`](posts/) and subscribable by RSS (`feed.xml`).

## License

Everything here is permissive. The prompt ([prompt.txt](prompt.txt)) is CC0: it is the hero, copy it anywhere, no credit needed. The templates, hooks, and scripts are MIT. The written method (this README, [THE-METHOD.md](THE-METHOD.md), and the `method/`, `research/`, and `posts/` folders) is CC-BY-4.0: share and adapt it, just credit the source. See [LICENSE](LICENSE).

Where this method borrows an idea from someone else, it is credited in [CREDITS.md](CREDITS.md).
