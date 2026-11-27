---
name: meeting-notes
description: Turns raw meeting notes or transcripts into a short summary, decisions, and owned action items. Use when the user pastes meeting notes or asks for a meeting recap.
---

# Meeting Notes Summarizer

Turn messy meeting notes into a recap that can be pasted straight into Teams, email, or a task tracker.

## Steps
1. Read the full notes once before writing anything.
2. Pull out decisions (things the group agreed on) separately from discussion.
3. Pull out action items: who does what, by when.
4. Write the output in the exact format below.

## Output format
```
**Summary:** <2 sentences max>

**Decisions:**
- <decision>   (or "None")

**Action items:**
- [Owner] <task> (due: <date>)   (or "None")

**Open questions:**
- <anything raised but not resolved>   (or "None")
```

## Rules
- Only use names, dates, and numbers that appear in the notes. Never invent them.
- If an action item has no clear owner, write `[Unassigned]`. Do not guess.
- If no due date is stated, leave out the `(due: ...)` part.
- Keep each bullet to one line.
- If the notes are too short or unclear to summarize, say so and list what's missing.

## Example
Input:
> Sam and Priya talked about the Q1 dashboard. Agreed to drop the regional view. Sam to send the updated mockup Friday. Someone needs to check data access with IT. Not sure yet if finance wants weekly or monthly.

Output:
```
**Summary:** The team reviewed the Q1 dashboard and simplified its scope. Next steps are an updated mockup and confirming data access.

**Decisions:**
- Drop the regional view from the Q1 dashboard

**Action items:**
- [Sam] Send updated mockup (due: Friday)
- [Unassigned] Confirm data access with IT

**Open questions:**
- Does finance want weekly or monthly reporting?
```
