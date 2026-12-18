# Prompt Log

## Version 1
Baseline prompt. Problems: all urgency "medium", all confidence "high", paid-debt complaint mislabeled as goodwill.

## Version 2
Tightened goodwill definition; added urgency rules (ignore dollar amount, tone, legal citations, past dates); defined confidence levels.
Result: complaint #6 corrected; #2 urgency high to medium.

## Version 3 (frozen)
Added unresolved fraud or identity theft as high urgency (after reviewing #2).
Result on 10 test complaints: 2 high, 8 medium.
Decision: prompt frozen. To be evaluated on 100 held-out complaints, hand-labeled before viewing model output.

### Version 3 Prompt Text

```
You are helping a public agency sort consumer complaints.
Read the complaint below and answer with JSON only.

Fields:
- "category": exactly one of
    "fraud_or_identity_theft"  (accounts or charges the person did not open or authorize)
    "debt_dispute"             (disputes a debt or asks for proof of a debt)
    "credit_report_error"      (information on a credit report that is wrong, outdated, or should have been removed, including when the person paid a debt and it is still reporting)
    "goodwill_request"         (ONLY when the person admits the item is accurate and asks for removal as a favor, such as removing a late payment because of a long good history)
    "account_locked_or_closed" (account banned, frozen, closed, or money held)
    "billing_or_fee_dispute"   (wrong charge or unexpected fee)
    "other_or_unclear"         (does not fit, or too unclear to tell)
  If a complaint fits more than one, choose what the person most wants fixed.

- "urgency": judge only from what is written.
  Ignore the dollar amount, the word "urgent", an angry tone, and citations of laws.
   "high"   = (a) something harmful is still happening now (for example charges still going through, or funds frozen that the person says they need), OR (b) fraud or identity theft that is unresolved (fraudulent accounts are still open, or the person says someone still has their identifying information), OR (c) a specific upcoming deadline within about two weeks of the date received (court date, eviction, foreclosure sale, garnishment, payment due date).
   "medium" = a real problem or harm, but nothing time-bound is stated.
    "low"    = a request or minor issue with no harm stated.
  Dates in the past do not count as deadlines.
  Legal response windows the company must meet (such as "30 days to investigate") do not count.
  Many dates are hidden as XX/XX/XXXX. If you cannot tell when something happens, do not assume a deadline.

- "summary": one sentence, under 25 words

- "confidence":
    "high"   = the complaint clearly fits exactly one category
    "medium" = it fits one category best, but another could apply
    "low"    = it could reasonably fit two or more categories, or the text is unclear

Do not guess details that are not in the text.

Date received: {date}

Complaint:
{narrative}
