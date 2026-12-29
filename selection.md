# Selecting automation candidates

Score candidates over the same monthly period. Involve the process owner and
use observed data where available. Record assumptions and uncertainty.

## 1. Estimate net hours saved

```text
Gross hours saved per month =
  monthly runs x (manual minutes per run - automated human minutes per run) / 60
Net hours saved per month =
  gross hours saved per month - monthly support and maintenance hours
```

Include exception handling and human review in automated human minutes.
Include monitoring and recurring maintenance in support hours. Do not count
one-time implementation effort here; record it separately for payback.
If the estimate is negative, retain the negative value and score it as 1.

| Net hours saved per month | Savings score |
| --- | --- |
| Up to 4 | 1 |
| More than 4, up to 8 | 2 |
| More than 8 | 3 |

## 2. Score frequency

| Runs per month | Frequency score |
| --- | --- |
| 1 to 4 | 1 |
| 5 to 30 | 2 |
| More than 30 | 3 |

A run is one completed process instance, not an individual step. Candidates
with no recurring runs should not be scored until frequency is established.

## 3. Assess risk

Consider the consequences and likelihood of errors, access and data
sensitivity, process variability, reversibility, and the strength of
available controls. Rate residual risk after proposed controls, with the
process owner and relevant reviewers.

| Residual risk | Risk score | Example |
| --- | --- | --- |
| High | 1 | An error is hard to reverse or controls are unproven |
| Medium | 2 | Errors are detectable and recoverable with review |
| Low | 3 | Limited impact and reliable recovery are demonstrated |

High-risk candidates require explicit risk-owner approval and effective
controls before implementation, regardless of score. A score is not approval.
Reassess if assumptions or controls change.

## 4. Calculate priority

```text
Priority out of 100 =
  (savings score / 3 x 50)
  + (frequency score / 3 x 30)
  + (risk score / 3 x 20)
```

Round to one decimal place. Higher scores are reviewed first, subject to the
risk gate, capacity, and strategic importance. Frequency already contributes to
estimated hours saved, so weighting it separately deliberately favors frequent
work. Do not interpret the result as an objective financial return.

### Synthetic example

- 20 runs per month; manual work takes 45 minutes per run.
- Automated human work takes 15 minutes per run; support takes 2 hours monthly.
- Gross savings: `20 x (45 - 15) / 60 = 10` hours per month.
- Net savings: `10 - 2 = 8` hours per month; savings score 2.
- Frequency score 2; residual risk medium, risk score 2.
- Priority: `(2 / 3 x 50) + (2 / 3 x 30) + (2 / 3 x 20) = 66.7`.

Record the source and confidence for each input in the
[impact evaluation](impact-evaluation.md).
