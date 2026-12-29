---
name: landed-cost-calculator
description: "Works out the landed cost per unit of imported goods: supplier price plus freight, insurance, duty, customs brokerage, port and handling charges, inland delivery, bank and currency costs, with shared costs split across products by weight, volume or value. Use when someone asks \"what is my landed cost\", \"landed cost formula\", \"true cost per unit of imported goods\", \"how much will this shipment really cost\", \"import cost calculator\", or is setting a selling price or margin for imported stock."
license: MIT
---

# Landed Cost Calculator for Imported Goods

The supplier's unit price is often well under the true cost of having that unit on the shelf. Freight, duty, clearance and local charges can add a large share, and the share varies by product, route and country. Pricing from the invoice alone is how importers sell at a loss without noticing. This skill builds a landed cost per unit that the user can check line by line.

## Collect the inputs

Start from the Incoterms rule on the purchase order, because it decides which costs are already in the supplier price. Under EXW almost nothing is; under DDP the seller carries most of it, including import duty.

For one shipment, gather:

- Supplier invoice value per line, currency, and Incoterms rule.
- Quantity, gross weight and volume per line (from the packing list).
- International freight quote or invoice, and what it includes.
- Cargo insurance cost, if bought.
- Origin charges not in the supplier price: pickup, export clearance, origin terminal fees.
- Destination charges: terminal handling, port or airport fees, storage if any, delivery order fees.
- Customs broker or clearing agent fee.
- Import duty: the tariff code of each product and the duty rate that applies. Rates depend on the code, the country of origin, any trade agreement and the date. The agent must not guess a rate. Ask the user for it, or tell them to look it up in the official tariff of the import country or ask their customs broker.
- Other import taxes and whether the user can recover them. Many countries charge VAT or GST on imports that a registered business can reclaim; whether that applies depends on the country and the user's registration. Ask them or their accountant.
- Inland transport to the warehouse.
- Bank charges and the exchange rate actually paid, or the rate the user will budget at.

## The calculation

```text
goods_value        = sum of supplier line values, converted to home currency
customs_value      = goods_value plus the freight and insurance the import
                     country includes in its customs value (check the rule:
                     some countries value goods with freight and insurance to
                     the border, others on the price paid without international freight)
duty               = customs_value x duty_rate   (per tariff line)
landed_total       = goods_value + freight + insurance + origin charges
                     + duty + non-recoverable taxes + broker fee
                     + destination charges + inland delivery + bank charges
landed_per_unit    = landed_total allocated to each line / quantity of that line
landed_cost_factor = landed_total / goods_value
```

Recoverable import VAT or GST is cash out of the door but not a cost, so leave it out of the landed cost and track it as a cash item. Non-recoverable taxes go in.

## Worked example

All numbers are hypothetical. One product, 2,000 units at 5.00 FOB, so goods value 10,000. Say freight is 1,200 and insurance 60. Say the import country values goods including freight and insurance, and the user's broker confirms a duty rate of 8% for this code.

```text
customs value   10,000 + 1,200 + 60 = 11,260
duty            11,260 x 8%          =    900.80
broker fee                            =    150
destination charges                   =    220
inland delivery                       =    300
bank charges                          =     40
landed total    10,000 + 1,200 + 60 + 900.80 + 150 + 220 + 300 + 40 = 12,870.80
per unit        12,870.80 / 2,000     =      6.44
factor          12,870.80 / 10,000    =      1.29
```

The unit that cost 5.00 on the invoice costs about 6.44 in the warehouse.

## Splitting shared costs across products

When a shipment holds several products, each shared cost needs an allocation basis. Pick the basis that drives that cost:

| Cost | Usual basis |
| --- | --- |
| Sea freight in a shared container | Volume |
| Air or courier freight | Chargeable weight |
| Insurance | Value |
| Duty | Its own tariff line, never spread |
| Broker fee, bank charges | Value, or equally per line, as the user prefers |
| Inland delivery | Volume or weight |

Hypothetical: product A is 1,000 units worth 4,000 taking 2.0 cubic metres; product B is 500 units worth 6,000 taking 1.0 cubic metre. Freight of 900 split by volume gives A 600 (0.60 per unit) and B 300 (0.60 per unit). Split by value it gives A 360 (0.36 per unit) and B 540 (1.08 per unit). Product A fills two thirds of the space but holds only 40% of the value, so a value split undercosts A and overcosts B. Show the user the basis used.

## Checks and traps

- **Missing lines.** Compare every invoice from forwarder, broker and carrier to the list above. Late invoices, such as storage or a customs inspection fee, arrive weeks after the goods.
- **Exchange rate.** Use the rate actually paid on each invoice where known. For a budget, state the rate and test a move of a few percent either way.
- **Estimate versus actual.** Build an estimate before ordering, then rerun with actual invoices after arrival and record the difference.
- **Duty basis.** If the rule for customs value is unclear, ask the broker. Applying duty to the wrong value is a common error in both directions.
- **Duty type.** Not every tariff line is a simple percentage. Some charge a fixed amount per kilo, litre or unit, or a mix of both, and some origins attract extra duties such as anti-dumping or safeguard duties. Ask the broker for every duty that applies to the code and the origin, not only the headline rate.
- **Tax on tax.** Many countries charge import VAT or GST on a base that includes freight and duty, so a tax the user cannot recover is larger than the goods value alone suggests. Check the import country's rule.
- **Damage and shortage.** Units lost in transit raise the cost of the units received. Divide by units received, and record any claim separately.

## Report

Give a table per product: units, goods value, each cost line, landed total, landed per unit and factor, with the allocation basis named and any estimated line marked. Note which figures came from the user or a broker and which are assumptions. Remind the user that duty and tax figures must be confirmed with their customs broker or the official tariff.
