# AI for finance

For Finance Managers, analysts and anyone who owns a budget.

**Before you start:** read the [safety checklist](../safety-checklist.md). Never paste unreleased results, payroll details or bank details into a tool your employer has not approved for them.

## Try this first: explain a budget variance

This data is made up. Copy it with the prompt below.

```text
You are helping a Finance Manager prepare a monthly review.
Using only the table below:
1. Calculate the variance for each line and in total, in dollars and percent.
   Variance is actual minus budget. Percent is variance divided by budget.
2. Name the two lines that need attention first, and say why.
3. List the questions I should ask each budget owner.
Do not guess at causes. The table does not contain them.

Line, Budget, Actual
Payroll, 420000, 431000
Software, 60000, 78000
Travel, 25000, 14000
Marketing, 80000, 84000
Facilities, 45000, 45000
```

### Check the answer

| Line | Budget | Actual | Variance | Percent |
|---|---:|---:|---:|---:|
| Payroll | 420,000 | 431,000 | 11,000 | 2.6% |
| Software | 60,000 | 78,000 | 18,000 | 30.0% |
| Travel | 25,000 | 14,000 | -11,000 | -44.0% |
| Marketing | 80,000 | 84,000 | 4,000 | 5.0% |
| Facilities | 45,000 | 45,000 | 0 | 0.0% |
| **Total** | **630,000** | **652,000** | **22,000** | **3.5%** |

Look for two things:

- **Did it notice Travel?** Its 11,000 underspend hides a third of the overspend elsewhere. Without Travel, the other lines are 33,000 over budget.
- **Did it invent a cause?** The table does not say why Software went up. If the AI gave a reason, it guessed.

Use your spreadsheet for the sums. Use AI for the wording, the questions and a second look.

## More prompts to try

**Explain a formula**

```text
Explain this Excel formula in plain English, one part at a time. Then tell me
when it could give a wrong answer.
=IFERROR(XLOOKUP(A2,Rates!A:A,Rates!B:B),0)
```

*What to look for:* when there is no match, this formula returns 0. A missing rate then looks like a real zero.

**Rewrite for a busy reader**

```text
Rewrite this commentary for an executive who has one minute. Put the main point
first, then up to three supporting facts. Keep every number exactly as written.
[paste commentary you are allowed to share]
```

**Challenge my assumptions**

```text
Here are the assumptions in my forecast. For each one, tell me what would have to
be true, how I could test it, and what happens if it is wrong. Do not change
the numbers.
[paste assumptions]
```

## Good first uses

- Good fit: commentary drafts, formula help, questions for budget owners, policy summaries
- Take care: any calculation. Repeat it in your spreadsheet.
- Leave to people: approvals, sign off, payments and accounting judgements

[Back to start](../README.md)
