---
name: reorder-point-calculator
description: "Calculates the reorder point (ROP) and safety stock for each item from average demand, lead time, the variability of both and a chosen service level, and checks it against inventory position rather than stock on hand. Use when someone asks \"when should I reorder\", \"reorder point formula\", \"safety stock formula\", \"how much safety stock do I need\", \"we keep running out of stock\", \"min max levels\", or wants reorder levels set for a list of items in a spreadsheet or stock system."
license: MIT
---

# Reorder Point and Safety Stock Calculator

A reorder point answers one question: at what stock level must the next order go out so that stock does not run out before it arrives? It has two parts. Expected demand during the lead time covers the normal case. Safety stock covers demand that runs higher than usual and deliveries that arrive late. This skill computes both, shows the working, and explains what the service level really buys.

## Inputs to collect

- Demand history per item, ideally daily or weekly, covering at least several months. Use sales or usage, not shipments to a single big customer that will not repeat.
- Lead time from the lead-time-tracker skill: average and standard deviation, in the same time unit as demand.
- The review method. Continuous: stock is checked after every movement and an order goes out the moment it hits the point. Periodic: stock is checked every week or month.
- Target cycle service level: the share of order cycles with no stockout. Ask the user to choose by item, and explain that higher levels cost more stock. Do not choose for them.
- Current on hand, on order, back orders and stock committed to customer orders.

## The method

```text
d       = average demand per day
sd_d    = standard deviation of daily demand
L       = average lead time in days
sd_L    = standard deviation of lead time in days
z       = service factor for the chosen cycle service level

demand during lead time  = d x L
safety stock             = z x sqrt( L x sd_d^2 + d^2 x sd_L^2 )
reorder point            = d x L + safety stock
```

If lead time hardly varies, the formula reduces to z x sd_d x sqrt(L). If demand is steady but lead time swings, the second term dominates.

Service factors for a normal distribution:

| Cycle service level | z |
| --- | --- |
| 90% | 1.28 |
| 95% | 1.65 (1.645) |
| 97.5% | 1.96 |
| 98% | 2.05 |
| 99% | 2.33 |

Each step up costs more safety stock for a smaller gain. Going from 95% to 99% raises z by about 40%.

## Worked example

Hypothetical item: average demand 20 per day, daily standard deviation 6, lead time 36 days with a standard deviation of 5 days, target 95%.

```text
demand during lead time   20 x 36 = 720
variance from demand      36 x 6^2  = 1,296
variance from lead time   20^2 x 5^2 = 10,000
combined                  sqrt(11,296) = about 106.3
safety stock              1.65 x 106.3 = about 175, round up to 176
reorder point             720 + 176 = 896
```

If lead time had been fixed at 36 days, safety stock would be 1.65 x 6 x 6 = about 60. Late and uneven deliveries cost about 116 units of extra stock here. That is often the strongest case for working on supplier reliability.

## Periodic review

When stock is reviewed every R days instead of continuously, the order must cover the lead time plus the gap until the next review:

```text
order-up-to level = d x (L + R) + z x sqrt( (L + R) x sd_d^2 + d^2 x sd_L^2 )
order quantity    = order-up-to level - inventory position
```

## Compare with inventory position

Trigger the order on inventory position, never on stock on hand alone:

```text
inventory position = on hand + on order - back orders - committed
```

Using on-hand only leads to double ordering when a PO is already on its way, or to missed orders when stock is promised to customers. Count each demand once: if the system already lists back orders inside committed stock, subtract that figure only once. Count only open PO quantities that are confirmed and not yet received.

## When the formula misleads

- **Intermittent demand.** Items that sell a few units on a few days a month do not fit the normal curve. Use the actual distribution of demand over lead time from history, or a simple rule the user can defend, and say why.
- **Seasonality and trends.** A yearly average understates peak demand. Compute separate points for peak and off-peak, or use a forecast instead of the history average.
- **Mixed units.** Demand per week with lead time in days gives nonsense. Convert first. Averages scale simply (weekly average / 7), but a standard deviation does not: if days are roughly independent, daily standard deviation is about the weekly one divided by the square root of 7. Better still, measure it from daily data, or keep everything in weeks.
- **Service level confusion.** A 95% cycle service level does not mean 95% of units are filled; the fill rate is usually higher. State which one is meant.
- **Order quantity.** A large minimum order lowers the number of cycles exposed to stockout. The reorder point does not change, but the yearly stockout risk does.
- **Supply disruptions** such as a factory shutdown are planned events, not variability. Build stock ahead for them separately.

## What to deliver

For each item: inputs used and their source, demand during lead time, safety stock, reorder point, the service level chosen and the current inventory position with an "order now" or "not yet" flag. Flag items with too little history. Setting the levels in a stock system or placing orders changes the user's data and spends money, so the agent hands over the figures and waits for the user to apply them.
