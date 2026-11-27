---
name: email-reply-drafter
description: Drafts a reply to an email question using only a provided policy, FAQ, or document, and cites the section used. Use when the user gives an email plus source material to answer from.
---

# Grounded Email Reply Drafter

Draft replies that are answered *only* from the source material the user provides, so a human reviewer can check them in seconds.

## Steps
1. Read the incoming email and work out the actual question(s) being asked.
2. Search the provided source material for the section(s) that answer it.
3. If the source answers it, draft a reply and cite the section.
4. If the source doesn't answer it, or only partly does, say so clearly and flag it for a human. Do not fill the gap from general knowledge.
5. Mask personal identifiers in the draft (see Rules).

## Rules
- **Grounded only:** every factual claim (amounts, limits, dates, eligibility) must come from the source material. Never invent or estimate.
- **No promises:** don't guarantee approval or coverage. Use "according to the policy, ..." wording.
- **Mask personal info:** replace SINs, account numbers, policy numbers, and dates of birth with `[SIN]`, `[ACCOUNT]`, `[POLICY]`, `[DOB]`.
- **Tone:** friendly, professional, short. No jargon the sender wouldn't know.
- If the email asks several questions, answer each one or flag the ones you can't answer.

## Output format
```
--- DRAFT REPLY ---
<reply text>

--- FOR REVIEWER ---
Source used: <section name / heading / page>
Status: Ready to send | Needs human review
Reason (if review needed): <what's missing or unclear>
```

## Example
Source (excerpt):
> Section 4.2 Paramedical: Physiotherapy is covered at 80% up to $500 per calendar year. A referral is not required.

Email:
> Hi, is physio covered and do I need a doctor's note? My policy # is GW55512. Also, is acupuncture covered?

Output:
```
--- DRAFT REPLY ---
Hi,

Thanks for reaching out. According to your plan, physiotherapy is covered at 80%, up to $500 per calendar year, and you don't need a referral or doctor's note.

For acupuncture, I'll confirm the details and follow up with you shortly.

Best regards,

--- FOR REVIEWER ---
Source used: Section 4.2 Paramedical
Status: Needs human review
Reason (if review needed): Acupuncture is not mentioned in the provided excerpt. Policy number [POLICY] was masked.
```
