---
name: rfq-quote-comparison
description: Writes a request for quotation that makes suppliers price the same thing on the same terms, then normalises the replies into a like-for-like table of delivered cost per unit, payment terms, lead time and exceptions. Use when someone says "write an RFQ", "compare these quotes", "which quote is cheapest", "supplier quotes are all different", or has three PDFs with different units, currencies and Incoterms.
license: MIT
---

# RFQ Template and Supplier Quote Comparison

Three quotes rarely price the same thing. One is per piece ex works, one is per carton delivered, one leaves out tooling and quotes in another currency. Comparing the headline numbers picks the wrong supplier. This skill fixes the problem at both ends: a request for quotation (RFQ) that forces a common format, and a comparison method that converts whatever comes back into one basis.

## Before writing the RFQ

Collect from the user:

- The specification or drawing, with its revision number. Every supplier must quote the same revision.
- Quantities to price. Ask for two or three breaks, for example the first order, a typical order and the yearly volume, so price steps become visible.
- The delivery term you want quoted. Pick one Incoterms rule and one named place for all suppliers (see the incoterms-selection skill), or ask for two fixed ones, such as FOB at the port of loading and DAP at the user's warehouse.
- Currency for the quote, and how long the price must stay valid.
- Packaging and labelling needs, inspection plan, and documents needed for import.
- Deadline for replies and the person who answers questions. All questions and answers should go to every supplier, so nobody gains from asking.

## RFQ structure

```text
1. About us and the purpose of this request (two lines)
2. Item list: part number, description, drawing revision, unit of measure
3. Quantities to price: break 1, break 2, break 3
4. Commercial basis: Incoterms rule and named place, currency, validity
5. Price form: unit price per break, one-time costs (tooling, moulds, setup,
   samples), packaging cost if separate, and any surcharges
6. Lead time: samples, first order, repeat orders, counted from PO or deposit
7. Payment terms proposed
8. Minimum order quantity and order multiples (carton or pallet quantity)
9. Quality: inspection, defect handling, warranty
10. Exceptions: anything in the request the supplier cannot meet, listed
11. Reply format and deadline; contact for questions
```

Attach a reply sheet with fixed columns so every answer lands in the same place. The exceptions line matters most: a supplier who lists no exceptions and later says "price excludes packaging" has broken their own quote.

The agent prepares the RFQ and the reply sheet. Sending it to suppliers is the user's decision; confirm recipients and wording first.

## Normalising the replies

Put every quote through the same steps, and keep the working visible.

1. **Same unit.** Convert per carton, per kilo or per thousand into per unit. Write the conversion.
2. **Same currency.** Convert at one rate, on one date, from one source the user picks. State it. If the supplier will invoice in their currency, note the exchange risk separately.
3. **Same delivery point.** Add the cost to bring an ex works or FOB price up to the user's chosen point: inland transport, export clearance, freight, insurance. Use real freight quotes where possible; label estimates as estimates.
4. **One-time costs.** Spread tooling and setup over the volume the user expects to buy in the period they choose, often a year. Show both the unit price without it and the unit price with it, and note who owns the tooling.
5. **Payment terms.** A large deposit ties up cash. Note it as a separate line rather than folding a guessed interest rate into price, unless the user gives one.
6. **Lead time.** Put it in days from the same starting event.
7. **Exceptions and gaps.** List what each quote leaves out. Anything missing gets a question back to the supplier, not an assumption.

## Comparison table

| Line | Supplier A | Supplier B | Supplier C |
| --- | --- | --- | --- |
| Quoted price and basis | | | |
| Unit price, common currency | | | |
| Cost to user's delivery point, per unit | | | |
| One-time costs, per unit at expected volume | | | |
| Comparable cost per unit | | | |
| MOQ and order multiple | | | |
| Lead time, first and repeat (days) | | | |
| Payment terms | | | |
| Exceptions and open questions | | | |

Hypothetical example: A quotes 2.10 per unit FOB, tooling 3,000. B quotes 2.45 per unit DAP to the user's warehouse, no tooling. Say freight and local costs from FOB to the warehouse are about 0.25 per unit. At 10,000 units a year, A is 2.10 + 0.25 + 0.30 tooling = 2.65 in year one and 2.35 after; B is 2.45. Neither is cheaper in every year. Say that, rather than naming a winner on one number.

## Traps

- A price far below the others often means a misread specification. Ask the supplier to confirm the revision and the material before celebrating.
- Validity dates differ. A quote valid for seven days is not the same offer as one valid for ninety.
- Tiered prices can hide a jump: check that the user's real order size falls in the break they think it does.
- Do not share one supplier's price with another without the user's agreement. Many buyers have a policy on this, and it can damage trust.

## Output

Return the RFQ text and reply sheet, or, for comparison work, the filled table, the steps used for each conversion, the open questions per supplier and a short note on trade-offs. The pick belongs to the user, usually after the supplier-selection-scorecard step.
