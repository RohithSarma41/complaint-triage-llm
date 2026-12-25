Problems:
- Confidence was "high" on all 10, so it gave no warning.
- Urgency was almost all "medium."
- A complaint about a paid debt that was still reporting was labeled `goodwill_request`.

## Version 2

Changes:
- Tightened the goodwill definition: only when the person admits the item is accurate and asks for removal as a favor.
- Added urgency rules: ignore the dollar amount, the word "urgent," an angry tone, and citations of laws.
- Past dates do not count as deadlines, and legal response windows the company must meet do not count.
- Redacted dates (XX/XX/XXXX) are not to be treated as deadlines.
- Added the complaint's date received to the prompt.
- Defined the three confidence levels.

Result on the same 10 complaints: the paid debt complaint moved from `goodwill_request` to `credit_report_error`, and one identity theft complaint dropped from high to medium urgency.

## Version 3 (frozen)

Change: added unresolved fraud or identity theft as a high urgency trigger, after reviewing a complaint where fraudulent accounts remained open but Version 2 rated it medium.

Result on the same 10 complaints: 2 high and 8 medium.

Decision: the prompt was frozen at this point and not edited again. It was evaluated on 100 complaints that I labeled by hand before viewing any model output.

## Design decision

Unresolved fraud and identity theft are rated high urgency even without a deadline. This favors catching active cases over reducing false alarms, because a missed case costs more than an extra review. The cost is that the model flags more complaints as high than I do (see results).

## Evaluation run (Version 3, frozen)

- Model: `gemini-3.5-flash-lite`, temperature 0. The larger `gemini-3.5-flash` model timed out (504 errors) on the free tier, so I switched.
- Each narrative is cut to its first 1,500 characters before it is sent.
- Test set: 100 complaints, balanced across products, labeled by hand before viewing model output.
- Parsing fix: in the first full run, one response came back as a list instead of a single record, which stopped the loop at 80 of 100. I added handling for this and resumed from saved partial results. The prompt text did not change.
- Reliability: in the first full run, 4 of 100 requests failed with 503 UNAVAILABLE (model under high demand) and all succeeded on retry. I later reran all 100 from scratch after losing my session. In that run, 8 requests failed at first and all succeeded on retry. I did not record the error messages for those 8.
- The final run is the second one, with 100 scored and 0 errors.

## Results (Version 3, 100 complaints, final run)

Category agreement: 74%. Urgency agreement: 75%. Both correct: 62%. (n = 100, one labeler, roughly plus or minus 8 points.)

Run to run variation: the earlier full run of the same frozen prompt on the same complaints scored 76% and 76%. Single run accuracy is approximate.

Urgency: the model caught 22 of my 26 high labels (85%) and rated 14 other complaints high, so 22 of its 36 highs matched mine. It never rated one of my highs as low (4 were rated medium). It used low only 2 times against my 8.

Category: fraud was assigned more often than I assigned it (31 against 25), mostly for credit report errors, billing disputes, and "other." "Other or unclear" matched 0 of my 7.

Confidence: high confidence answers agreed with my category labels 84% of the time (80 complaints), medium 37% (19), and low 0% (1). The 20 complaints below high confidence held 13 of the 26 category disagreements.

The goodwill category was not used by me or the model in this set, so it was not evaluated.

Details are in `findings.md`.

## Rules I applied while labeling that are not in the prompt

These tiebreakers came up during hand labeling, after the prompt was frozen. Several explain disagreements with the model.

- A letter aimed at a credit bureau about what is on the report is a credit report error. A letter aimed at a collector or creditor about whether a debt is owed is a debt dispute.
- Unauthorized inquiries with an identity theft claim are fraud. Unauthorized inquiries with nothing more are a credit report error.
- If the person says they never opened the account, it is fraud even when they also ask for debt validation.
- When a bank takes money back through its own process (a reversal or an offset), it is a billing dispute, not fraud.
- Money that is held or stuck is "account locked or closed." A wrong amount credited or charged is a billing dispute.
- A stated bill with a redacted due date: I labeled it high, but the prompt says not to assume a deadline.

## Version 3 prompt text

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
```
