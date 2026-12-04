---
name: end-gracefully
description: Last check before a session is archived for good — re-reads the whole conversation from the transcript, checks every request, idea, offer and question in it against what actually happened, finds decisions never written down and anything still waiting on a person, another session or a date, tidies up after itself, and leaves a short note on where things stand. Asks only about real decisions. Auto-invokes on "end gracefully", "can I close this", "safe to close", "safe to archive", "anything I missed", "did we miss anything", "is this session done", "anything more then".
allowed-tools: [Read, Grep, Glob, Bash, Edit, Write]
---

# End Gracefully — Last Check Before Archiving

The user runs this right before archiving a session and never opening it again.
So the question is not "is the repo tidy" but "is anything said in here about
to be lost" — and the rule is: **nothing may depend on this session being
reopened.**

**This runs when the user is done.** Be short, decide for them, let them
confirm. A long output here is a failure.

## Step 1: Read the whole conversation, from disk

What is in context is not the whole session. Long sessions get compacted, and
the early requests are the ones that drop out. List what the user typed and how
each of the assistant's turns ended, straight from the transcript:

```bash
T=$(ls ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl 2>/dev/null | head -1)
jq -r 'select((.type=="user" or .type=="assistant") and .isSidechain!=true
        and .isMeta!=true and .isCompactSummary!=true)
  | (.timestamp[0:16]) as $t | .type as $who | .message.content
  | (if type=="string" then . elif type=="array"
     then (map(select(.type=="text").text) | join(" ")) else "" end)
  | select(length>0 and (startswith("<") | not)) | gsub("\n";" ")
  | if $who=="user" then "U \($t)  \(.[0:600])" else "A   …\(.[-400:])" end' "$T" \
  | awk '/^A /{a=$0; next} {if (a) print a; a=""; print} END{if (a) print a}'
```

`U` lines are the user's messages; each `A` line is the tail of the assistant's
last words before the next one, which is where offers and questions sit. For a
long session send the output to a scratch file and read all of it, not just the
end.

If the variable is empty, use the transcript path the compaction summary names.
If neither works, go from context and say "from memory only" in the verdict.
Skip the read only for a short session that was never compacted.

## Step 2: Check everything said against what happened

Walk the list in order. Each of these is one entry:

- **the user's side** — anything that asks for something, floats an idea
  ("let's also", "maybe we should", "one more thing", "later", "btw"), settles
  a decision, or states a preference
- **the assistant's side** — anything it offered or promised ("I'll also",
  "after X I'll", "want me to…?") and every question it asked

Give each exactly one ending, with evidence:

| Ending | Counts only if |
|--------|----------------|
| done | there is proof: a commit, a file, command output, a sent message. "I said I would" is not proof |
| answered / dropped | the user said so. Silence is not an answer |
| parked | it is written where a future session will look — name the file |
| **open** | none of the above |

This list stays internal. Only the open entries are reported.

## Step 3: Four more checks

1. **Decisions** — each one made in chat, including "let's not": is it in the
   project's decision log, rules file, or memory? Chat and commit messages do
   not count.
2. **Waiting** — on a person (must be told, owes an answer, must approve); on
   another session or agent, including ones this session started or forked
   (holds a deploy, must commit first, was messaged and never replied); on a
   job or a date (a scheduled run that will be the first real test, a deadline,
   an expiry). For each: who follows up, and where is that written?
3. **Claims** — said to work but never run for real; something told to the
   user, or posted to other people, that later turned out wrong and was never
   corrected.
4. **Left on the machine by this session** — processes, tunnels, test jobs in a
   scheduler, scratch files, toggled settings, test data in a live system, a
   secret printed into the chat. In a git repo: `git status --short` and
   unpushed commits, for this session's files only.

Before reporting, check each item is still true now — an item that was already
fixed is noise.

## Step 4: Close every open item

The session is going away, so an open item can end in only four ways:

- **done now**
- **written** where the next session will look — the project's own task list,
  status file, or decision log. Find it from the project's rules file; never
  invent a new kind of file
- **handed to the user**, by name, when only they can do it (tell a person,
  sign in, approve, pay)
- **dropped**, on the user's word

"I'll do it when X finishes" is not an ending. If it waits on another session,
hand it to that session or write it in the task list.

**Written down is not the same as closed.** If the user or another person
still has to act, it stays in the report even when a file already records it.

**Do the small things yourself, before reporting**, within the project's rules:
remove this session's own scratch and stop what it started; fix a line this
session made stale; write down a decision the user already made; park an open
request in the task list; update the project's status entry for this work.
Commit only where the project's rules let you without asking. Never push,
delete anything that isn't this session's scratch, message a person, or touch
another session's files — those are questions.

## Step 5: Report

**Clean:**

```
Safe to archive. <what this session did, one clause> (14 requests: 13 done, 1 parked.)

If you come back later
Stands at: <one line>
Next: <one line, or "nothing">
Written in: <files>
```

**Not clean — verdict, numbered items, what was done, the note. No preamble:**

```
Not ready to archive — 2 for you to decide, 1 waiting. (212 messages re-read: 31 requests, 28 done, 3 open.)

Decide
1. Splitting the two big files — you asked on 2 Dec, never started. → recommend: park it, one line in TODO.md
2. The closing post says "all passed" but the mail test never ran. → recommend: I post a one-line correction

Waiting
3. Three commits are not live; the other session holds the deploy. → written in STATUS.md with the check to run, and that session knows

Done just now: removed the scratch test folder, fixed the test count in STATUS.md, recorded the sender decision.

If you come back later
Stands at: warnings built and committed, not live until the other session deploys
Waiting on: the other session's deploy; the address reply from accounting
Next: check the deployed copy matches, then the three log lines
Written in: STATUS.md, decisions.md

Answer by number ("1 yes, 2 no"), or "go" for all my recommendations.
```

Rules for the output:

- Numbered items, at most 5; more than that, keep the 5 that matter and say
  "+N minor"
- Each item stands alone in plain words: what it is, when it came up, then `→`
  the recommendation. The user has often forgotten the context — a bare file
  name or ticket number is not a description
- Things that need nothing are not listed: no line for files this session did
  not touch, for scratch that cleans itself, or for work that is finished
- The note is 3–5 lines. When the project has a status file it also goes
  there, replacing the old entry for this work — not as a dated log
- An item the user already answered or passed over in an earlier run is not
  raised again unless it changed

## Do not manufacture work

- Old backlog and standing machine state are not this session's loose ends,
  unless this session made them worse
- "Could be improved" is not open. An idea counts only if someone raised it
- Advisory sessions, and ones that answered their own question, are clean

**"Safe to archive" is a correct answer, not a lazy one.** An item counts only
if the user, coming back in a few days, would be worse off not knowing it.
