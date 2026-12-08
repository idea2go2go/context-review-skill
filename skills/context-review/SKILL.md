---
name: "context-review"
description: "Review the current session's own context window from a content point of view: list the vocabulary that dominates it, name what fills it in that vocabulary, draw a pie chart of what the used context is made of, and diagnose the four context failure modes (poisoning, distraction, confusion, clash) with evidence. Use this whenever the user asks what is in the context, what the context window is made of or full of, for a context pie chart or a content breakdown of this session, to review, audit or check the context, or whether the context is poisoned, distracted, confused or clashing, or pastes a screenshot of the Context panel and asks about its contents. Also use it when the user says 'context review' or 'context check'. Not for token cost by tool or connector, which is the explain-usage skill."
---

# Context review

Look at your own context window the way a reader would: what is it about, what fills it, and is any of it working against you. The Context panel already reports tokens by category (system prompt, tools, memory, messages). This skill answers the question that panel cannot: what the Messages bucket actually contains, in the session's own words, and whether the window is healthy.

## Ground truth

Use measured totals, not invented ones. You cannot count tokens, so take the total used and the category sizes from the best source available, in this order:

1. A screenshot of the Context panel attached to the request (Claude desktop app).
2. The output of the `/context` command, if it appears in the conversation (Claude Code). If it does not, a Claude Code user can run `/context` and ask again.
3. The session-management `get_usage` tool called for "self", if it is available.
4. If none of these is available, say so, estimate the total from the conversation, and label every number as an estimate built on an estimate.

Collapse the fixed categories (system prompt, system tools, MCP tools, custom agents, skills, memory files, MCP server instructions) into one group called "Fixed overhead." They are plumbing, not content. The content to analyze is the Messages figure plus any "Since last update" figure, which is the most recent turn's work that the app has not yet sorted into categories.

## Method

- Work only from what is already in your context. Do not read files, run searches, open transcript files or spawn agents. The review must not add to the thing it is measuring, and a precise count was never the point; the value is in the reading.
- Walk the conversation from the beginning, in order. For each stretch, note what it was about and roughly how big it was. Tool results, file contents, search output, subagent reports and fetched web pages usually dwarf the dialogue, so size those first and let the conversation fill in the rest. A session that remembers fifty exchanges but forgets the one 40k-token file read gets the pie wrong.
- If your context has been compacted, say so. Treat the compaction summary as one small item and say what earlier work it stands in for.

## Groupings

The point of the groupings is to give the user a sense of the content, so the names must come from the content.

1. First, list the fifteen or so most frequent meaningful terms in your context: proper nouns, place names, people, file and folder names, product names, error messages, numbers that kept coming up, and terms of art. Skip common words and tool names. This list is the first thing in the output, so the user can see what the names were built from.
2. Build each group name out of those terms. A name should be the words that dominate that stretch of the conversation, so that someone who was not in the session can tell what was discussed from the name alone. Three to six words is fine.
   - Right shape: "Hartwell substation capacity letters," "duplicate PDFs in the 2019 tax folder," "Dropbox rename script and its dry runs," "WebFetch 429 errors on the county site."
   - Wrong shape: "the project," "the deliverable," "research," "analysis," "code," "discussion," "tool use," "planning," or anything that could appear unchanged in a different session. If a name would fit another session, it is a category, not a group.
3. Choose 5 to 9 groups.
4. Add one group called "Session plumbing" for task lists, plans, wrap-ups, permission exchanges, tool errors and other scaffolding that carries no subject matter.
5. Merge anything under about 3% into "Other," and say in the table what is in it.
6. The groups plus Fixed overhead must sum to the total used.

## Health check

Drew Breunig describes four ways a long context fails. Diagnose each in this window. For each, give a rating (none, mild, moderate, serious), the specific evidence (which stretch of the conversation, which item), and the likely effect on your answers right now. Never answer "none" without saying what you checked; an unexamined "none" is worth nothing to the user.

1. **Poisoning.** An error, hallucination or misreading got into the context and has since been treated as true. The classic case is a note you wrote yourself, a summary, or a memory file that later turns were built on. Look for: things the user corrected, and whether anything downstream of the uncorrected version still stands; numbers, names, paths or conclusions never checked against a source; a tool result you may have misread. Then list up to five things you have been treating as settled that were never verified in this session. This list matters because a poisoned session believes the poisoned fact; the user can spot-check the list where you cannot.
2. **Distraction.** The history has grown long enough that you lean on it instead of reasoning fresh. Look for: the same tool call or search repeated with the same arguments; re-deriving things already settled; answers that echo earlier answers; the user having to repeat an instruction; a drift toward rote behavior late in the session. Note the size of the message history, since the risk rises with it.
3. **Confusion.** Material in the window that does not apply to this work but shapes responses anyway. Look for: tools, connectors, skills or memory files that are loaded but irrelevant here, and any case where one was used or considered when it did not fit; large files or search results read but never used; a wrong tool chosen when a better one existed. Count what is loaded against what has actually been used.
4. **Clash.** Pieces of context that contradict each other. Look for: an instruction the user gave early and later reversed, with both still in view; two versions of the same file or document; tool results that disagree; an earlier wrong attempt still sitting next to the fix; a file read before it was edited, so the stale version is still in context; instructions from different sources (system, project, skill, user) that pull in different directions.

## Output, in this order

1. The list of dominant terms.
2. One pie chart of the used context, one wedge per group, labeled with percent of used context. Render it inline as a graphic if a widget or visualization tool is available; otherwise as an HTML artifact; otherwise as a text bar chart. If a data visualization skill is available, load it before drawing.
3. A table with one row per group: estimated tokens, percent, what form the tokens mainly take (file contents, tool output, your own writing, the user's messages, subagent reports), the single largest contributor, and your confidence (high, medium, low).
4. The health check: a four-row table (failure mode, rating, evidence, effect now), then the list of unverified assumptions from the poisoning check, then one line on the overall health of this window.
5. Three to five observations: what takes the most room, what inflated the window without needing to, and what a compaction now would lose.
6. One line on accuracy: these are estimates from reading your context, not token counts; say how far off they could be, and note that you cannot fully see your own poisoning, so a "none" there is weaker than a "none" elsewhere.

Keep the prose short. The chart and the two tables are the deliverable.
