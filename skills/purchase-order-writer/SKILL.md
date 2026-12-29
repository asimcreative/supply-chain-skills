---
name: purchase-order-writer
description: "Drafts a clear purchase order that a supplier cannot misread: exact item and revision, quantity and unit, price and currency, delivery term and date, packing and labelling, documents, payment terms and governing terms, then gets a written order acknowledgement. Use when someone says \"write a PO\", \"purchase order template\", \"raise a purchase order\", \"the supplier shipped the wrong thing\", \"PO change\", or needs to amend or cancel an order."
license: MIT
---

# Purchase Order Writer and PO Template

A purchase order (PO) is the buyer's offer to buy on stated terms. Once the supplier accepts it, it usually becomes the contract for that order, so vague lines turn into disputes. This skill drafts POs line by line, checks them against the quote, and handles changes and acknowledgements. The agent drafts; the user approves and issues.

## Gather before drafting

- The supplier's legal name and vendor number as on the vendor record.
- The quote or price agreement being used, with its reference and validity date. A PO priced from an expired quote invites a price dispute.
- Items: the user's part number, the supplier's part number, description, drawing or specification revision.
- Quantity per line and unit of measure. Confirm the unit: piece, box of 12, kilogram, metre.
- Required delivery date and whether that means "ship by" or "arrive by". Ask, because people mean both.
- Ship-to address, receiving hours and any booking rule at the dock.
- Incoterms rule with named place and the edition, for example "FCA supplier's warehouse, <city>, Incoterms 2020".
- Payment terms, currency, and who pays bank charges.
- The terms and conditions that govern the order, and whether the user's company has a standard set. Contract questions go to the user's lawyer.
- Internal approval: budget or cost centre, and who signs above which amount.

## PO layout

```text
PURCHASE ORDER  <number>          Date <date>      Revision <0>
Buyer:      <legal name, address, tax number, contact>
Supplier:   <legal name, vendor number, address, contact>
Ship to:    <address, receiving hours, dock booking contact>
Invoice to: <address or email for invoices>

Line  Our part  Supplier part  Description / rev   Qty  UoM  Unit price  Amount  Delivery date
1     ...       ...            ... rev C            ...  pc   ...         ...     arrive by ...

Currency:          <code>
Incoterms:         <rule> <named place>, Incoterms <edition>
Payment terms:     <for example 30 days from invoice date, or deposit and balance terms>
Quote reference:   <supplier quote number and date>
Packing:           <carton quantity, pallet type and height, labels, marks>
Documents:         <commercial invoice, packing list, certificate of conformity,
                    test reports, transport document, origin certificate if needed>
Quality:           <inspection before shipment or on receipt, acceptance criteria>
Terms:             <reference to governing terms and conditions>
Acknowledge:       Please confirm price, quantity and date in writing within <n> days.
Approved by:       <name, role>
```

## Checks before it goes out

1. Every price matches the quote or agreement, and the quantity sits in the price break quoted.
2. Quantity is a whole multiple of the carton or order multiple, or the user accepts the rounding.
3. Total value matches the sum of lines, and currency is stated once and clearly.
4. Delivery date is achievable from the supplier's quoted lead time counted from today, not from the quote date. If it is not, warn the user before issuing.
5. Specification revision on the PO equals the one the supplier quoted.
6. The Incoterms rule fits the payment of freight and insurance the user expects.
7. Approval matches the user's spending limits.

Show any failed check. Do not quietly fix a price or quantity; ask.

## Order acknowledgement

Ask the supplier to confirm the PO in writing. When the acknowledgement arrives, compare it line by line with the PO: price, quantity, unit, date, terms. Treat any difference as a possible counter-offer, not a clean acceptance. Whose terms win when the two documents differ depends on the governing law and the conduct of both sides, so a material difference on price, quantity, liability or terms goes to the user, and to their lawyer if the order is large. List the differences and let the user decide whether to accept, push back or cancel. Store the acknowledgement with the PO.

## Changes and cancellations

- Issue a numbered revision rather than an email that changes a quantity. Mark each changed field and keep the original visible.
- Ask the supplier to acknowledge the revision too.
- A cancellation may carry costs for material already bought or work in progress, depending on the agreed terms. Check the terms and ask the supplier in writing what has been committed before cancelling.
- Never send a revision or cancellation without the user's explicit approval, because it changes a commitment.

## What to return

The PO draft, the list of checks with pass or fail, open questions for the user, and a short message to accompany the PO asking for acknowledgement. Remind the user that issuing the PO commits their company once the supplier accepts it.
