---
name: supplier-performance-review
description: Measures how a supplier is really performing with on-time in-full delivery, quality defect rates, lead time, responsiveness and cost, using definitions agreed in advance, then prepares a fair review meeting with the supplier and a corrective action plan with owners and dates. Use when someone asks "how is our supplier doing", "OTIF calculation", "supplier KPI report", "quarterly business review with supplier", "supplier scorecard for performance", or wants evidence before raising problems with a supplier.
license: MIT
---

# Supplier Performance Review: OTIF, PPM and KPIs

Complaints about a supplier are often based on the last bad week. A review based on agreed measures over a full period is fairer to the supplier and more useful to the buyer, because it shows whether a problem is a pattern and where it starts. This skill sets the measures, computes them from records, and prepares a review the supplier can act on.

## Agree the definitions first

Measures fail when the buyer and the supplier count differently. Write these down and, ideally, share them with the supplier before the period starts:

- **On time:** against which date (requested or confirmed), measured at which point (shipped or received), and with what window, for example up to two days early and zero days late.
- **In full:** the whole line quantity, or within a stated tolerance.
- **Unit of count:** PO lines, orders or units. Lines are common because they weight each requested item equally.
- **Defect:** what counts, found where (receiving, production, customer), and whether a defect caused by the buyer's own handling is excluded.
- **Period:** month or quarter, and how late deliveries at the period edge are handled.

## Core measures

```text
on time rate      = lines delivered on time / lines due in the period
in full rate      = lines delivered in full / lines due
OTIF              = lines both on time and in full / lines due
defect rate (PPM) = defective units / units received x 1,000,000
lead time         = average and spread of PO-to-receipt days (lead-time-tracker skill)
response time     = average days to answer quotes, issues and corrective actions
```

OTIF is not on time rate times in full rate. Count lines that pass both tests.

Hypothetical quarter: 40 lines due. 34 arrived on time, 37 arrived in full, 32 were both. On time 85%, in full 92.5%, OTIF 80%. Of 5,000 units received, 15 failed inspection: 15 / 5,000 x 1,000,000 = 3,000 PPM.

Add cost measures only where they are fair to judge the supplier on: price changes against agreement, invoice errors, cost of defects and expediting the buyer paid.

## Read the numbers

- **Trend over time** matters more than one period. Show at least the last four periods if records exist.
- **Small counts.** With few lines, one late delivery moves the rate a lot. Show the counts next to percentages.
- **Root cause split.** Separate lateness the supplier caused from lateness caused by the buyer: late PO, changed specification, late deposit payment, or a forwarder the buyer chose. Reviewing the supplier for the buyer's own delays damages trust and hides the real fix.
- **Compare with the agreement.** If the supply terms or quality agreement set targets, report against them. If not, report the facts and let the user set targets with the supplier.

## Prepare the review meeting

A short, structured meeting works better than a long complaint. Suggested agenda:

1. Purpose and the measures used (5 minutes).
2. Results for the period and trend, shared beforehand so there are no surprises.
3. Top two or three issues, each with examples: PO numbers, dates, photos.
4. Supplier's view: their causes and what they need from the buyer.
5. Agreed actions with owner and date.
6. Forecast and upcoming changes the supplier should plan for.
7. What went well. Suppliers improve faster when good work is named too.

## Corrective action

For each issue, ask the supplier for a written corrective action: what happened, the root cause (not just "operator error"), the immediate containment, the permanent fix, and how they will show it worked. Many industries use a structured format such as an 8D report; use whatever the user's company prefers.

Track actions in a simple log:

| Issue | Root cause | Action | Owner | Due | Evidence of fix | Status |
| --- | --- | --- | --- | --- | --- | --- |

Close an action only when the data shows the fix held, for example two periods without a repeat.

## Deliverables

The measures table with counts and trend, the split of causes, the meeting agenda and pre-read, draft corrective action requests and the action log. Sending the pre-read or requests to the supplier is the user's call; the agent prepares them and waits for approval. If performance points toward changing supplier, hand over to the supplier-risk-review and supplier-sourcing-shortlist skills rather than recommending a switch on one report.
