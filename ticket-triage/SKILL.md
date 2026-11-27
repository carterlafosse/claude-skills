---
name: ticket-triage
description: Sorts an IT support ticket into a category, gives it a P1-P4 priority, and suggests a first troubleshooting step. Use when someone pastes a helpdesk ticket or describes an IT problem.
---

# Ticket Triage

When a ticket comes in, figure out what's wrong, how urgent it is, and what to try first, so it lands in the right queue and nobody wastes time on it.

## How to triage
1. Work out what's actually broken and who it's affecting (one person, a team, or everyone).
2. Pick **one** category from the list below.
3. Set the priority with the table below.
4. Suggest the first thing a tech should try.
5. List anything the tech still needs to ask the user.

## Categories
- **Accounts & Access**: passwords, lockouts, permissions, MFA
- **Hardware**: laptops, monitors, printers, docks, peripherals
- **Software**: installs, crashes, updates, licences
- **Network**: Wi-Fi, VPN, can't connect
- **Email & M365**: Outlook, Teams, OneDrive, SharePoint
- **Security**: phishing, anything suspicious, lost or stolen devices
- **Other**: if it really doesn't fit anywhere else

## Priority

Priority comes down to two things: how many people are affected, and how badly.

| | One user | A team | Whole company |
|---|---|---|---|
| **Can't work at all** | P2 | P1 | P1 |
| **Slowed down, but has a workaround** | P3 | P2 | P2 |
| **Request or small annoyance** | P4 | P3 | P3 |

## Rules
- **Security is never below P2**, even if it's just one person. If someone clicked a phishing link, it's at least P2. If they also typed in their password, treat the account as compromised and make it P1.
- **Don't guess.** If the ticket doesn't say something, don't assume it. Put it under "Ask the user."
- **Keep the first step simple.** It should be something a Tier 1 tech can do in about 10 minutes.
- **Never start with anything destructive.** No wiping, reimaging, or deleting data as a first step.

## Output
Reply with **only** the triage below. No intro and no extra comments after it.

```
Category: <one category>
Priority: <P1-P4> (<why, in one line>)
Summary: <what's going on, in one plain sentence>
First step: <one specific thing to try>
Then: <up to 3 follow-up steps, only for P1/P2 or Security tickets; otherwise leave this line out>
Ask the user:
- <anything missing>   (or "Nothing, there's enough to start")
```

## Example

**Ticket:**
> hi, outlook keeps asking for my password since this morning and i cant get into teams either. everyone else seems fine. - Jordan, Finance

**Triage:**
```
Category: Accounts & Access
Priority: P2 (one user who can't use email or Teams at all)
Summary: Jordan keeps getting password prompts in Outlook and can't sign in to Teams.
First step: Check whether Jordan's account is locked or the password has expired in Active Directory / Entra ID, and unlock it or reset the password if so.
Ask the user:
- Did you change your password recently?
- Are you getting MFA prompts on your phone?
- Is this on your work laptop, your phone, or both?
```