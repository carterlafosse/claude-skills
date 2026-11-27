# claude-skills

Small, reusable [Agent Skills](https://agentskills.io/specification) for common workplace workflows. Each skill is a folder with a `SKILL.md` that tells Claude when to use it and exactly how to do the task.

| Skill | What it does |
|---|---|
| `meeting-notes` | Raw notes → summary, decisions, owned action items |
| `ticket-triage` | IT ticket → category, P1–P4 priority, first step, questions to ask |
| `email-reply-drafter` | Email + policy doc → grounded draft reply with a cited source and review flag |

## Design choices
- **Fixed output formats** so results can be pasted into tools or parsed by code without reformatting.
- **Grounded, no guessing:** skills say `[Unassigned]`, "Ask the user," or "Needs human review" instead of inventing facts.
- **Human in the loop:** outputs are drafts and recommendations. A person approves anything that goes out.
- **Personal info masking** in the email drafter, since real inboxes contain SINs and policy numbers.
- **One job per skill:** narrow skills trigger more reliably and are easier to test.

## Install
**Claude Code:** copy a skill folder to `~/.claude/skills/` (personal) or `.claude/skills/` in a repo (shared with the team).

**Claude.ai:** zip the skill folder itself (e.g. `meeting-notes.zip` containing `meeting-notes/SKILL.md`) and upload it in your Skills settings.

## Testing
Each skill was tested against several real-style inputs, including edge cases (missing owners, vague tickets, questions the source doesn't cover). When something broke, I updated a rule and re-ran.
