# check-the-stacks

A skill and a starter template for keeping your own **Stacks**: a personal,
cross-project library of build knowledge that lives above and outside every AI
tool you use, so what you learn in one tool, one project, or one year is still
reachable from any other.

The library is plain markdown in a git repository. The skill is one short
instruction file that tells your AI tools to look there before proposing an
approach, and to write there when something was hard. That is the whole system.

## The problem this solves

Every AI platform keeps its memory inside itself, and usually inside one
project at a time. Claude's Project memory does not cross Projects. Gemini does
not see what Claude learned. Copilot sees neither. Switch tools, or start a new
project in the same tool, and the technique you fought for last month is gone.
You solve it again.

A better memory feature inside any one platform just moves the silo. The fix is
a place no platform owns: a plain-text library every platform is pointed at,
that outlives all of them, and that you can carry to whatever tool comes next.
The platforms are readers. None of them is the home.

## What is in this repo

```
check-the-stacks/
├── check-the-stacks/
│   └── SKILL.md          # the skill: install this in your AI tool
├── template/
│   └── stacks/           # a starter library: copy this into your own repo
│       ├── README.md     # entry format and shelf template
│       ├── CATALOG.md    # the index, empty
│       ├── inbox.md      # the one file safe to write through a cloud mirror
│       ├── entries/
│       └── shelves/
└── examples/
    └── 20260827-0645-portable-format-disposable-tools.md   # a real entry
```

## How the library is organized

Three layers, and searching the wrong layer is how a library silently fails.

- **`CATALOG.md`**: every entry, one line each. The index. Your AI reads this
  in full, every time, because the useful connection is often to an entry it
  was not looking for.
- **`entries/`**: one file, one idea. Named `YYYYMMDD-HHMM-slug.md`. The
  timestamp ID is permanent; files can be re-filed and links still resolve
  because links lead with the ID, not the path.
- **`shelves/`**: curated lists of entry IDs around a theme, with a one-line
  gloss each. Shelves hold no content of their own.

Plus `inbox.md`, which exists for one reason explained below.

Entries come in three types:

- **technique**: a puzzle fought and won. Problem, dead ends and why each
  failed, what worked (runnable), what will bite next time.
- **option**: a tool or approach worth weighing, with what it costs.
- **principle**: the durable lesson underneath. Ages best.

Every entry carries a `verified` date. Build knowledge rots; anything older
than about six months that names a version, flag, or API is a lead, not a fact.

## Git and a cloud mirror, and why both

The library lives in **git** because git gives history, diffs, merges, and a
real backup. A change is a commit with a message. When two edits collide, git
shows exactly where.

But some AI sessions have no filesystem. A web chat cannot see a repo on your
laptop. It can see Google Drive, OneDrive, or Dropbox through a connector. So a
**cloud folder mirrors the inner content folder** as a read surface.

Two rules fall out of this:

1. **Never sync the repo root.** Syncing the hidden `.git` folder through a file
   sync service corrupts the repository. Mirror only the inner `stacks/`
   folder. This is why the layout has two nested folders with the same name.
2. **Writes are asymmetric.** A session that can reach the repo writes the
   entry, the catalog line, and any shelf link, and commits them together. A
   session that only has the cloud connector appends to `inbox.md` and nothing
   else, because a cloud-side edit has no commit, and sync services resolve
   conflicts by creating a "conflicted copy" file rather than merging. You file
   the inbox properly later from the machine with the repo.

In practice the inbox is rarely used. On the machine that holds the repo,
every session can reach it, whether that is an agent in a terminal or a
browser chat with a filesystem connector. The inbox is for sessions that
cannot: an AI app on your phone, a browser chat on a day the filesystem
connector is not running, or a tool that reads your cloud drive but has no
way onto your machine. Those sessions can still read the whole library. They
just have one place to write.

The template's `CATALOG.md` and shelf template open with a guard note saying
this, and `inbox.md` says it is the one safe place to write. Both matter: a
session that reads three prohibitions and no permitted path concludes it
should not write anywhere, and the knowledge is lost.

## Setup

Takes about an afternoon.

1. **Make the library repo.**
   ```bash
   mkdir -p ~/repos/stacks && cd ~/repos/stacks && git init
   cp -R /path/to/check-the-stacks/template/stacks ./stacks
   git add . && git commit -m "Start the Stacks"
   ```
   Push it to a private remote (GitHub, GitLab, anywhere) for offsite backup.

2. **Mirror the inner folder.** Point your sync client at `~/repos/stacks/stacks`
   only. In Google Drive for Desktop that is *Computers > Add folder*. Never add
   the repo root.

3. **Install the skill.** Copy the `check-the-stacks/` folder to wherever your
   AI tool loads skills at the account or global level, so it is present in
   every session and every project. For Claude that is the skills setting in
   Claude.ai, or `~/.claude/skills/` for Claude Code. For other agents that
   support the Agent Skills format, see their docs; the format is an open
   standard at https://agentskills.io. If you edited the default repo path,
   edit the **Location** line in `SKILL.md` to match.

4. **Give web sessions the mirror.** In any AI project that lacks filesystem
   access, enable the cloud-folder connector so the skill can read the catalog.

5. **Capture your first entry.** Next time something takes more than twenty
   minutes of fighting, say "add this to the stacks" at the end of the session.
   The AI that just watched the struggle writes the entry, records the dead
   ends it tried, adds the catalog line, and commits. You read it and correct
   it. The only thing you supply is the signal.

6. **Drain the inbox occasionally.** From a session with the repo, say "check
   the stacks inbox" and any notes left by phone or cloud-only sessions get
   filed as real entries.

## Three rules that keep it useful

- **Record dead ends, not just fixes.** The list of what did not work stops the
  next session from proposing it again with the same confidence.
- **Do not file what you cannot explain.** A pasted snippet looks like
  knowledge and is not. If it would not survive being asked why it works, it
  is not ready.
- **Pointers, not copies.** When another skill or instruction file needs a
  technique, it references the entry ID rather than restating it. One copy,
  one place to update, one place that can go stale.

## Is this tied to Claude?

No. The skill was written for Claude first, but the library is markdown in git
mirrored to a cloud folder, and any AI tool that can read GitHub or a cloud
drive can read it. Any tool that understands a skill, meaning a standing
instruction loaded into every session, can be handed the same doorbell.
Switching tools means reinstalling one short instruction file, not migrating a
library. See the example entry for the principle behind this.

## Known gaps

Things deliberately left alone until a library is big enough to show which
fix matters: the catalog carries no tags, so cross-domain discovery requires
opening entries; there is no confidence field separating an entry from reading
and an entry from real work; nothing rebuilds the catalog from the entries, so
a missed catalog line stays missed until someone notices.

## License

MIT. The example entry is included as a real illustration of the format.
