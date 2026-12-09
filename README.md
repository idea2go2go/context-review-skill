# Context Review

**A health check for a long Claude session: is something in the context window steering Claude
wrong, and what is taking up the room?**

[![Download the skill](https://img.shields.io/badge/Download%20the%20skill-ContextReview%2Eskill-2ea44f?style=for-the-badge)](https://github.com/idea2go2go/context-review-skill/raw/main/ContextReview.skill)

---

Long sessions go bad quietly. Claude doesn't tell you that it has built three turns on a number
it misread, that it's repeating its own history instead of thinking, or that two versions of your
file are both still in view. The answers just get a little worse, and you're left guessing
whether to push on or start over.

Say **context review** and Claude examines its own context window, then reports:

- **A diagnosis.** The four known ways a long context fails, each with a rating, the specific
  evidence, and what it is doing to Claude's answers right now.
- **What to double-check.** Up to five things Claude has been treating as settled that were never
  verified in the session. A session that has absorbed a wrong fact believes it, so this list is
  how you catch what Claude can't.
- **What fills the window.** A pie chart of the used context, each wedge named in the session's
  own words: "Dropbox rename script and its dry runs," never "code" or "research."

## The diagnosis

Illustrative output from a made-up session about renaming old photos:

| Failure mode | Rating | Evidence | Effect now |
|---|---|---|---|
| Poisoning | mild | "0 collisions" was read from the first 50 lines of the third dry run; the full log was never checked | The real run may still hit a name collision |
| Distraction | none | Checked: the three dry runs used different flags, and no instruction had to be repeated | None |
| Confusion | moderate | 40 MCP tools loaded, 2 used; a 9k-token listing of the tax folder was read and never used | Room spent on material this work never needed |
| Clash | mild | Both versions of `rename_photos.py` are in view: the one with the date-format bug and the fix | An edit could start from the stale copy |

> **Treated as settled, never verified:**
> 1. The third dry run found 0 collisions. Only its first 50 lines were read.
> 2. Every photo with no EXIF date was taken in 2014. That came from the folder name.
> 3. The 412 duplicate PDFs are safe to delete. Nothing checked which copies other folders link to.
>
> **Overall:** usable. Check the collision count before the real rename.

What keeps the diagnosis honest:

- **No bare "none."** Every rating has to say what was checked. An unexamined "none" is worth
  nothing to you.
- **Evidence you can find.** Each finding names the stretch of conversation or the item, so you
  can scroll back and look.
- **The effect now.** Each row says what the problem is likely doing to the next answer, so you
  know which ones matter today.

## The four failure modes, and what to do about each

The four come from Drew Breunig's [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)
(June 2025). The fixes here are the practical ones for a working session; his follow-up,
[How to Fix Your Context](https://www.dbreunig.com/2025/06/26/how-to-fix-your-context.html), goes
deeper.

| Failure mode | What it is | A practical fix |
|---|---|---|
| **Poisoning** | An error or misreading got into the context and has been treated as true ever since | Correct it out loud, then ask what was built on it. If a lot was, start a fresh session with a clean brief |
| **Distraction** | The history is so long that Claude leans on it instead of reasoning fresh | Compact, or hand off to a new session |
| **Confusion** | Material that doesn't apply here (unused tools, files read and never used) shapes answers anyway | Turn off the connectors and tools this work doesn't need |
| **Clash** | Parts of the context contradict each other: a reversed instruction, two versions of one file | Say which one governs, or have Claude re-read the current file |

## What fills the window

The Context panel in the Claude desktop app, and `/context` in Claude Code, tell you how many
tokens sit in each bucket: system prompt, tools, memory, messages. They can't tell you what the
Messages bucket is *about*. The review can, and that reading is what makes the diagnosis
specific.

From the same made-up session:

> **Dominant terms:** `rename_photos.py`, Dropbox, dry run, EXIF DateTimeOriginal, 2014 iPhone
> photos, `IMG_` prefix, 2019 tax folder, duplicate PDFs, sha256, 412 matches, collisions …

```
Fixed overhead                            ████████████████ 31%
Dropbox rename script and its dry runs    ████████████     24%
EXIF dates missing on 2014 iPhone photos  █████████        17%
Duplicate PDFs in the 2019 tax folder     ███████          13%
sha256 dedupe pass and its 412 matches    ████              8%
Session plumbing                          ██                4%
Other                                     ██                3%
```

Each wedge also gets a table row: tokens, percent, what form they take, the largest single
contributor, and confidence. The report closes with a few observations, including what a
compaction now would lose, and one line on how far off the estimates could be.

## When to run it

- A long session has started to feel off: repeated mistakes, forgotten instructions, odd tool
  choices.
- Before you act on what a long session concluded, to see which of its facts were never checked.
- Before a compaction, to see what the summary is about to throw away.
- Before handing a session to someone else, or deciding whether to start fresh.

## Install

**Claude desktop app / Cowork**

[**Download ContextReview.skill**](https://github.com/idea2go2go/context-review-skill/raw/main/ContextReview.skill), then either double-click it, or
open Claude → **Settings → Skills** and upload the file.

**Claude Code**

```
/plugin marketplace add idea2go2go/context-review-skill
/plugin install context-review@context-review
```

Then `/reload-plugins`. The first command registers the catalog; the second installs.

**No install**

Paste [PROMPT.md](PROMPT.md) into any session. It's the same instructions, written as a
one-off request.

## Use

Say **context review** or **context check**, or ask whether the context is poisoned, distracted,
confused or clashing. For real numbers instead of estimates, give it a measured breakdown first:

- **Claude desktop app:** attach a screenshot of the Context panel. (Where the session-management
  tools are available, it can also fetch the figures itself.)
- **Claude Code:** run `/context`, then ask.

With neither, it says so and labels every number as an estimate.

## How it works

- **It's a self-exam, not a lab test.** Claude is reading its own context, and a session can't
  fully see its own poisoning. That is why the report hands you the unverified list instead of a
  clean bill of health, and says that a "none" on poisoning is weaker than a "none" elsewhere.
- **It reads only what's already in its context.** No file reads, searches, transcript files or
  subagents. The review must not add to the thing it measures.
- **It sizes the big items first.** File contents, tool output and fetched pages usually dwarf
  the conversation, so a review that remembers fifty exchanges but forgets one 40k-token file read
  gets the pie wrong.
- **The fixed overhead is one wedge.** System prompt, tool definitions, skills and memory files
  are plumbing; the analysis is about the content.
- **These are estimates from reading, not token counts.** The report says how far off they
  could be.

## License

This skill is prose only, licensed **CC BY 4.0**; see [LICENSE](LICENSE). © 2026 Paul Hess.
