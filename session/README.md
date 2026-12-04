# session

Skills that operate on the **conversation** and the work it produced rather than on project files. That's
the line between this plugin and [`handover`](../handover/): handover reads and
writes `WORK.md`, `TODO.md`, and session logs; these skills look at what actually
happened in the session and report on it.

```bash
/plugin install session@pongsapakl-skills
```

## Skills

| Command | What it does |
|---------|--------------|
| `/session:end-gracefully` | Last check before archiving a session — re-reads the whole transcript, checks every request, idea, offer and question against what actually happened, flags decisions never written down and anything waiting on a person, another session or a date, tidies up after itself and leaves a short note on where things stand. Asks only about real decisions. |
| `/session:swiss-cheese` | Audits a piece of work the session produced (design, implementation, plan, config, infra) with two or more independent fresh-context reviewers on different models, same brief, then merges their findings into one ranked list: must fix / discuss / accept as known. "We don't know what we don't know": independent layers catch different holes. Read-only; the user decides what to fix. |
| `/session:babysit` | Watches the long-running job the session just started (backup, build, upload, migration). Polls every 5 min at first to prove it is really progressing, widens the cadence once it looks stable, reports one line per healthy check, flags a probable hang with numbers instead of killing it, honours a stop condition, ends with done/failed and removes its own watcher. No arguments needed. |

## Why it isn't part of handover

It needs to work in sessions that never ran `/handover:init` — a one-off in a
scratch directory, or a repo with no docs structure. It uses `WORK.md` and
`docs/sessions/` as extra signal when they exist, but never requires or creates
them.

Session logs showed the reverse case too: roughly half the "did I miss
something?" asks came from projects that *did* have handover fully set up.
Having the files didn't prevent losing track of a thread, so the check is
independent of the file contract.

## Design

**Read-only, always.** It never commits, never writes docs, never edits. It
reports and points at whatever handles each item — `/handover:end` for logging,
a commit for uncommitted work. That's what makes it safe to run mid-session.

**It runs when you're done, so it has to be short.** Verdict line, then one line
per item, capped at five. Every item carries a disposition decided in advance —
`DO` (an action before closing), `WRITE` (must survive), `DROP` (safe to
neglect), or `?` (your call, with a recommendation attached) — so closing out is confirming, not triaging.

**It must be willing to say "safe to close."** The obvious failure mode is
inventing loose ends to look thorough. Pre-existing backlog isn't a loose end;
"could be improved" isn't outstanding. An item only counts if a future session
would be worse off not knowing it.
