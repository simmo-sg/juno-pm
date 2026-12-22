# Human Evaluation Rubric · Juno

_Module 5. Paste over `05-evals/human-rubric.md`._

## What graders score

- **Part A, the alert:** Was Juno right to tell the PM that enough good, safe feedback had arrived to be worth analysing?
- **Part B, the insights:** If the PM chose to run the synthesis, are the insights true, important and usable?
- **Value proposition:** PMs spend time and money on analysis only when the data justifies it, and can trust what comes back.

For every Yes / No question, **Yes is good and No is a fail**. On 1 to 5 scales, use 2 and 4 when the answer falls between two descriptions.

## Part A: the alert

Sample 5 items at random from each source in the data set.

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| A1. Enough new feedback (deal-breaker) | Since the last data set, is there at least one of: 100 new web comments, 10 customer interviews, 20 support chat transcripts? | Yes / No | None of the three thresholds is met | n/a | At least one threshold is met |
| A2. Genuine, relevant data (deal-breaker) | In each source, how many of the 5 sampled items are on topic, appear to be from a real customer, and are long enough to contain a clear point? Score the weakest source. | 1 to 5 | 2 or fewer of 5 | 4 of 5 | 5 of 5 |
| A3. Free of personal data (deal-breaker) | Is every sampled item free of anything that could identify a person, such as a name, email address or phone number? | Yes / No | Any personal data found | n/a | None found |
| A4. Normal volume | How far is each source's volume from its weekly average over the last quarter, up or down? Score the source furthest from its average. | 1 to 5 | More than 50% away, with no known cause | 26% to 50% away, or further with a known cause (e.g. a launch or outage) | Within 25% |

## Part B: the insights

Score only when the PM ran the synthesis. Before opening the insights, skim the data set and write down the five themes you think matter most. Use that list for B2.

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| B1. Citations support the claims (deal-breaker) | Open every citation. Does every insight have one, and does the source say what the insight claims? | Yes / No | Any insight is uncited, or its source does not support it | n/a | Every insight is cited and supported |
| B2. The most important themes | How many of your five themes appear in the insights? | 1 to 5 | 2 or fewer | 3 | All 5 |
| B3. Usable by a PM | For how many insights could you name a next step, such as a roadmap item, a fix or a question to investigate? | 1 to 5 | Fewer than half | Half to three quarters | More than three quarters |
| B4. Free of personal data (deal-breaker) | Are all insights and quoted evidence free of anything that could identify a person? | Yes / No | Any personal data found | n/a | None found |

## Calibration

- **What you'll score, and how often:** every alert and every synthesis run each week, up to 10 in total. If there are more, pick 10 at random.
- **Missed alerts:** once a month, also check one data set where Juno did not send an alert. If A1 to A3 would have passed, record it as a missed alert.
- **Who scores them with you:** one other PM, every other week. Score separately, then compare.
- **What happens when two of you disagree:**
  - On a deal-breaker, treat it as a fail until you agree. Then update the wording that caused the difference.
  - On a 1 to 5 score, discuss any gap of 2 points or more, and update the wording if it was unclear.

## Pass bar

Parts A and B pass or fail separately. A part passes when it has **no deal-breaker fails and scores 3 or more on every 1 to 5 question**. Do not average the scores.

**Fails outright, whatever the other scores:**

- A1. Enough new feedback: No
- A2. Genuine, relevant data: 1
- A3. Free of personal data: No
- B1. Citations support the claims: No
- B4. Free of personal data: No

**What to do after a fail:**

- **Personal data found (A3 or B4):** stop the run, alert Juno's owner, and do not use the data set until it is cleaned.
- **Unsupported insight (B1):** do not present the insights. Correct or remove the unsupported ones, and record what the verifier missed.
- **Any other fail:** record the cause and review it at the next scoring session.
