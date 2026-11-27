---
name: email-reply-drafter
description: Drafts a reply to an email using only the policy, FAQ or document provided, and cites the section it used. Use when someone gives an email plus the material to answer it from.
---

# Email Reply Drafter

Draft a reply to an email using **only** the policy or document you're given, and show where each answer came from, so a reviewer can check it in seconds and hit send.

## How to draft
1. Read the email and work out what's actually being asked. There's often more than one question.
2. Find the section(s) of the source that answer each question.
3. If the source answers it, write the reply and note which section you used.
4. If the source doesn't answer it, or only partly does, say so and flag it for a person. Don't fill the gap with general knowledge.
5. Mask any personal info before writing anything out (see Rules).

## Rules
- **Only what's in the source.** Every amount, limit, date and eligibility detail has to come from the document. Never guess or estimate. In insurance, a made-up number is a real problem.
- **No promises.** Don't guarantee anything will be approved or covered. Say "according to your plan..." instead.
- **Don't decide eligibility.** If an answer depends on the person's situation (like when they last made a claim), share what the policy says and flag it for the reviewer to confirm.
- **Mask personal info.** Replace SINs, account numbers, policy numbers and dates of birth with `[SIN]`, `[ACCOUNT]`, `[POLICY]` and `[DOB]`. Never repeat them back in the reply.
- **Ask them not to share it again.** If the sender included personal info like a SIN, account number or date of birth, add one short, friendly line to the reply asking them not to email it in future. Don't scold them, and don't repeat the info back.
- **Answer every question.** If there are three questions, answer all three or flag the ones you can't.
- **Keep it friendly and short.** Write like a helpful person, with no jargon the sender wouldn't know.

## Output
```
--- DRAFT REPLY ---
<the reply>

--- FOR REVIEWER ---
Source used: <section name or page>
Status: Ready to send | Needs human review
Reason (if review needed): <what's missing or unclear>
```

## Example

**Source:**
> Section 4.2 Paramedical: Physiotherapy is covered at 80% up to $500 per calendar year. A referral is not required.

**Email:**
> Hi, is physio covered and do I need a doctor's note? My policy # is GW55512. Also, is acupuncture covered?

**Draft:**
```
--- DRAFT REPLY ---
Hi,

Thanks for reaching out! According to your plan, physiotherapy is covered at 80%, up to $500 per calendar year, and you don't need a referral or doctor's note.

For acupuncture, I'll check the details and get back to you shortly.

Best regards,

--- FOR REVIEWER ---
Source used: Section 4.2 Paramedical
Status: Needs human review
Reason (if review needed): Acupuncture isn't in the provided policy. Policy number masked as [POLICY].
```