---
name: supplier-onboarding-checklist
description: "Takes a chosen supplier from \"approved in principle\" to \"ready to receive a purchase order\": legal entity and tax details, bank details verified by a call-back, certificates, a quality agreement, contacts, and a clean vendor master record. Use when someone says \"set up a new vendor\", \"onboard this supplier\", \"vendor master data\", \"what documents do I need from a supplier\", or a supplier asks to be paid into a new bank account."
license: MIT
---

# Supplier Onboarding Checklist and Vendor Setup

Onboarding is where payment fraud and years of messy data begin. A supplier set up with an unverified bank account, the wrong legal name or no agreed quality terms will cost far more later than the hour it takes to do this properly. This skill gives the order of work, the documents to collect, and the controls that protect the user's money.

## Find out first

- The supplier's legal name and country, and whether the user's company has a vendor policy, form or system with required fields.
- Who in the user's team approves a new vendor and who may enter bank details. Ideally they are different people.
- What will be bought, rough yearly value, and whether the supplier will be the only source.
- Whether a written supply agreement is planned or the user will rely on purchase order terms. Point them to a lawyer for anything beyond standard terms.

## Documents and data to collect

Use the [onboarding checklist](checklist.md) as the working list. The core items are:

1. **Legal identity.** Registered name exactly as on the company register, registration number, registered address, and trading name if different. Check the register entry yourself where it is public.
2. **Tax details.** The tax or VAT number that appears on invoices. Formats and validation services differ by country; tell the user to check with the official tax authority's lookup where one exists.
3. **Bank details.** On the supplier's letterhead or a bank confirmation, in the legal entity's name. A bank account in a different name from the supplier is a stop sign until explained in writing and approved.
4. **Contacts.** Sales, order desk, quality, accounts receivable, and an escalation contact, each with a phone number.
5. **Certificates.** The ones the scorecard required, with issuer, number and expiry date. Record the expiry date so renewal can be chased.
6. **Quality terms.** Specification revision, acceptance criteria, inspection method, how defects are reported and settled, and who pays for returns.
7. **Commercial terms.** Payment terms, Incoterms rule and place, currency, price validity, and the terms and conditions that will govern orders.
8. **Compliance declarations** the user's company requires, for example on restricted substances, conflict minerals or a supplier code of conduct.

## The bank detail control

This control prevents a common and costly fraud: a fake email, often from a compromised mailbox, asking to pay into a new account.

- Never accept bank details or changes by email alone, even from a known address.
- Call the supplier on a phone number already on file or taken from an independent source, not one given in the email or letter. Ask them to confirm the account details read back to them.
- Record who called, who answered, the date and the result.
- A second person approves the entry in the vendor record.
- If any step fails, do not pay. Tell the user to alert their bank and finance lead.

The agent must not change bank details, create the vendor record or release a payment. It prepares the record and the checklist for a person to approve and enter.

## Vendor master record

Clean data saves hours in matching and reporting. Agree a format with the user and apply it:

- One record per legal entity. Search for duplicates by name, tax number and bank account before creating a new one; duplicates allow double payments.
- Legal name in the name field, trading name in its own field.
- Payment terms, currency and Incoterms as coded values, not free text.
- Status: pending, active, blocked. A new vendor stays pending until all mandatory items are in.
- Review date, often yearly, to refresh certificates and contacts.

## First order safeguards

Suggest, and let the user decide:

- A smaller first order or a pilot lot, with inspection before shipment or on arrival.
- Payment terms that do not put the full order value at risk before goods ship, where the supplier accepts it.
- A sample retained and signed by both sides as the reference for quality disputes.

## Handover

Give the user a completed checklist with each item marked received, verified, or missing; the draft vendor record; the call-back log template; and a list of open items with the person to chase. State clearly which items still block the first purchase order.
