# Supply Chain Skills: 17 agent skills for procurement and supply chain work: finding suppliers, writing purchase orders, setting reorder points and safety stock, and working out landed cost

**Supply Chain Skills is a free, open-source collection of 17 agent skills for procurement, purchasing and inventory work: finding and vetting suppliers, comparing quotes, writing purchase orders, measuring lead times, setting reorder points and safety stock, and working out landed cost for imported goods. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the formulas and the traps for one supply chain task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/supply-chain-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/supply-chain-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/supply-chain-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** Duty rates, import taxes, customs rules, sanctions lists and trade terms differ by country and change over time. These skills explain methods; they do not give legal, tax or customs advice. Check the official sources and confirm with a licensed customs broker, accountant or lawyer before acting.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/supply-chain-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/supply-chain-skills --skill reorder-point-calculator
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/supply-chain-skills
/plugin install supply-chain-skills@supply-chain-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [freight-quote-comparison](skills/freight-quote-comparison/SKILL.md) | Compares freight quotes from forwarders and carriers on a door-to-door basis, working out chargeable and volumetric weight, listing every surcharge and local charge, comparing transit time and free days, and choosing between air, courier, LCL and FCL sea freight. |
| [goods-receipt-matching](skills/goods-receipt-matching/SKILL.md) | Checks incoming deliveries against the purchase order and packing list, records shortages, overages and damage correctly, and runs a three-way match of PO, goods receipt and supplier invoice before payment, with clear rules for price and quantity differences. |
| [incoterms-selection](skills/incoterms-selection/SKILL.md) | Explains and helps choose the Incoterms rule for a purchase, showing who arranges and pays each leg, where risk passes from seller to buyer, who clears customs, and which rules fit container, air or road freight, with the named place written correctly. |
| [landed-cost-calculator](skills/landed-cost-calculator/SKILL.md) | Works out the landed cost per unit of imported goods: supplier price plus freight, insurance, duty, customs brokerage, port and handling charges, inland delivery, bank and currency costs, with shared costs split across products by weight, volume or value. |
| [lead-time-tracker](skills/lead-time-tracker/SKILL.md) | Measures real supplier lead times from purchase order history, splits them into stages from order to stock on the shelf, works out the average lead time and its standard deviation, compares them with quoted lead times and finds the stage that causes delays. |
| [open-po-expediting](skills/open-po-expediting/SKILL.md) | Runs a weekly review of open purchase orders, flags orders that are unconfirmed, late or at risk, ranks them by the damage a delay would cause, and drafts short, firm follow-up messages and escalations to suppliers for the user to send. |
| [order-quantity-planner](skills/order-quantity-planner/SKILL.md) | Decides how much to order each time by weighing ordering cost against holding cost with the economic order quantity (EOQ), then adjusting for minimum order quantities, carton and pallet multiples, quantity discounts and price breaks, shelf life, storage space and cash. |
| [purchase-demand-forecast](skills/purchase-demand-forecast/SKILL.md) | Builds a simple, honest demand forecast for buying decisions from sales or usage history, cleaning out stockouts and one-off orders, using moving averages, seasonal indexes and known events, and tracking forecast error and bias so the buyer knows how far to trust it. |
| [purchase-order-writer](skills/purchase-order-writer/SKILL.md) | Drafts a clear purchase order that a supplier cannot misread: exact item and revision, quantity and unit, price and currency, delivery term and date, packing and labelling, documents, payment terms and governing terms, then gets a written order acknowledgement. |
| [reorder-point-calculator](skills/reorder-point-calculator/SKILL.md) | Calculates the reorder point (ROP) and safety stock for each item from average demand, lead time, the variability of both and a chosen service level, and checks it against inventory position rather than stock on hand. |
| [rfq-quote-comparison](skills/rfq-quote-comparison/SKILL.md) | Writes a request for quotation that makes suppliers price the same thing on the same terms, then normalises the replies into a like-for-like table of delivered cost per unit, payment terms, lead time and exceptions. |
| [supplier-negotiation-prep](skills/supplier-negotiation-prep/SKILL.md) | Prepares a buyer for a price or terms negotiation with a supplier: a should-cost view of what the item ought to cost, the buyer's alternatives and walk-away point, a list of tradeable terms beyond price, planned concessions and a short opening, all honest and within competition law. |
| [supplier-onboarding-checklist](skills/supplier-onboarding-checklist/SKILL.md) | Takes a chosen supplier from "approved in principle" to "ready to receive a purchase order": legal entity and tax details, bank details verified by a call-back, certificates, a quality agreement, contacts, and a clean vendor master record. |
| [supplier-performance-review](skills/supplier-performance-review/SKILL.md) | Measures how a supplier is really performing with on-time in-full delivery, quality defect rates, lead time, responsiveness and cost, using definitions agreed in advance, then prepares a fair review meeting with the supplier and a corrective action plan with owners and dates. |
| [supplier-risk-review](skills/supplier-risk-review/SKILL.md) | Runs a supplier risk assessment for key purchased items, covering single sources, location and route, supplier financial health, capacity, compliance and sanctions exposure, quality and sub-suppliers, scores each risk by likelihood and impact in a risk register, and sets mitigations such as second sources, buffer stock and contract terms. |
| [supplier-selection-scorecard](skills/supplier-selection-scorecard/SKILL.md) | Builds a weighted scorecard to choose between shortlisted suppliers on total cost, quality, delivery, capacity, risk and working relationship, with scoring rules written before anyone looks at the scores. |
| [supplier-sourcing-shortlist](skills/supplier-sourcing-shortlist/SKILL.md) | Finds and shortlists possible suppliers or manufacturers for a part or product, starting from a written requirement, searching several sourcing channels, screening out traders, fakes and weak candidates with knock-out checks, and drafting a short request for information. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| We keep running out of stock. When should I reorder, and how much safety stock do I need? | [reorder-point-calculator](skills/reorder-point-calculator/SKILL.md) |
| My supplier price is 5.00 a unit. What does each unit really cost once it reaches my warehouse? | [landed-cost-calculator](skills/landed-cost-calculator/SKILL.md) |
| I have three supplier quotes in different currencies and trade terms. Which one is actually cheapest? | [rfq-quote-comparison](skills/rfq-quote-comparison/SKILL.md) |
| The supplier says 30 days but our orders always take longer. What is our real lead time? | [lead-time-tracker](skills/lead-time-tracker/SKILL.md) |
| FOB, CIF, EXW, DDP: which trade term should I put on my order? | [incoterms-selection](skills/incoterms-selection/SKILL.md) |
| I need a manufacturer for a new product and do not know where to start or who to trust. | [supplier-sourcing-shortlist](skills/supplier-sourcing-shortlist/SKILL.md) |

## Who it is for

For buyers, purchasing and operations staff, small business owners who import stock, and anyone who has been handed the job of keeping goods in stock without a supply chain team behind them. You get skills that turn a vague need into a supplier shortlist, put quotes on a like-for-like basis, write purchase orders a supplier cannot misread, measure the lead time you really get, set reorder points with safety stock, and show the full cost of an imported unit. The agent prepares, calculates and drafts; you approve every order, message and payment.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the reorder-point-calculator skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How do you calculate a reorder point?

Reorder point = average daily demand x average lead time in days + safety stock. Measure demand and lead time from your own records, and compare the reorder point with inventory position (on hand plus on order, minus stock already promised), not stock on hand alone.

### How do you calculate safety stock?

A common formula is safety stock = z x the square root of (lead time x demand variance + average demand squared x lead time variance), where z comes from the service level you choose, for example about 1.65 for 95%. Higher service levels and less reliable suppliers both need more safety stock.

### What is landed cost?

Landed cost is the full cost of getting a unit to your warehouse: the supplier price plus freight, insurance, duty, non-recoverable import taxes, customs brokerage, port and handling charges, inland delivery and bank costs. Shared costs are split across products by weight, volume or value, whichever drives that cost.

### What is the difference between FOB and CIF?

Under both Incoterms rules, risk passes to the buyer once the goods are on board the ship at the port of shipment. Under CIF the seller also pays freight and minimum insurance to the destination port, while under FOB the buyer arranges and pays those.

### What is the economic order quantity (EOQ) formula?

EOQ is the square root of (2 x yearly demand x cost per order / holding cost per unit per year). It balances ordering cost against holding cost, and in practice is rounded to carton multiples, supplier minimums and price breaks.

### What is a three-way match in purchasing?

A three-way match compares the purchase order, the goods receipt and the supplier invoice before payment. You pay for no more than the quantity accepted at no more than the agreed price, and hold any invoice that does not match until the difference is explained.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/supply-chain-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
