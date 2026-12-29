---
name: open-po-expediting
description: Runs a weekly review of open purchase orders, flags orders that are unconfirmed, late or at risk, ranks them by the damage a delay would cause, and drafts short, firm follow-up messages and escalations to suppliers for the user to send. Use when someone says "chase the supplier", "my order is late", "open PO report", "expedite this order", "follow up on delivery date", or wants a list of overdue purchase orders with next actions.
license: MIT
---

# Open PO Expediting and Late Order Follow-Up

Expediting is cheapest before an order is late. A buyer who confirms dates early, checks progress at fixed points and escalates with facts gets more on-time deliveries than one who sends angry emails after the date has passed. This skill turns an open PO list into a ranked action list and drafts the messages. The user sends them.

## What to ask for

- An export of open POs: PO number, line, item, supplier, quantity ordered and received, PO date, requested date, supplier-confirmed date, last update and notes.
- Stock position and demand for the items, or at least which items are close to running out. Without that, every late order looks equally urgent.
- The user's contact rules: who may contact which supplier, preferred channel, tone, and how far to escalate before involving a manager.
- Any penalties or remedies agreed in the supply terms. Do not threaten what the contract does not provide.

## Sort the list

Put every open line in one of these groups:

1. **Unconfirmed.** No acknowledgement or confirmed date after the agreed number of days. These are the most common hidden risk.
2. **Confirmed late.** The supplier's date is after the requested date.
3. **Overdue.** The confirmed date has passed and nothing has arrived.
4. **At risk.** Due soon with no shipping notice or tracking yet, or a supplier has reported a problem.
5. **On track.** Confirmed, on time, and shipping signs where expected.

Then rank by impact, not by days late. A simple way:

```text
days of cover = (on hand + other incoming before the due date) / daily demand
gap           = confirmed or expected arrival date - date when stock runs out
```

A positive gap means stock runs out before the order lands. Rank by the gap and by what a stockout costs: a line stop, a customer penalty, lost sales or no real harm. Ask the user to mark items where a stockout is critical.

## Contact rhythm

For important orders, check at fixed points instead of waiting for the due date:

- On acknowledgement: price, quantity and date match the PO.
- Partway through production: materials in, production started.
- Before the ship date: goods ready, booking made, documents prepared.
- After shipping: tracking, transport document, expected arrival.

## Message drafts

Keep messages short, factual and easy to answer. Ask for a date and a reason, not an apology.

```text
Subject: PO <number> line <n>: please confirm delivery date

Hello <name>,

We have not yet received confirmation for PO <number>, line <n>,
<quantity> x <item>, requested for <date>.

Please reply by <date> with:
- the confirmed ship date and expected arrival date
- anything that could put that date at risk

Thank you,
<user>
```

For an overdue order:

```text
Subject: PO <number> overdue since <date>: recovery plan needed

Hello <name>,

PO <number>, line <n>, was confirmed for <date> and has not shipped.
We will run out of this item on about <date>.

Please send by <date>:
- a firm new ship date
- whether a part shipment of <quantity> can go earlier
- tracking details once shipped

If it helps, we can discuss faster freight; please tell us the options and costs.

Regards,
<user>
```

Escalation goes to the supplier's manager or account owner, with the history: dates promised, dates missed, the impact and the specific request. Stay factual. The agent drafts every message and shows it to the user; nothing goes to a supplier without the user's approval.

## Options when the date cannot be saved

Lay out the choices with their costs, using figures the user provides or quotes the user obtains:

- Part shipment of what is ready.
- Faster freight for some or all of the order, and who pays.
- Moving stock from another site, or borrowing from a customer order of lower priority.
- A substitute item, if quality and the customer allow.
- A second source for this order.
- Telling affected customers early, with a realistic date.

Decisions that spend money or change customer commitments belong to the user.

## Weekly report

Produce one table per group, ranked by impact, with: PO and line, item, supplier, requested date, confirmed date, days late or gap, last contact, next action and owner. Add a short summary at the top: how many lines are unconfirmed, late, overdue and at risk, and the three that matter most. Keep a contact log per PO so the history is visible the next time anyone picks it up.
