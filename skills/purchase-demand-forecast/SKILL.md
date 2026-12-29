---
name: purchase-demand-forecast
description: Builds a simple, honest demand forecast for buying decisions from sales or usage history, cleaning out stockouts and one-off orders, using moving averages, seasonal indexes and known events, and tracking forecast error and bias so the buyer knows how far to trust it. Use when someone asks "how much will we sell next month", "forecast demand for purchasing", "how do I plan stock for the season", "moving average forecast", "forecast accuracy", or must decide quantities for a long lead time order.
license: MIT
---

# Demand Forecasting for Purchasing

Buyers commit money weeks or months before the demand shows up. A forecast for buying does not need to be clever. It needs to be clean, explainable, updated on a rhythm and paired with a measure of how wrong it tends to be. This skill builds that from the user's own history and hands the numbers to the reorder point and order quantity work.

## Start with questions

- What is being forecast, and at what level: item, item per warehouse, product family? Buying decisions usually need item per stocking location.
- Time bucket: weeks or months. It should be shorter than the lead time.
- How far ahead: at least the lead time plus the time until the next order.
- History available: how many months, and does it record sales (what customers took) or demand (what they wanted, including orders lost to stockouts)?
- Known future events: promotions, price changes, new customers, lost customers, product launches or phase-outs, holidays that move each year.
- Who uses the forecast, and who can override it.

## Clean the history

Raw sales are a poor guide until they are cleaned. Keep a log of every change.

1. **Stockouts.** Weeks with zero or low stock show low sales because there was nothing to sell. Replace them with an estimate, such as the average of nearby normal periods, and mark them.
2. **One-off orders.** A single large project order that will not repeat should come out of the base and be planned on its own.
3. **Promotions.** Note the lift in promoted periods. Use the base without the lift for normal periods.
4. **Returns and corrections.** Net them out in the period of the original sale where possible.
5. **Item changes.** When a product replaces an older one, join the histories, after the user confirms the two are true substitutes.

## Pick a simple method

| Situation | Method |
| --- | --- |
| Stable demand, no season | Moving average of the last 3 to 6 periods |
| Demand drifting up or down | Weighted average favouring recent periods, or add a trend term |
| Clear yearly pattern | Base level times a seasonal index per period |
| Few sales, many zero periods | Forecast total over the lead time rather than per period |
| New item, no history | A similar item's history, scaled by the user's judgement |

A seasonal index compares a period with the average period. If the same month sold 600 last year while the monthly average was 500, its index is 1.2. A forecast for that month is the current base level times 1.2. Use at least two years of history before trusting an index, and check that the pattern repeats.

## Measure error and bias

Every forecast should come with its record. Compare past forecasts with what actually happened, using the method you plan to use.

Hypothetical monthly sales, January to June: 400, 420, 380, 450, 470, 460. A 3-month moving average forecasts each month from the three before it:

```text
month  forecast                 actual  error (actual - forecast)
Apr    (400+420+380)/3 = 400.0  450     +50.0
May    (420+380+450)/3 = 416.7  470     +53.3
Jun    (380+450+470)/3 = 433.3  460     +26.7

mean absolute error   (50.0 + 53.3 + 26.7) / 3 = about 43.3
mean absolute % error (11.1% + 11.3% + 5.8%) / 3 = about 9.4%
bias                  every error is positive: the forecast runs low
```

All three errors point the same way. A plain moving average lags behind demand that is growing. Say so, and either add a trend or weight recent months more. Error size tells the planner how much safety stock is needed; bias tells them the method is wrong.

Track at least these: mean absolute error in units, a percentage error for comparing items, and bias as the running sum of errors. Percentage errors break down on low-volume items, where a sale of 1 against a forecast of 2 is 100% off; use units for those.

## Judgement overrides

People know things the history does not: a large customer is leaving, a competitor shut down. Allow overrides, but record who changed what and why, then measure later whether the override made the forecast better or worse. Overrides that keep making it worse should stop.

## Hand-off

Give a forecast table per item and period, the method and cleaning log, the error measures, the bias direction and a one-line note on confidence. Pass average demand and the error spread to the reorder-point-calculator skill. Point out items where the forecast is weak and a buying decision is large, since those deserve a person's review. Do not change figures in the user's planning system yourself; provide them for the user to load.
