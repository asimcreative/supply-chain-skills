---
name: supplier-risk-review
description: "Runs a supplier risk assessment for key purchased items, covering single sources, location and route, supplier financial health, capacity, compliance and sanctions exposure, quality and sub-suppliers, scores each risk by likelihood and impact in a risk register, and sets mitigations such as second sources, buffer stock and contract terms. Use when someone asks \"what if our supplier fails\", \"supply chain risk assessment\", \"single source risk\", \"should we dual source\", \"supplier risk register template\", \"business continuity for suppliers\", or wants to rank supply risks."
license: MIT
---

# Supplier Risk Assessment and Risk Register

Most businesses learn which supplier matters most on the day it stops shipping. A risk review done in a calm week finds the items that would hurt, the reasons they might stop and the cheapest way to soften the blow. This skill keeps the review proportionate: deep on the few items that matter, light on the rest.

## Scope it

Ask the user:

- Which items or suppliers to review. If unsure, start with a list of purchased items with yearly spend, and ask which items would stop sales or production if missing.
- For each key item: how many approved suppliers, how long it would take to qualify a new one, and how many weeks of stock are on hand and in transit.
- Any customer, regulator or insurer requirements for supplier risk work.

A quick way to rank items: place them on two scales, impact if supply stops (low, medium, high) and difficulty of switching (easy, slow, very slow). Items that are high on both get the full review.

## Risk areas to check

| Area | Questions | Sources the user can check |
| --- | --- | --- |
| Single source | Is this the only approved supplier? Is the supplier itself relying on one site or one material source? | Approved vendor list, supplier questionnaire |
| Location and route | Is the site exposed to floods, storms, quakes or unrest? Does all freight go through one port or lane? | Public hazard maps, forwarder input |
| Financial health | Late deliveries, requests for early payment, staff leaving, filed accounts showing losses | Public company filings where available, credit reports |
| Capacity | Is the user's volume a large share of their output, or a tiny one they may drop? | Supplier visit, questionnaire |
| Quality | Defect trend, recurring corrective actions | Supplier performance data |
| Compliance | Sanctions, export controls, forced labour and due diligence laws, product regulations | Official government lists and guidance |
| Sub-suppliers | Do they rely on a single source for a key material or component? | Supplier disclosure, bill of materials |
| Currency and price | Large exposure to one currency or a volatile raw material | Quote history, contract terms |
| Information security | Do they hold the user's drawings, customer data or system access? | Questionnaire, contract terms |

On compliance: sanctions lists and due diligence laws change and differ by country. Tell the user to screen suppliers against the official lists of the countries that apply to them and to take legal advice where exposure exists. The agent does not declare a supplier compliant.

## Score and record

Use a simple 1 to 5 scale for likelihood and for impact, with written meanings, and multiply them. Agree the scale with the user so it means the same thing next year.

```text
Risk register row
Item / supplier:     <part number, supplier>
Risk:                <what could happen, in one sentence>
Cause:               <why it could happen>
Likelihood (1-5):    <score and reason>
Impact (1-5):        <score and reason, for example weeks of lost sales>
Score:               <likelihood x impact>
Current controls:    <what already reduces it>
Action:              <mitigation>
Owner, due date:     <name, date>
Review date:         <date>
```

Hypothetical: a moulded part from one supplier with one site, eight weeks of stock and a new tool taking an estimated sixteen weeks to make elsewhere. Likelihood of a long stop 2, impact 5, score 10. The gap between eight weeks of cover and sixteen weeks to recover is the number to show the user.

## Mitigation options

Match the response to the score and the cost. Typical options:

- **Second source.** Qualify another supplier for part of the volume. Costs time, samples and possibly a second tool; protects against the largest risks.
- **Buffer stock.** Hold extra weeks of stock for high-impact items. Costs cash and space; buys time to react.
- **Supplier-held stock or capacity reservation.** Agreed in the contract.
- **Tooling ownership and access.** Make sure the user owns tooling they paid for and can move it, in writing.
- **Alternative routes and forwarders.** Know a backup before it is needed.
- **Design change.** Use a standard part available from several makers.
- **Monitoring.** Watch lead time drift, missed confirmations and payment requests; early signs often show months ahead.
- **Accept.** For low scores, record that the risk is accepted, and by whom.

Show cost and benefit side by side, using the user's figures. For example: holding four more weeks of stock costs the holding cost on that stock; a stop costs the margin of the sales lost. Let the user decide.

## Outputs

A ranked risk register for the reviewed items, the top five risks in plain words, the recommended mitigations with rough cost and owner, and a review date, often every six or twelve months, or sooner after any supplier warning sign. Sending questionnaires or raising concerns with suppliers is a business decision; draft them, and send only when the user says so.
