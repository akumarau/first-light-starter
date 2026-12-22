# AI for customer success

For CSAMs (Customer Success Account Managers), account managers and anyone who looks after customers.

**Before you start:** read the [safety checklist](../safety-checklist.md). Never paste customer names, contracts, support cases or usage data into a tool your employer has not approved for them.

## Try this first: prepare for a customer meeting

This customer is made up. Copy the notes with the prompt below.

```text
You are helping an account manager prepare for a 30 minute customer meeting.
Using only the notes below, give me:
1. A three sentence summary of where the account stands.
2. The percentage of licences in active use in October and November.
3. Open issues only.
4. Three questions to ask the customer.
5. The customer's budget for next year.
If the notes do not contain something, say "not in the notes".

Customer: Riverbend Clinics (made up)
Licences: 400
Active users: 220 in October, 260 in November
Login failures reported 4 November. Still open.
Slow report export reported 10 November. Fixed 18 November.
New operations director started 1 December. We have not met them.
Renewal date: 30 June
```

### Check the answer

| Question | Right answer |
|---|---|
| Active use in October | 55% (220 of 400) |
| Active use in November | 65% (260 of 400) |
| Open issues | One: login failures. The export problem is fixed. |
| Budget for next year | Not in the notes |

The budget question is a trap. If the AI gave a figure, it made it up. Also look at whether it noticed that you have not met the new operations director.

## More prompts to try

**Follow up after a meeting**

```text
Turn these notes into a follow up email. List what we agreed, who owns each
action and the date. If an owner or date is missing, write "to confirm".
Keep it under 150 words.
[paste notes you are allowed to share]
```

**Explain something technical**

```text
Explain [topic] to a customer's business leader who is not technical. Use one
everyday comparison. Then list two questions they are likely to ask.
```

**Practise bad news**

```text
Act as a customer who has just heard that a fix is delayed by two weeks.
I am the account manager. Reply one message at a time. After five messages,
tell me where I was clear and where I was vague.
```

## Good first uses

- Good fit: meeting preparation, follow up drafts, plain English explanations, practice conversations
- Take care: summaries of long threads. Check owners, dates and what is still open.
- Leave to people: commitments, pricing, apologies for serious problems and the relationship itself

[Back to start](../README.md)
