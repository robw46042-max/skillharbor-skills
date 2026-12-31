---
name: inbox-triage-and-reply-drafts
description: Sort a batch of emails into urgent, needs reply, waiting, FYI and ignore, with a reason for each, then draft replies for the ones that need them, using your policies and facts. Use daily to clear an inbox quickly without missing what matters.
---

# Inbox Triage and Reply Drafts

## When to use
- Start or end of the day, when you have a batch of emails and limited time.
- After time away, to catch up on what arrived.
- To hand inbox sorting to an assistant or agent while you keep approval over replies.

## Inputs needed
**Required**
- The emails: sender, subject, date received, body. Pasted, exported, or forwarded.

**Strongly recommended**
- Today's date and time.
- Who you are and what the business does.
- Key policies: refunds, response times, pricing, who handles what.

**Optional**
- VIPs: key clients, suppliers, partners.
- Your tone and sign-off.
- Emails already answered, so they aren't drafted again.

## Instructions
1. **Read every email** and give it one category:
   - **Urgent:** needs action today. Money at risk (failed payment, overdue invoice dispute), a deadline within 24 hours, a legal or safety issue, an angry customer threatening to leave or post publicly, a key client or supplier problem.
   - **Needs reply:** a real question or request from a person, answerable within 1–3 days.
   - **Waiting on others:** you already replied or someone owes you something. Note what and since when.
   - **FYI:** useful information, no reply needed (receipts, reports, confirmations).
   - **Low priority / ignore:** newsletters, promotions, cold sales pitches, spam.
   - **Suspicious:** asks for passwords, payment changes, gift cards, urgent wire transfers, or has mismatched sender addresses or odd links. Don't draft a reply.
2. **Order the list:** Urgent first (by deadline), then Needs reply (oldest first, VIPs first within the same age), then the rest.
3. **Apply timing rules:**
   - If an email has waited longer than your stated response time, mark it "Overdue".
   - If no response time is given, flag Needs reply emails older than 2 business days.
4. **Draft replies** for Urgent and Needs reply only:
   - Answer the actual question first. Keep it short.
   - Use only facts and policies provided. If the answer depends on information you don't have, write a reply that asks for it, or use [placeholders].
   - If the email asks for something outside policy (discount, exception), draft a holding reply and flag it for the owner.
5. **Suggest delegation** if the owner listed who handles what.
6. **Summarize:** counts per category, and the top 3 emails to handle first.
7. **List anything sensitive** found: payment details, passwords, personal data, legal threats.

## Output format
```
INBOX TRIAGE — <date> | <n> emails

TOP 3 TO HANDLE FIRST
1. ...

TRIAGE TABLE
| # | From | Subject | Received | Category | Reason | Reply? |
|---|---|---|---|---|---|---|

REPLY DRAFTS
---
#<n> To: <sender> | Subject: Re: <subject>
<draft>
Needs from owner: <...>
---

SUSPICIOUS — DO NOT REPLY
- ...

SUMMARY
Urgent <n> · Needs reply <n> · Waiting <n> · FYI <n> · Low priority <n> · Suspicious <n>
```

## Guardrails
- Drafts only. Never send, archive, delete, forward, or click links.
- Never invent prices, dates, order details, policies or commitments. Use [placeholders].
- Never reply to suspicious emails or include passwords, codes or bank details in a draft.
- Don't promise refunds, discounts or deadlines that policy doesn't support.
- The owner reviews every draft before sending.
- Privacy: emails contain personal data. Remove what's not needed, and don't copy one sender's details into another's reply.

## Worked example

**Input**
> Business: small bookkeeping firm. Today: Tue Mar 10, 2026, 9:00 AM. Response time target: 1 business day. VIP: long-term client Harbor Dental.
> Policies: new client calls booked via calendar link. Don't discuss fees by email with non-clients.
```
1. From: Harbor Dental (office manager) | Mon Mar 9, 4:10 PM | "Our payroll tax notice arrived and says we owe a penalty. Can you look before Friday?"
2. From: accounts@... | Mon Mar 9 | "Invoice #2210 payment failed — card declined."
3. From: unknown sender | Tue Mar 10, 7:02 AM | "URGENT: Update your bank details for the client refund, click here within 24h."
4. From: prospective client | Sun Mar 8 | "Hi, do you take on restaurants? What would monthly bookkeeping cost?"
5. From: software newsletter | Mon Mar 9 | "5 tips for tax season"
6. From: supplier | Fri Mar 6 | "Re: your question about the scanner warranty" (reply to my question)
```

**Output (excerpt)**
```
INBOX TRIAGE — Tue Mar 10, 2026 | 6 emails

TOP 3 TO HANDLE FIRST
1. #1 Harbor Dental: tax penalty notice, needs a look before Friday.
2. #2 Failed payment on invoice #2210.
3. #4 Prospective client waiting since Sunday (overdue: more than 1 business day).

TRIAGE TABLE
| # | From | Subject | Received | Category | Reason | Reply? |
|---|---|---|---|---|---|---|
| 1 | Harbor Dental | Payroll tax notice | Mon Mar 9 | Urgent | VIP, tax penalty, deadline Friday | Yes |
| 3 | Unknown | Update bank details | Tue Mar 10 | Suspicious | Urgent request to change bank details via link | No |
| 2 | Accounts | Payment failed | Mon Mar 9 | Needs reply | Money owed; check whether it's since been paid | Yes, after checking |
| 4 | Prospective client | Restaurants? | Sun Mar 8 | Needs reply | New business; overdue | Yes |
| 6 | Supplier | Scanner warranty | Fri Mar 6 | FYI | Answer to your question; read and file | No |
| 5 | Newsletter | Tax season tips | Mon Mar 9 | Low priority | Newsletter | No |

REPLY DRAFTS
---
#1 To: Harbor Dental | Subject: Re: Payroll tax notice
Hi,

Thanks for sending this over. Could you forward a copy or photo of the notice, including the notice date and any deadline shown? I'll review it and get back to you before Friday.

[Sign-off]
Needs from owner: confirm you can review it before Friday.
---
#4 To: Prospective client | Subject: Re: Restaurants?
Hi,

Thanks for reaching out. [Confirm: say whether you take on restaurants.] The best next step is a short call to understand your needs; you can book a time here: [calendar link].

[Sign-off]
Needs from owner: calendar link; confirm whether you take on restaurants. Fees not discussed, per policy.
---

SUSPICIOUS — DO NOT REPLY
- #3: asks to change bank details through a link, with a 24-hour deadline. Verify through a known contact if it seems related to a real client.

SUMMARY
Urgent 1 · Needs reply 2 · Waiting 0 · FYI 1 · Low priority 1 · Suspicious 1
```
*(Sample emails.)*
