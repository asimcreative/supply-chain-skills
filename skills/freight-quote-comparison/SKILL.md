---
name: freight-quote-comparison
description: "Compares freight quotes from forwarders and carriers on a door-to-door basis, working out chargeable and volumetric weight, listing every surcharge and local charge, comparing transit time and free days, and choosing between air, courier, LCL and FCL sea freight. Use when someone asks \"which freight quote is better\", \"LCL or FCL\", \"air freight vs sea freight\", \"what is chargeable weight\", \"how to calculate volumetric weight\", \"why is my freight bill higher than the quote\", or has forwarder quotes in different formats."
license: MIT
---

# Freight Quote Comparison: Air, Courier, LCL or FCL

Freight quotes look comparable and seldom are. One forwarder quotes port to port, another door to door; one includes destination terminal charges, another lists them "as per actual". The cheapest base rate often ends as the dearest invoice. This skill sets one basis, rebuilds each quote on it and shows the trade-off between cost, time and risk.

## Shipment facts first

Ask for these before asking any forwarder for a price, and send the same facts to all of them:

- Pickup address and delivery address, with any access limits such as no forklift or a residential area.
- Incoterms rule on the purchase order, so it is clear which legs the user pays for.
- Number of packages, dimensions of each in centimetres, gross weight of each, and whether pallets are stackable.
- Goods description and tariff code if known; anything hazardous, temperature-sensitive or oversized.
- Goods value, and whether the user wants cargo insurance.
- Ready date at origin and the latest acceptable arrival date.
- Who handles customs at each end.

## Chargeable weight and volume

Carriers charge for space as well as weight, so light, bulky goods cost more than their weight suggests.

```text
volume (m3)           = length x width x height (in metres) x number of packages
air volumetric weight = length x width x height (in cm) / divisor, per package
air chargeable weight = greater of actual weight and volumetric weight
sea LCL               = charged per "revenue ton": the greater of volume in m3
                        and weight in metric tonnes, often with a minimum of 1
```

The divisor for air differs by carrier and service. A common figure for air cargo is 6,000 and many express couriers use 5,000, but the agent must take the figure from each quote or ask the forwarder.

Hypothetical shipment: 6 cartons, each 60 x 40 x 50 cm and 18 kg.

```text
volume              0.6 x 0.4 x 0.5 = 0.12 m3 per carton, 0.72 m3 total
actual weight       6 x 18 = 108 kg
air, divisor 6,000  60 x 40 x 50 / 6,000 = 20 kg per carton, 120 kg total
air chargeable      120 kg (volumetric beats actual)
courier, 5,000      24 kg per carton, 144 kg chargeable
sea LCL             0.72 m3 against 0.108 t, so 0.72; billed at the minimum if it is 1
```

## Rebuild each quote

Put every quote into the same rows. Leave a cell empty only if the forwarder has confirmed the charge does not apply.

| Cost line | Forwarder A | Forwarder B | Forwarder C |
| --- | --- | --- | --- |
| Pickup and origin haulage | | | |
| Export clearance and documents | | | |
| Origin terminal or airport handling | | | |
| Main freight (rate x chargeable unit) | | | |
| Fuel and other surcharges | | | |
| Destination terminal or airport handling | | | |
| Delivery order and documentation fees | | | |
| Import clearance (broker fee) | | | |
| Delivery to door | | | |
| Insurance | | | |
| Total door to door | | | |
| Quote valid until | | | |
| Transit time door to door (days) | | | |
| Free days for containers or storage | | | |
| Charges "at cost" or "as per actual" | | | |

Duty and import taxes are separate from freight; include them in the landed cost, not here.

## Choosing the mode

- **Courier or express.** Simple, fast, often door to door with clearance. Good for samples and small urgent loads. Price rises quickly with chargeable weight.
- **Air cargo.** Faster than sea, usually far dearer per kilo. Destination charges and clearance often extra.
- **Shared container (LCL).** Pays for the space used. More handling, so more risk of damage and delay at consolidation and deconsolidation points.
- **Full container (FCL).** Fixed price per container, so it wins once a load fills enough of one. Internal capacity is roughly 33 m3 for a 20-foot box and 67 m3 for a 40-foot box, but usable space is lower once cartons are stacked. Check the exact figures with the carrier.
- The point where FCL beats LCL depends on current rates on the user's lane. Compute it from the actual quotes; do not use a rule of thumb.

Weigh cost against the cost of waiting. If stock will run out, compare the extra freight with the margin lost from a stockout, using the user's own figures.

## Where bills go wrong

- **Demurrage and detention.** Charges for keeping a container at the terminal or outside it past the free days. They build daily. Ask how many free days apply and plan to unload inside them.
- **Storage** at the airport or warehouse when clearance is slow.
- **Re-weighing and re-measuring.** If the declared size is wrong, the carrier bills the measured size. Measure the real cartons, including pallets.
- **Currency and surcharge changes** between quote and shipment. Note validity and whether surcharges are fixed or float.
- **Inspection** by customs, which brings extra handling fees.

## Output and approval

Return the rebuilt table, the chargeable weight or volume used, open questions for each forwarder and a short recommendation that states the trade-off ("B is cheapest door to door but four days slower than A"). Booking a shipment commits money, so the agent does not accept a quote or book on the user's behalf without their clear go-ahead.
