---
name: incoterms-selection
description: Explains and helps choose the Incoterms rule for a purchase, showing who arranges and pays each leg, where risk passes from seller to buyer, who clears customs, and which rules fit container, air or road freight, with the named place written correctly. Use when someone asks "FOB or CIF", "what does EXW mean", "which Incoterm should I use", "who pays freight", "DDP vs DAP", or finds a supplier quote on an unfamiliar trade term.
license: MIT
---

# Incoterms Selection: FOB, CIF, FCA, DAP, DDP and EXW Explained

Incoterms rules are a set of three-letter trade terms published by the International Chamber of Commerce (ICC). Each one says where the seller delivers, where risk of loss passes to the buyer, who pays which transport costs and who handles export and import clearance. They do not decide when ownership passes, how or when payment is made, or what happens on breach; the sales contract must cover those. This skill helps the user read a quoted term and pick the one that fits.

The rules below follow the Incoterms 2020 edition. The ICC revises the rules from time to time, so always write the edition on the PO and check with the ICC or a freight forwarder whether a newer edition has come into use. The official text is sold by the ICC; for anything disputed, the official text wins over this summary.

## Questions to ask

- How will the goods travel: full container, shared container, air, courier, road or rail?
- Can the user, or a forwarder they trust, book international freight? Buyers with a good forwarder often prefer to control freight.
- Is the user able to act as importer of record in their own country, and is the supplier able to export from theirs?
- Who will insure the goods in transit?
- What is the exact place where the handover should happen: a factory, a warehouse, a port, a terminal?

## The eleven rules at a glance

Rules for any mode of transport:

| Rule | Seller delivers when goods are | Main carriage paid by | Import clearance and duty |
| --- | --- | --- | --- |
| EXW Ex Works | Made available at seller's place, not loaded | Buyer | Buyer (buyer also handles export) |
| FCA Free Carrier | Handed to buyer's carrier at named place | Buyer | Buyer |
| CPT Carriage Paid To | Handed to the first carrier | Seller, to named destination | Buyer |
| CIP Carriage and Insurance Paid To | Handed to the first carrier | Seller, plus insurance | Buyer |
| DAP Delivered at Place | At named destination, ready for unloading | Seller | Buyer |
| DPU Delivered at Place Unloaded | Unloaded at named destination | Seller | Buyer |
| DDP Delivered Duty Paid | At named destination, ready for unloading, cleared | Seller | Seller |

Rules for sea and inland waterway only:

| Rule | Seller delivers when goods are | Main carriage paid by |
| --- | --- | --- |
| FAS Free Alongside Ship | Alongside the vessel at port of shipment | Buyer |
| FOB Free On Board | On board the vessel at port of shipment | Buyer |
| CFR Cost and Freight | On board at port of shipment | Seller, to port of destination |
| CIF Cost Insurance and Freight | On board at port of shipment | Seller, plus insurance |

The key point with all four C rules (CPT, CIP, CFR, CIF): the seller pays freight to the destination, but risk passes to the buyer at origin. If goods are damaged at sea under CIF, the loss is the buyer's, to claim on the insurance.

Under the 2020 edition the default insurance differs. CIF asks only for the minimum cover of Institute Cargo Clauses (C); CIP asks for the broader Institute Cargo Clauses (A). In both, the cover is for at least 110% of the contract price. The parties can agree otherwise. Tell the user to read the insurance certificate rather than assume the cover.

## Choosing

Work through these in order:

1. **Container or air freight?** For goods handed to a carrier at a container terminal or airport, the any-mode rules (FCA, CPT, CIP) usually fit better than FOB, CFR or CIF, which are built around loading on board a ship. The ICC's own guidance makes this point. Many traders still quote FOB for containers out of habit; it works until something goes wrong between the terminal gate and the ship. If the seller needs an on-board bill of lading under FCA, for example for a letter of credit, the 2020 edition lets the parties agree that the buyer tells its carrier to issue one to the seller.
2. **Who controls freight?** If the user has a forwarder and wants to see real freight costs, FCA at the supplier's site or the origin terminal gives control. If the user has no forwarder and buys small volumes, a D rule may be simpler, at the price of less cost visibility.
3. **Avoid EXW for exports in most cases.** Under EXW the seller does not have to load the goods or clear them for export. A foreign buyer may not be able to clear export in the seller's country. FCA at the seller's premises is the usual fix: the seller loads and clears export.
4. **Use DDP with care.** The seller must be able to import into the buyer's country and pay duty and any import tax there, which may require local registration. Ask the supplier how they will do this before accepting a DDP quote.
5. **DPU only when the seller can unload.** It is the only rule where the seller must unload at destination.

## Writing the term

Always write rule, named place as precise as possible, and edition:

```text
Good:  FCA Seller's warehouse, 12 Example Road, <city>, <country>, Incoterms 2020
Good:  CIP Buyer's warehouse, <city>, <country>, Incoterms 2020
Vague: FOB China
```

A vague place creates arguments about who pays local charges at both ends. Terminal handling charges in particular are often billed in ways the term does not obviously cover; ask the forwarder which side will be invoiced for them.

## Output

For the user's case, give the recommended rule and named place, a one-line reason, a table of who pays and who bears risk for each leg (origin haulage, export clearance, main carriage, insurance, destination charges, import clearance and duty, final delivery), and the questions still open for the supplier and forwarder. Tell the user that payment terms, ownership and liability belong in the contract and that a trade lawyer or experienced forwarder should review any high-value or unusual deal.
