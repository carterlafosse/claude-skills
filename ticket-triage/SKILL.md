---
name: ticket-triage
description: Triages an IT support ticket with a category, a priority (P1-P4), and a suggested first troubleshooting step. Use when the user pastes a helpdesk ticket or a user's IT issue.
---

# IT Ticket Triage

Give every incoming ticket a consistent category, priority, and first step, so tickets reach the right queue quickly.

## Steps
1. Identify what is broken and who is affected.
2. Pick ONE category from the list below.
3. Set the priority using the impact × urgency table.
4. Suggest the single most likely first troubleshooting step.
5. List any missing info the technician should ask for.

## Categories
- Accounts & Access (passwords, lockouts, permissions, MFA)
- Hardware (laptops, monitors, printers, peripherals)
- Software (installs, crashes, licensing)
- Network (Wi-Fi, VPN, connectivity)
- Email & M365 (Outlook, Teams, OneDrive, SharePoint)
- Security (phishing, suspicious activity, lost/stolen device)
- Other

## Priority
| | One user | Team / department | Whole company |
|---|---|---|---|
| **Blocked, can't work** | P2 | P1 | P1 |
| **Degraded, workaround exists** | P3 | P2 | P2 |
| **Request / minor annoyance** | P4 | P3 | P3 |

## Rules
- Anything in the Security category is P2 or higher, even for a single user. A clicked phishing link is at least P2.
- Do not guess at facts the ticket doesn't state. Put them under "Ask the user."
- The first step should be something a Tier 1 tech can do in under 10 minutes.
- Never suggest a step that deletes data or resets a device as the first step.

## Output format
```
Category: <one category>
Priority: <P1-P4> (<one-line reason>)
Summary: <one sentence, plain English>
First step: <one concrete action>
Ask the user:
- <missing info>   (or "Nothing, enough info to start")
```

## Example
Input:
> hi, outlook keeps asking for my password since this morning and i cant get into teams either. everyone else seems fine. - Jordan, Finance

Output:
```
Category: Accounts & Access
Priority: P2 (one user fully blocked from email and Teams)
Summary: One user is getting repeated password prompts in Outlook and can't sign in to Teams.
First step: Check whether Jordan's account is locked or their password has expired in Active Directory / Entra ID, and unlock or reset it if needed.
Ask the user:
- Did you change your password recently?
- Are you seeing any MFA prompts on your phone?
- Is this on your work laptop, your phone, or both?
```
