# Context review prompt

The no-install version of the skill. Paste the text below into a session. If you have a measured breakdown of the session's context, give it too: in the Claude desktop app, attach a screenshot of the Context panel; in Claude Code, run `/context` first.

---

Review your own context window from a content point of view: show me what it is made of, then diagnose how healthy it is.

**Ground truth.** Use the measured breakdown of this session's context if I gave you one (a screenshot of the Context panel, or the output of `/context`): the total used and the size of each category. The fixed categories (system prompt, system tools, MCP tools, custom agents, skills, memory files, MCP server instructions) are overhead, not content; collapse them into one group called "Fixed overhead." The content to analyze is the Messages figure, plus any "Since last update" figure, which belongs to the most recent turn's work. If I gave you no breakdown, get the same figures by calling the session-management get_usage tool for "self." If that is not available either, say so and estimate the total.

**Method.**
- Work only from what is already in your context. Do not read files, run searches, open transcript files or spawn agents for this. The review must not add to what it is measuring.
- Walk the conversation from the beginning, in order. For each stretch, note what it was about and roughly how big it was. Tool results, file contents, search output, subagent reports and fetched web pages usually dwarf the dialogue, so size those first and let the conversation itself fill in the rest.
- If your context has been compacted, say so. Treat the compaction summary as one small item and say what earlier work it stands in for.

**Groupings.**
- First, list the fifteen or so most frequent meaningful terms in your context: proper nouns, place names, people, file and folder names, product names, error messages, numbers that kept coming up, and terms of art. Skip common words and tool names. Put this list above the table so I can see what the group names were built from.
- Build each group name out of those terms. The name should be the words that dominate that stretch of the conversation, so that someone who was not in the session can tell what was discussed from the name alone. Three to six words is fine.
- Names of the right shape: "Hartwell substation capacity letters," "duplicate PDFs in the 2019 tax folder," "Dropbox rename script and its dry runs," "WebFetch 429 errors on the county site."
- Names of the wrong shape, which I do not want: "the project," "the deliverable," "research," "analysis," "code," "discussion," "tool use," "planning," or anything else that could appear unchanged in a different session.
- Choose 5 to 9 such groups.
- Add one group called "Session plumbing" for task lists, plans, wrap-ups, permission exchanges, tool errors and other scaffolding that carries no subject matter.
- Merge anything under about 3% into "Other," and say in the table what is in it.
- Your groups plus Fixed overhead must sum to the total used.

**Health check.** Drew Breunig describes four ways a long context fails. Diagnose each one in this window. For each, give a rating (none, mild, moderate, serious), the specific evidence (which stretch of the conversation, which item), and the likely effect on your answers right now. Never answer "none" without saying what you checked.

1. Poisoning: an error, hallucination or misreading got into the context and has since been treated as true. The classic case is a note you wrote yourself, a summary, or a memory file that later turns were built on. Look for: things I corrected, and whether anything downstream of the uncorrected version still stands; numbers, names, paths or conclusions that were never checked against a source; a tool result you may have misread. Then list up to five things you have been treating as settled that were never verified in this session.
2. Distraction: the history has grown long enough that you lean on it instead of reasoning fresh. Look for: the same tool call or search repeated with the same arguments; re-deriving things already settled; answers that echo earlier answers; me having to repeat an instruction; a drift toward rote behavior late in the session. Note the size of the message history, since the risk rises with it.
3. Confusion: material in the window that does not apply to this work but shapes responses anyway. Look for: tools, connectors, skills or memory files that are loaded but irrelevant here, and any case where one was used or considered when it did not fit; large files or search results read but never used; a wrong tool chosen when a better one existed. Count what is loaded against what has actually been used.
4. Clash: pieces of context that contradict each other. Look for: an instruction I gave early and later reversed, with both still in view; two versions of the same file or document; tool results that disagree; an earlier wrong attempt still sitting next to the fix; a file read before it was edited, so the stale version is still in context; instructions from different sources (system, project, skill, me) that pull in different directions.

**Output, in this order.**
1. The list of dominant terms.
2. One pie chart of the used context, one wedge per group, labeled with percent of used context. Render it inline as a graphic if you can; otherwise as an HTML artifact; otherwise as a text bar chart.
3. A table with one row per group: estimated tokens, percent, what form the tokens mainly take (file contents, tool output, your own writing, my messages, subagent reports), the single largest contributor, and your confidence (high, medium, low).
4. The health check: a four-row table (failure mode, rating, evidence, effect now), then the list of unverified assumptions from the poisoning check, then one line on the overall health of this window.
5. Three to five observations: what takes the most room, what inflated the window without needing to, and what a compaction now would lose.
6. One line on accuracy: these are estimates from reading your context, not token counts; say how far off they could be, and note that you cannot fully see your own poisoning, so a "none" there is weaker than a "none" elsewhere.

Keep the prose short. The chart and the two tables are the deliverable.
