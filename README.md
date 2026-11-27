# claude-skills

A few reusable Claude skills I built for everyday work tasks. Each skill is just a folder with a `SKILL.md` file that tells Claude when to use it and exactly how to do the job, so you get the same quality result every time instead of re-explaining the task.

I built these after thinking about where AI actually saves people time at work: the repetitive stuff like summarizing meetings, sorting IT tickets, and answering the same questions over email.

| Skill | What it does |
|---|---|
| `meeting-notes` | Turns messy meeting notes into a short summary, decisions, and action items with owners |
| `ticket-triage` | Takes an IT ticket and gives it a category, a P1–P4 priority, a first troubleshooting step, and questions to ask the user |
| `email-reply-drafter` | Drafts a reply using only a policy or FAQ you give it, cites the section it used, and flags anything it can't answer |

## Why I built them this way

- **Same format every time.** The output can go straight into Teams, an email, or a ticketing system without anyone cleaning it up.
- **No guessing.** If something's missing, the skill says so (`[Unassigned]`, "Ask the user", "Needs human review") instead of making it up. A wrong answer is worse than a blank one.
- **A person stays in charge.** Everything is a draft or a recommendation. Someone reviews it before it goes anywhere.
- **Personal info gets masked.** Real inboxes have SINs and policy numbers in them, so the email drafter replaces them with placeholders like `[SIN]`.
- **One job per skill.** Small, focused skills trigger more reliably and are way easier to test than one skill that tries to do everything.

## How to use them

**Claude Code:** copy a skill folder into `~/.claude/skills/` to use it everywhere, or into `.claude/skills/` inside a repo to share it with your team.

**Claude.ai:** zip the skill folder itself (so `meeting-notes.zip` contains `meeting-notes/SKILL.md`) and upload it in your Skills settings.

## Testing

I tested each skill on messy, realistic inputs, especially the edge cases: notes where nobody owns a task, vague tickets, and questions the policy doesn't cover. When a skill got something wrong, I tightened the rule in its `SKILL.md` and ran it again.