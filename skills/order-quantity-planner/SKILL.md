---
name: order-quantity-planner
description: "Decides how much to order each time by weighing ordering cost against holding cost with the economic order quantity (EOQ), then adjusting for minimum order quantities, carton and pallet multiples, quantity discounts and price breaks, shelf life, storage space and cash. Use when someone asks \"how much should I order\", \"EOQ formula\", \"economic order quantity example\", \"is the bulk discount worth it\", \"supplier MOQ is too high\", \"order quantity vs reorder point\", or wants to cut ordering costs without filling the warehouse."
license: MIT
---

# Order Quantity Planner: EOQ, MOQ and Price Breaks

The reorder point says when to order. This skill decides how much. Ordering often means more admin, more freight bookings and more receiving. Ordering in bulk means more cash tied up, more space used and more risk of stock going obsolete. The economic order quantity (EOQ) finds the balance in theory, then the real limits of suppliers, packaging and the user's cash pull it to a practical number.

## What to find out

- Yearly demand per item, from history or the forecast. Note seasonality.
- Cost of placing and receiving one order: buyer time, approval, freight booking, receiving and inspection, invoice processing. Ask the user to estimate it; if they cannot, give a range and show how the answer changes.
- Holding cost per unit per year. It usually combines the cost of the cash tied up, storage, insurance, handling, shrinkage and obsolescence, and is often expressed as a percentage of unit cost. The percentage differs a lot between businesses, so ask for the user's figure or build it with them from its parts.
- Unit cost, ideally landed cost (see the landed-cost-calculator skill), and the supplier's price breaks.
- Supplier minimum order quantity (MOQ) and order multiple: carton, layer or pallet quantity.
- Shelf life or expiry, risk of design change, and the space available.
- Cash limits: a monthly purchasing budget or a cap on stock value.

## The base formula

```text
D   = yearly demand in units
S   = cost per order
H   = holding cost per unit per year (unit cost x holding percent)

EOQ          = sqrt( 2 x D x S / H )
orders/year  = D / Q
yearly cost  = (D / Q) x S  +  (Q / 2) x H  +  D x unit cost
```

The cost curve is flat near the EOQ. Ordering 20% more than the EOQ raises the ordering plus holding cost by under 2%, and ordering 20% less raises it by about 2.5%. The ratio is half of (Q / EOQ + EOQ / Q). So rounding to a carton multiple or a supplier MOQ is usually cheap; being off by a factor of three is not.

## Worked example

Hypothetical item: demand 7,300 units a year, order cost 50, unit cost 6.00, holding cost 25% a year so H = 1.50, cartons of 24.

```text
EOQ               sqrt(2 x 7,300 x 50 / 1.50) = sqrt(486,667) = about 698
round to cartons  696 (29 cartons)
orders per year   7,300 / 696 = about 10.5
ordering cost     10.5 x 50   = about 524
holding cost      696 / 2 x 1.50 = 522
purchase cost     7,300 x 6.00 = 43,800
yearly total      about 44,846
```

## Price breaks

Say the supplier offers 5.85 per unit for orders of 1,500 or more. First check whether the EOQ at the lower price already reaches the break: sqrt(2 x 7,300 x 50 / 1.4625) is about 707, well below 1,500, so the only quantity worth testing at that price is the break itself. Recompute at 1,500 with the new holding cost (25% of 5.85 = 1.4625):

```text
ordering cost     7,300 / 1,500 x 50 = about 243
holding cost      750 x 1.4625       = about 1,097
purchase cost     7,300 x 5.85       = 42,705
yearly total      about 44,045
```

The break saves about 800 a year on paper. Before recommending it, check:

- Average stock value rises from about 2,088 (348 x 6.00) to about 4,388 (750 x 5.85). Can the user fund that?
- At 7,300 a year, 1,500 units is about 75 days of stock. Is shelf life or design risk longer than that?
- Is there room to store it?
- Does a larger order change freight cost per unit, for better or worse? A load that now fills a full container can be a real saving; one that spills into a second container can wipe the gain out.

Present the comparison and the checks; the user chooses.

## When the MOQ is above what you need

1. Compute how many days of demand the MOQ covers and what it means for cash and shelf life.
2. Ask the supplier about options: a higher unit price for a smaller run, splitting the MOQ over two colours or sizes, a blanket order with scheduled releases, or holding stock for the user.
3. Look for another supplier or a distributor who breaks bulk, at a higher unit price.
4. If the user accepts the MOQ, mark the item so planners know why stock is high.

Drafting a request to a supplier is fine; sending it, or agreeing to new terms, needs the user's approval.

## Other quantity rules

- **Fixed period ordering:** order what covers demand until the next planned order date. Simple for items bought from the same supplier on one schedule, and lets several items share one shipment.
- **Lot for lot:** order exactly what a plan needs. Good for expensive or custom items.
- **Joint orders:** when one supplier provides many items, a shared order cycle can cut freight and admin even if each item drifts from its own EOQ.

## Output

Per item: inputs and their sources, EOQ, practical order quantity with the rounding reason, orders per year, yearly cost, the price break comparison where one exists, days of cover per order and any cash, space or shelf-life flag. Make clear which inputs were estimates and how much the answer moves if they change.
