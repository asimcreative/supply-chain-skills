---
name: lead-time-tracker
description: "Measures real supplier lead times from purchase order history, splits them into stages from order to stock on the shelf, works out the average lead time and its standard deviation, compares them with quoted lead times and finds the stage that causes delays. Use when someone asks \"what is our real lead time\", \"average lead time\", \"how long does this supplier actually take\", \"lead time variability\", \"supplier says 30 days but it takes longer\", or needs lead time figures for a reorder point or safety stock."
license: MIT
---

# Supplier Lead Time Tracker

The lead time on a quote is a promise made before the order exists. The lead time that matters for stock planning is the one the user actually experienced, from deciding to order to having goods that can be sold or used. This skill builds that number from records, shows how much it varies, and points to the stage where time is lost.

## Define the clock

Agree with the user where lead time starts and stops. For reorder planning, the clock that counts runs from the moment the need is spotted to the moment stock is available to pick. Break it into stages, because each has a different owner:

| Stage | Starts | Ends | Owner |
| --- | --- | --- | --- |
| Internal review | Stock hits reorder level | PO sent | Buyer |
| Order confirmation | PO sent | Supplier acknowledges | Supplier |
| Production or picking | Acknowledged (or deposit paid) | Ready to ship | Supplier |
| Origin handover | Ready | Departed origin | Supplier or forwarder |
| Main transit | Departed | Arrived at destination | Carrier |
| Clearance | Arrived | Released by customs | Broker |
| Final delivery | Released | Delivered to warehouse | Haulier |
| Receiving | Delivered | Checked and available | Warehouse |

Many teams record only PO date and receipt date. Start with what exists and add stage dates going forward.

## Gather the records

Ask for an export of past POs for the supplier or item: PO number, PO date, acknowledgement date, promised date, ship date, arrival date, receipt date, quantity ordered and received. Also ask for the quoted lead time and whether a deposit had to be paid before production started, since that moves the start of the supplier's clock.

Clean the data before measuring:

- Remove or label orders that were held on purpose, such as orders placed early for a planned shutdown.
- Split orders shipped in parts: measure each part, and note how often splits happen.
- Watch for days: use calendar days throughout, or working days throughout, never a mix. Planning usually needs calendar days.
- Keep outliers, but tag the cause. A port strike is real; it may happen again.

## Measure

For each order: lead time = receipt date minus PO date, and lead time per stage where dates exist. Then for the set:

- Count of orders. Fewer than about 10 gives only a rough idea; say so.
- Average (mean).
- Spread as standard deviation, and the longest seen.
- A high percentile, such as the 90th, if there are enough orders to read one.
- Share of orders that arrived after the promised date, and average days late.
- Trend: compare the latest orders with older ones.

Hypothetical example, eight orders from one supplier quoting 30 days. Lead times in days: 32, 35, 30, 41, 38, 33, 45, 36.

```text
mean               290 / 8 = 36.25 days
sample std dev     square root of (171.5 / 7) = about 4.95 days
longest            45 days
orders over quote  7 of 8
```

The planning lead time is about 36 days, not 30, and it moves by about 5 days either way on a typical order. With only eight orders the high end is uncertain; the 45-day order deserves a look at what happened.

## Find the cause

Compute averages per stage and see which one carries the gap between quote and reality. Common findings:

- **Internal review is slow.** Days pass between reaching the reorder level and sending the PO. Fix the process; that time counts in lead time too.
- **Production starts late** because the deposit is paid days after the PO. Change payment timing, or count lead time from payment.
- **Transit is fine but clearance varies.** Missing documents or a wrong tariff code hold goods. Work with the broker on a document checklist.
- **Receiving backlog.** Goods sit on the dock. A warehouse capacity issue, not a supplier issue.

## Use and share

Give the user: the per-order table, the summary figures, the stage averages, the main cause of delay and the figures to feed into the reorder-point-calculator skill (average lead time and its standard deviation). If the user wants to raise the gap with the supplier, draft a factual note with the order list and the request to discuss, and let the user decide whether and when to send it. Recompute every quarter or after any change of route, forwarder or supplier site.
