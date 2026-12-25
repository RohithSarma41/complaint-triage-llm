# Complaint Triage with an LLM

A small test of whether a large language model can help a public agency do the first sort of incoming written complaints, and a measurement of where it works and where it fails.

**Status:** Evaluation, findings, and risk assessment are complete. A dashboard and a Version 4 of the prompt are planned.

## The problem

Agencies receive large volumes of free text complaints. Staff read each one to decide what it is about and how urgent it is, which is slow and inconsistent. This project tests whether an LLM can do that first pass, and how far its output can be trusted.

## Data

- **Source:** CFPB Consumer Complaint Database Narratives Archive (public and redacted). Export used: November to December 2025. The newest exports contain almost no narrative text, so an older one was used.
- **Filters:** the complaint has a narrative and is at least 100 characters.
- **Sample:** 500 complaints, 100 from each of the 5 most common products, random seed 42. The sample is balanced by design, so category and product counts do not reflect real complaint volume.
- **Files:** `data/sample_500.csv`, `data/labeling_sheet.csv` (100 complaints I labeled by hand), and `data/results_100.csv` (my labels next to the model's answers).

## Method

1. Defined 7 routing categories and 3 urgency levels from reading real complaints (see `prompt_log.md`).
2. Wrote a prompt and refined it over 3 versions, logging what changed and why. Version 3 was then frozen.
3. Labeled 100 complaints by hand before viewing any model output.
4. Ran the frozen prompt on those 100 and compared the results to my labels.

**Model:** `gemini-3.5-flash-lite` (Gemini API free tier), temperature 0. The larger Flash model timed out on the free tier. Only the first 1,500 characters of each complaint are sent to the model.

**Categories:** fraud or identity theft, debt dispute, credit report error, goodwill request, account locked or closed, billing or fee dispute, other or unclear.

**Urgency:** high (harm still happening, unresolved fraud, or a deadline within about two weeks), medium (a real problem with nothing time bound), low (a request or minor issue with no harm stated).

## Results (100 complaints I labeled by hand)

| Measure | Result |
|---|---|
| Category agreement with my labels | 74% |
| Urgency agreement with my labels | 75% |
| Both correct | 62% |
| High urgency complaints caught | 22 of 26 (85%) |

- **Urgent cases were rarely missed, but too many were flagged.** The model never rated one of my high urgency complaints as low (the other 4 came back medium). It called 36 complaints high against my 26. This follows a deliberate choice to treat unresolved fraud as high urgency, because a missed active case costs more than an extra review.
- **It avoids "low."** It used low twice, and I used it 8 times.
- **Fraud is assigned too often.** The model chose it for 31 complaints against my 25, mostly credit report errors, billing disputes, and "other."
- **"Other or unclear" is the weakest category.** None of my 7 matched.
- **The model's own confidence is a useful warning.**

| Model confidence | Complaints | Category agreement |
|---|---|---|
| High | 80 | 84% |
| Medium | 19 | 37% |
| Low | 1 | 0% |

The 20 complaints below high confidence held 13 of the 26 category disagreements. Sending only those to a person would review 20% of complaints and cover half of the category mistakes.

## Reliability

- An earlier full run of the same frozen prompt on the same 100 complaints scored 76% and 76%. Treat any single run as approximate.
- Some requests failed with temporary server errors (503) and were retried until all 100 were scored.
- With 100 complaints and one labeler, results carry roughly plus or minus 8 points.

## Limitations

- One labeler. My labels are one reasonable reading of the rules, not ground truth.
- Small test set, one model, one data export, and a balanced sample that does not match real volumes.
- The goodwill category never appeared in the test set, so it is untested.
- Complaints are self reported and unverified, and some are outside the scope of a financial agency, such as a social media account.
- Part of the disagreement comes from definition gaps. Tiebreaker rules I used while labeling were not in the frozen prompt.

## Repository

| File | Contents |
|---|---|
| `findings.md` | Results, error analysis, and what I would change in Version 4 |
| `risks_and_governance.md` | Risks, safeguards, and where a person must decide |
| `prompt_log.md` | All 3 prompt versions, the freeze decision, and run notes |
| `complaint_triage.ipynb` | Sampling, classification, and scoring code |
| `data/` | Sample, hand labels, and results |

## Next steps

- Power BI dashboard (a three page wireframe is planned)
- Version 4 of the prompt, tested on fresh complaints
