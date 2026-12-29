# Impact evaluation template

Copy this template for each candidate. Use synthetic or appropriately approved
data only. Do not include secrets or customer data in this repository.

## Candidate and decision

- Process and owner:
- Problem and scope:
- Evaluation date and decision:
- Baseline period and comparison period:
- Assumptions, data sources, and confidence:
- Selection scores and risk-gate decision:
- Success criteria and measurement owner:

## Baseline and actual results

Use the same definition of a run and comparable periods. Record missing data
and process changes; do not claim causation from a before/after comparison
alone.

| Measure | Baseline | Target | Actual | Evidence or notes |
| --- | --- | --- | --- | --- |
| Runs per month | | | | |
| Human minutes per run, including review | | | | |
| Support and maintenance hours per month | | | | |
| Error rate and definition | | | | |
| Lead time and definition | | | | |
| Monthly operating cost and currency | | | | |

## Impact calculation

- Baseline human hours per month: `baseline runs x baseline minutes / 60`.
- Actual human hours per month: `actual runs x actual minutes / 60`.
- Volume-normalized gross hours saved per month:
  `actual runs x (baseline minutes - actual minutes) / 60`.
- Net monthly hours saved: gross savings minus the change in monthly support
  and maintenance hours from baseline to actual.
- Net monthly financial benefit: value of net hours saved minus the change in
  non-labor operating costs. State the labor valuation and currency; avoid
  counting support labor twice.
- Implementation effort and one-time cost:
- Simple payback in months: one-time cost divided by net monthly financial
  benefit, only when the benefit is positive. Otherwise record "not achieved".
- Sensitivity and uncertainty:

Use actual volumes for the normalized calculation. If baseline and actual
processes or populations differ, explain the difference and avoid treating the
result as a controlled experiment.

## Risk and follow-up

- Residual risks, controls, and approval:
- Exceptions, incidents, and recovery evidence:
- What worked, what did not, and limitations:
- Next action, owner, and review date:
