---
name: goods-receipt-matching
description: Checks incoming deliveries against the purchase order and packing list, records shortages, overages and damage correctly, and runs a three-way match of PO, goods receipt and supplier invoice before payment, with clear rules for price and quantity differences. Use when someone asks "how do I receive goods", "three-way match", "invoice does not match the PO", "supplier short-shipped", "damaged on arrival", or needs a receiving checklist and a way to resolve invoice mismatches.
license: MIT
---

# Goods Receipt Checks and Three-Way Invoice Match

Paying for goods that never arrived, or arrived broken, usually comes down to two weak points: receiving that counts what the paperwork says instead of what is in the box, and invoices paid without being matched to what was ordered and received. This skill covers both. It is a process guide; the user's company policy and their accountant set the final rules.

## Before the truck arrives

- Have the PO, any revisions and the supplier's shipping notice to hand, but give the receiving team a copy without quantities if they can count blind. Blind counts catch more errors because people count instead of ticking.
- Know the inspection plan for the item: full check, sample check or document check only.
- Know what the carrier's delivery note says about how to record damage, and how long the user has to report hidden damage. Time limits differ by carrier, mode and country; tell the user to read the carrier's terms.

## At the dock

1. Check the outside before signing: number of packages against the transport document, visible damage, broken seals, wet cartons. Note every issue on the carrier's document before signing, in plain words, such as "2 of 12 cartons crushed, contents not yet checked". A clean signature makes later claims harder.
2. Photograph damage and seal numbers.
3. Unpack and count. Compare with the PO and the packing list: item, revision, quantity, unit, lot or batch, expiry date where it applies.
4. Inspect to the plan. Record results, including what was checked and who checked it.
5. Record the receipt in the stock system with the actual quantity received, not the quantity ordered. Put rejected or doubtful goods in a held location, separate from usable stock.

## Recording differences

| Finding | Record | Next step |
| --- | --- | --- |
| Short shipment | Receive actual quantity | Ask supplier if the rest is coming or should be cancelled |
| Over shipment | Receive up to the PO quantity unless the user accepts more | Ask the user whether to keep, return or hold |
| Wrong item or revision | Do not receive into usable stock | Hold, contact supplier with photos |
| Damage in transit | Receive, then move to held stock | Carrier claim, with notes and photos |
| Quality failure | Receive into held stock | Raise a nonconformance report with the supplier |

Many companies allow a small over or under tolerance on some goods sold by weight or length. Use the tolerance in the user's policy or PO terms, not one assumed.

## Three-way match

Before an invoice is approved for payment, compare three documents line by line:

```text
                 PO                 Goods receipt        Invoice
Item             what was ordered   what arrived         what is billed
Quantity         ordered            accepted             billed
Unit price       agreed             (n/a)                billed
Terms            payment, Incoterm  (n/a)                stated on invoice
```

Rules:

- Pay for no more than the quantity accepted, at no more than the PO price.
- If the invoice quantity is higher than the accepted quantity, hold the invoice or ask for a credit note.
- If the invoice price is higher than the PO, check for an approved price change or PO revision. If none, hold and ask the supplier.
- Charges not on the PO, such as freight or packing on a delivered term, need an explanation and approval.
- Check the invoice's legal name, tax number and bank details against the vendor record. A changed bank account on an invoice is a fraud warning; follow the call-back control from the supplier-onboarding-checklist skill before any payment.
- Watch for duplicates: same invoice number, or same amount and date from the same supplier.

Price tolerances are a policy choice. Some companies accept a tiny difference to avoid admin over rounding; ask the user what theirs is.

Hypothetical: PO for 500 units at 4.00. Receipt shows 480 accepted, 20 rejected for damage. Invoice bills 500 at 4.05. Match result: approve at most 480 x 4.00 = 1,920. Billed 2,025 less 1,920 leaves 105 to resolve: 81 for the 20 rejected units (20 x 4.05, needing a credit or replacement) and 24 for the price difference on the accepted units (480 x 0.05, needing a credit or an approved price change).

## Closing the loop

- Send the supplier one clear message per issue, with PO number, receipt date, photos and the specific request: credit, replacement, return authorisation. Draft it; the user approves and sends.
- Keep the receipt and match status on the PO until every line is closed.
- Track issues by supplier for the supplier-performance-review skill.

## Output

A receiving checklist for the dock, the difference record, the match result per invoice line (match, hold with reason, approve with tolerance), the queries to send and the amount safe to approve. The agent never approves or releases payments; it states what the documents support and leaves the decision to the person with authority.
