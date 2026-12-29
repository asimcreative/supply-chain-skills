---
name: supplier-selection-scorecard
description: Builds a weighted scorecard to choose between shortlisted suppliers on total cost, quality, delivery, capacity, risk and working relationship, with scoring rules written before anyone looks at the scores. Use when someone asks "which supplier should we pick", "supplier evaluation matrix", "weighted scoring for vendors", "how do I justify choosing this supplier", or must defend a sourcing decision to a manager or auditor.
license: MIT
---

# Supplier Selection Scorecard: Weighted Evaluation Matrix

A scorecard is useful only if the weights and the meaning of each score are fixed before the numbers come in. Otherwise it becomes a way to dress up a choice already made. This skill helps the user agree on criteria, write anchored scoring rules, gather evidence, score, and test whether the result holds when the weights move.

## Ask first

- Which suppliers are in the final round, and what evidence exists for each: quotes, samples, audit notes, references, trial orders.
- What this purchase is: a low-value commodity, a part that stops the line if late, or a branded product where quality is the brand. The answer changes the weights.
- Who will sign off, and what they care about most.
- Any rule that overrides the score: approved vendor list, a customer's mandated source, a policy on single sourcing, or legal limits on dealing with some countries or parties. Tell the user to check sanctions and export rules with official sources; they change.

## Criteria and weights

Start from this list and cut or add with the user. Six to eight criteria is plenty.

| Criterion | What it covers | Typical evidence |
| --- | --- | --- |
| Total cost | Comparable delivered cost per unit, one-time costs, payment terms | Normalised quote table |
| Quality | Sample results, process control, certificates, defect handling | Sample report, audit notes |
| Delivery | Lead time, reliability, flexibility on changes | Quotes, references, trial order |
| Capacity | Room to grow with the user's volume | Stated capacity, site visit |
| Risk | Financial health, location, single site, dependence on one customer | Public records, questionnaire |
| Communication | Speed and clarity of answers, language, time zone | RFQ process record |
| Commercial terms | MOQ, warranty, liability, tooling ownership | Draft agreement |
| Compliance | Required certificates, labour and environmental standards the user commits to | Certificates, declarations |

Weights must add up to 100. A part that stops production if late might put delivery at 25 and cost at 20. A commodity bought on price might reverse that. Write down why each weight was chosen.

## Anchored scores

Use a 1 to 5 scale and describe what each point means for each criterion before scoring. Example for delivery:

```text
5  Quoted lead time meets need with margin; references confirm on-time record;
   accepts schedule changes within agreed window
4  Meets need; references positive; some limits on changes
3  Meets need with no margin; no evidence of record either way
2  Lead time longer than need, or one reference reports late deliveries
1  Cannot meet the need, or repeated late deliveries reported
```

Without anchors, two people give the same supplier a 2 and a 4. With anchors, they argue about evidence, which is the useful argument.

## Scoring

1. Each scorer marks each supplier alone, with one line of evidence per score. A score with no evidence is marked as such.
2. Compare scores. Where scorers differ by two or more points, discuss the evidence, then agree.
3. Weighted score = sum of (weight x score). Maximum is 500 with weights summing to 100.
4. Apply knock-outs separately: a supplier who fails a must-have (missing certificate, unacceptable risk) is out whatever the total.

Hypothetical result:

| Criterion | Weight | A | B | C |
| --- | --- | --- | --- | --- |
| Total cost | 30 | 4 | 3 | 5 |
| Quality | 25 | 4 | 5 | 2 |
| Delivery | 20 | 3 | 4 | 3 |
| Risk | 15 | 3 | 4 | 2 |
| Communication | 10 | 4 | 4 | 3 |
| Weighted | 100 | 365 | 395 | 320 |

B leads, but only by 30 points over A. C has the best price yet loses on quality and risk.

## Test the result

- **Sensitivity.** Move each large weight up and down by 5 to 10 points and recompute. If the winner changes with a small shift, the choice is close; say so plainly and name what would decide it, such as a trial order.
- **Gaps.** If the winner's lead is built on scores marked "no evidence", the scorecard is not finished.
- **Cost check.** Show the cost gap in money per year at expected volume next to the score gap. A decision maker should see that "15 points better on quality" costs, say, 4,000 a year.
- **Second source.** Ask whether the runner-up should be kept warm as a backup.

## Deliverable

A one-page decision note: purpose, criteria and weights with reasons, the anchored scale, the score table with evidence, knock-out results, the sensitivity result and a recommendation phrased as "the scorecard favours B because ..., the main risk is ...". The user makes and owns the decision; the agent does not contact suppliers to award or reject without the user's go-ahead.
