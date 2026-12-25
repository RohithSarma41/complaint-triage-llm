# Findings

Evaluation of the frozen Version 3 prompt on 100 complaints I labeled by hand. Model: `gemini-3.5-flash-lite`. See `README.md` for method and limitations.

## Summary

- The model agreed with my labels on 74% of categories and 75% of urgency ratings (62% on both).
- It caught 22 of my 26 high urgency complaints and never rated one of them low, but it flagged too many: 36 high ratings against my 26.
- Of the four high urgency complaints it missed, only one was a clear model error. Three came from gaps between how I labeled and what the prompt says.
- The model's own confidence was a useful warning: the 20 complaints below high confidence held 13 of the 26 category disagreements.
- Most disagreements point to definition problems I can fix in a Version 4, not to a limit of the model.

## 1. Overall results

| Measure | Result |
|---|---|
| Category agreement | 74% (74 of 100) |
| Urgency agreement | 75% (75 of 100) |
| Both correct | 62% |

An earlier full run of the same prompt on the same complaints scored 76% and 76%, so single run figures are approximate. With 100 complaints and one labeler, the margin is roughly plus or minus 8 points.

## 2. Urgency

| | AI high | AI medium | AI low |
|---|---|---|---|
| My high (26) | 22 | 4 | 0 |
| My medium (66) | 13 | 52 | 1 |
| My low (8) | 1 | 6 | 1 |

- **Urgent cases are rarely missed.** 22 of 26 (85%) were caught, and none was rated low.
- **Too many high ratings.** Of its 36 high ratings, 22 matched mine (61%). This follows a deliberate choice: unresolved fraud counts as high even without a deadline, because a missed active case costs more than an extra review.
- **It avoids "low."** It used low twice, and I used it 8 times.
- I did not review the 14 extra high ratings one by one. The pattern comes from the counts above.

## 3. The four high urgency complaints it missed

| ID | Summary | Verdict |
|---|---|---|
| 17454312 | Debt letter alleging more than 1,000 collection calls over months | **Model error.** The harm was still happening and was stated in the text. The model rated it medium even though its own summary mentioned "excessive calls." |
| 18355624 | Cash App fraud claim and appeal denied | **Rules don't settle it.** A single past charge, and the unresolved part is the denied claim. |
| 18361247 | Wells Fargo issued partial fraud credits, then closed the case | **Rules don't settle it.** Same question: does a refused reimbursement count as "unresolved fraud"? |
| 17108694 | ATM deposit shortfall, money meant for a bill with a redacted due date | **Definition gap.** The prompt says not to assume a deadline when dates are hidden, but I labeled it high anyway. |

- For 18355624, I checked the full text against the 1,500 characters the model saw. The deciding facts were already in the first 1,500, so the cutoff was not the cause.
- The one real miss was rated medium confidence. The other three were rated high confidence, so a confidence rule would not have caught them.

## 4. "Other or unclear"

I used this category 7 times. The model matched none of them and used it only twice overall. My reading of the seven:

- **2 where my label was probably wrong.** One Chime complaint described unauthorized transfers (fraud), and one asked a collector to prove it owned a debt (debt dispute).
- **3 with no fitting category.** The complaint is that the company ignored, stonewalled, or mistreated the person: a declined purchase the issuer would not explain, an unanswered brokerage transfer request, and a rude collector call. The model forced each into the nearest category.
- **2 vague or mixed.** One Cash App complaint had almost no specifics, and one merchant refund dispute fit billing only loosely.

The model rated four of these seven at medium confidence, which flagged the genuinely ambiguous cases. The three rated high were ones where it was right or defensible.

## 5. Confidence as a review signal

| Model confidence | Complaints | Category agreement |
|---|---|---|
| High | 80 | 84% |
| Medium | 19 | 37% |
| Low | 1 | 0% |

Sending the 20 complaints below high confidence to a person would review 20% of cases and cover half of the category disagreements. It would not catch confident answers that rest on a definition gap.

## 6. What I would change in Version 4

1. **Define "unresolved fraud" explicitly.** Decide whether a denied or partly refunded claim counts, and say so in the prompt.
2. **Say how to treat a stated bill with a redacted due date.**
3. **Add a category for poor service or no response.**
4. **Put the tiebreaker rules from labeling into the prompt:** credit bureau versus collector, unauthorized inquiries with and without an identity theft claim, and bank reversals versus fraud.
5. **Tell the model to weigh factual allegations, such as call counts, over legal boilerplate.**
6. **Test on fresh complaints,** not these 100, so the new result is a fair comparison.
7. **Handle long complaints.** Consider reading beyond the first 1,500 characters.

## 7. Caveats

One labeler, 100 complaints, one model, one export. The goodwill category never appeared. Several verdicts above are my judgment calls, and a different labeler might split them differently.
