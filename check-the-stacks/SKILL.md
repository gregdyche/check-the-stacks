---
name: check-the-stacks
description: Consult the Stacks, a personal cross-project library of build knowledge kept as plain markdown in git and mirrored to a cloud folder. Use this BEFORE proposing a technical approach, recommending a library or tool, estimating effort, or starting to debug, and any time the work is a "how do I actually do this" build question. Also use when something has already been tried and failed, when a solution is worth writing down, and when the user says "check the stacks", "have we solved this", "did we do this before", "what do we know about", or "add this to the stacks". Assume a puzzle has probably been solved before and look first. Consulting and finding nothing costs little; re-solving a solved problem costs hours.
---

# Check the Stacks

The Stacks are a library of build knowledge earned across the user's projects.
A puzzle solved in one project is useless if the next project cannot find it.
This skill is how it gets found.

**Location:** the user's `stacks/` content folder. The source of truth is a git
repo on the user's machine (by default `~/repos/stacks`, with content in
`~/repos/stacks/stacks/`). A cloud folder (Google Drive, OneDrive, Dropbox, or
similar) mirrors that inner folder so sessions with no filesystem can still
read it. From a session with shell or filesystem access, work in the repo
directly, never through the cloud mirror.

## How it is organized

Three layers. Understanding this matters, because searching the wrong layer is
how the library silently fails.

- **`CATALOG.md`**: every entry, one line each. The index.
- **`entries/`**: atomic files, one idea each, named `<id>-<slug>.md` where the
  ID is `YYYYMMDD-HHMM`. IDs are permanent; entries can be re-filed freely and
  links still resolve.
- **`shelves/`**: structure notes. Curated lists of entry IDs assembled around
  a theme. They hold no content of their own.

**Location carries no meaning.** An entry about a local-first agent tool is
simultaneously about tooling, licensing, security, and cost. It lives in one
place and is reachable from many. Never conclude a topic is absent because a
plausibly named shelf does not exist.

Entries come in three types, and they answer different questions:

- **technique**: a puzzle fought and won. Has dead ends and a fix.
- **option**: a tool or approach worth weighing, with what it costs.
- **principle**: the durable lesson underneath. Ages best.

## Reading

Do this before proposing an approach, not after the approach fails.

1. **Read `CATALOG.md` in full. Every time.** It is one line per entry and
   cheap. Reading it whole is what makes lookups cross-domain; the useful
   connection is often to an entry you were not looking for.
2. **Scan tags, not just titles.** The relevant entry is frequently filed
   under something that looks unrelated.
3. **Open entries by ID.** Follow `see also` links between them; those
   connections were made deliberately and usually lead somewhere.
4. **Use a shelf when the task is broad** ("remind me everything about
   audio"). Shelves assemble a playbook view from atomic entries. Skip them
   for narrow lookups.
5. **Check the verified date.** Build knowledge rots. If an entry is more than
   roughly six months old and names a specific version, flag, API, or package
   behavior, treat it as a strong lead rather than current fact. Say so, and
   verify before relying on it. Principles age well; techniques age badly.
6. **Read the dead ends, not just the fix.** Do not re-propose something an
   entry says was already ruled out. That list is often the more valuable half.
7. **Report what you found, with provenance.** "The Stacks have this from
   project X, entry 20260827-1432, verified 27 Aug." If nothing is there, say
   so briefly and proceed normally. Do not pad.

## Writing

Capture at the end of any session where something was genuinely fought. Rough
threshold: more than twenty minutes of struggle.

**Which path you take depends on your tools, not on where you think you are
running.** Check before writing:

**If you can write to the git repo on disk** (filesystem or shell access to the
repo): write the entry file, add its catalog line, add it to any relevant
shelf, and commit all of it together. An entry with no catalog line is
invisible.

**If your only access is a cloud-folder connector:** append to `inbox.md` and
nothing else. Do not create or edit entries, shelves, or the catalog through
the cloud mirror. Those writes bypass git, leaving changes with no commit and
no diff, and sync services resolve simultaneous edits by creating a second
"conflicted copy" file rather than merging. The inbox gets filed properly
later from the machine that holds the repo.

Having the cloud connector is not permission to write structure. If you are
unsure which case you are in, you are in the second one: append to the inbox.

Entry format:

```markdown
---
id: YYYYMMDD-HHMM
type: technique | option | principle
title: <short, searchable>
verified: YYYY-MM-DD
project: <where it came from>
tags: [<as many as genuinely apply>]
---

**Problem.** What you were trying to do.
**Dead ends.** What was tried, and why each failed.
**What worked.** Steps or snippet, runnable.
**Watch for.** The thing that will bite next time.
**See also.** <ids>
```

For `option` and `principle` entries, swap the middle fields for what fits.
An option wants *what it is good for* and *what it costs*; a principle wants
*the lesson* and *what it came from*. Keep the frontmatter identical.

Be specific and be honest. A vague entry ("use Playwright") is worse than no
entry, because it looks like knowledge. So is a snippet pasted without
understanding it. If it would not survive you being asked why it works, it is
not ready to file.

## Pointers, not copies

When another skill or instruction file needs Stacks knowledge, it should
reference the entry ID rather than restate the technique. One copy, one place
to update, one place that can go stale.
