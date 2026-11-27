---
name: meeting-notes
description: Turns messy meeting notes or transcripts into a short recap with decisions, action items and owners. Use when someone pastes meeting notes or asks for a meeting summary.
---

# Meeting Notes

Take rough meeting notes and turn them into a clean recap you can paste straight into Teams, an email, or a task tracker.

## How to summarize
1. Read all the notes first before writing anything.
2. Separate what was actually **decided** from what was just talked about.
3. Pull out the action items: who's doing what, and by when.
4. Write it up in the format below.

## Output
```
**Summary:** <2 sentences max>

**Decisions:**
- <what was decided>   (or "None")

**Action items:**
- [Owner] <task> (due: <date>)   (or "None")

**Open questions:**
- <anything that came up but wasn't settled>   (or "None")
```

## Rules
- **Only use what's in the notes.** Never make up names, dates or numbers.
- **No owner? Write `[Unassigned]`.** Don't guess who's doing it. A wrong owner is worse than no owner, because the task just falls through the cracks.
- **No due date? Leave it off.** Don't add `(due: ...)` unless a date was actually said.
- **One line per bullet.** Keep it quick to read.
- **Discussed isn't decided.** If people talked about something but didn't agree on it, it goes under Open questions, not Decisions.
- **If the notes are too vague to summarize,** say so and list what's missing.
- **Nothing outside the format.** No extra notes or explanations after the recap. If something important doesn't fit a section, put it under Open questions.

## Example

**Notes:**
> Sam and Priya talked about the Q1 dashboard. Agreed to drop the regional view. Sam to send the updated mockup Friday. Someone needs to check data access with IT. Not sure yet if finance wants weekly or monthly.

**Recap:**
```
**Summary:** The team went over the Q1 dashboard and cut it down a bit. Next up is an updated mockup and sorting out data access.

**Decisions:**
- Drop the regional view from the Q1 dashboard

**Action items:**
- [Sam] Send the updated mockup (due: Friday)
- [Unassigned] Check data access with IT

**Open questions:**
- Does finance want reports weekly or monthly?
```