# Risks and Governance Assessment

This is a small test project on public data, not a production system. The page lists what I observed, what could go wrong if an agency used a tool like this, and what safeguards I would recommend.

## Risks and safeguards

| Risk | What I observed | Recommended safeguard |
|---|---|---|
| **Urgent cases misrouted** | The model missed 4 of my 26 high urgency complaints (rated medium) and never rated one low. One miss was a clear model error: a letter alleging more than 1,000 collection calls, with the harm still happening. | Never let AI urgency lower a complaint's priority on its own. Have a person review every high urgency item and every item below high confidence. |
| **Too many high ratings erode trust** | The model rated 36 complaints high against my 26, and 22 of its highs matched mine. I set the rules to favor catching urgent cases. | Track how often high ratings are confirmed. If staff stop trusting "high," retune the rules. |
| **Unclear definitions** | 3 of the 4 missed highs came from gaps between my labels and the written prompt, for example whether a denied fraud claim counts as "unresolved." Even as a human labeler, I found urgency hard to judge, and small wording differences moved complaints between categories. | Write definitions and tiebreaker rules into the prompt, and retest on fresh complaints after every change. |
| **Confidence helps but is not enough** | High confidence answers matched my labels 84% of the time, and medium confidence answers 37%. The 20 complaints below high confidence held half of the category disagreements, but three of the four missed highs were rated high confidence. | Send anything below high confidence to a person, and audit a random sample of high confidence answers. |
| **Long complaints are cut off** | The model reads only the first 1,500 characters. In the one missed case I checked against the full text, the cutoff was not the cause, but a key detail late in a long complaint could be missed. | Read the full text, or flag complaints over the limit for review. |
| **Privacy and data handling** | I used only public, redacted CFPB data. Redaction is imperfect, and company names remain. Free tier terms may allow a provider to use inputs to improve its products, which was acceptable only because the data was public. | Never send complaints that are not public to a free tier service. A real deployment needs an approved platform with contractual data terms and a privacy review. |
| **Service reliability** | Some requests failed with temporary server errors (4 of 100 in one run, 8 in a rerun), and one response came back in an unexpected format. All recovered on retry. | Build in retries and logging, and send failures to a manual queue. |
| **Results vary between runs** | Two runs of the same prompt on the same 100 complaints scored 76% and 76%, then 74% and 75%, and the set of missed high urgency complaints changed. | Treat a single run as approximate. Retest whenever the prompt or model changes. |
| **Gaps in the categories** | The model used "other or unclear" only twice, against my 7. Complaints that fit no category were pushed into the nearest one, and complaints about poor service or no response have no home. One summary also read more into a vague complaint than the text supported. | Add a category for poor service or no response, and an option for complaints outside the agency's scope. Keep a person involved for vague complaints. |

## Where a person must decide

- Any high urgency complaint, and any complaint below high confidence
- Complaints involving vulnerable people, legal disputes, or possible harm
- Decisions to close, deny, or lower the priority of a complaint
- Complaints that appear to be outside the agency's scope

## What the AI can reasonably do

Suggest a category, write a one sentence summary, and help order a review queue, with every suggestion visible to staff and open to override.

## Not tested

I did not test whether accuracy differs by writing style, language ability, or complaint length, so I cannot say whether the tool treats groups of people differently. That would be required before any real use. I also did not test security controls or deliberately misleading inputs.

## Limits of this assessment

One labeler, 100 test complaints, one model, one data export, and a balanced sample that does not match real complaint volumes. The findings are in `findings.md`.
