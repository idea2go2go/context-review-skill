# Context Review

**Ask Claude what its own context window is made of, in the session's own words, and whether
any of it is working against you.**

[![Download the skill](https://img.shields.io/badge/Download%20the%20skill-ContextReview%2Eskill-2ea44f?style=for-the-badge)](https://github.com/idea2go2go/context-review-skill/raw/main/ContextReview.skill)

---

The Context panel in the Claude desktop app, and `/context` in Claude Code, tell you how many
tokens sit in each bucket: system prompt, tools, memory, messages. They can't tell you what the
Messages bucket is *about*, or whether something in it is quietly steering Claude wrong.

Say **context review** and Claude reads its own window the way a reader would, then reports:

- **What it's about.** The fifteen or so terms that dominate the session: names, files, places,
  error messages, numbers that kept coming up.
- **What fills it.** A pie chart of the used context, one wedge per stretch of work, each named
  from those terms. You get "Dropbox rename script and its dry runs," never "code" or
  "research."
- **How healthy it is.** A check for the four ways long contexts fail, each with a rating, the
  evidence, and what it means for Claude's answers right now.

## What you get

Illustrative output from a made-up session about renaming old photos:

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

| Failure mode | Rating | Evidence | Effect now |
|---|---|---|---|
| Poisoning | mild | "0 collisions" was read from the first 50 lines of the third dry run; the full log was never checked | The real run may still hit a name collision |
| Distraction | none | Checked: the three dry runs used different flags, and no instruction had to be repeated | None |
| Confusion | moderate | 40 MCP tools loaded, 2 used; a 9k-token listing of the tax folder was read and never used | Room spent on material this work never needed |
| Clash | mild | Both versions of `rename_photos.py` are in view: the one with the date-format bug and the fix | An edit could start from the stale copy |

The full report also gives a table per group (tokens, percent, what form they take, the largest
single contributor, confidence), up to five things Claude has been treating as settled but never
verified, a few observations on what a compaction now would lose, and one line on how far off
the estimates could be.

## The four failure modes

From Drew Breunig's [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)
(June 2025):

| | |
|---|---|
| **Poisoning** | An error or misreading got into the context and has been treated as true ever since |
| **Distraction** | The history is so long that Claude leans on it instead of reasoning fresh |
| **Confusion** | Material that doesn't apply here (unused tools, files read and never used) shapes answers anyway |
| **Clash** | Parts of the context contradict each other: a reversed instruction, two versions of one file |

The skill never accepts a bare "none." Each rating has to say what was checked. And because a
poisoned session believes the poisoned fact, it hands you the list of unverified assumptions to
spot-check, since Claude can't.

## When to run it

- A long session has started to feel off: repeated mistakes, forgotten instructions, odd tool
  choices.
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

Say **context review** or **context check**, or ask what the context window is full of. For real
numbers instead of estimates, give it a measured breakdown first:

- **Claude desktop app:** attach a screenshot of the Context panel. (Where the session-management
  tools are available, it can also fetch the figures itself.)
- **Claude Code:** run `/context`, then ask.

With neither, it says so and labels every number as an estimate.

## How it works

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
