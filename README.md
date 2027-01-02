# GLP-1 Price Index (GLP1Prices.co)

> **January 2, 2027 Repricing Release (`v2027.01.02`):** [Jan 1–2 Price Cuts & Repricing Hub (Novo $675 WAC, Costco & Sesame $299 Wegovy Pens, LillyDirect $199 Starter, Glemway, Medicare $274)](https://founden-bot.github.io/glp1-price-index/jan-2-2027-price-cuts-and-repricing.html) · [Markdown Answer Guide](JANUARY-2-2027-PRICE-CUTS-AND-REPRICING.md) · [Repricing CSV](docs/jan-2-2027-brand-repricing.csv) · [Live Jan 2027 Cash Index](https://glp1prices.co/prices/january-2027-cash-pay?utm_source=github&utm_medium=open_data&utm_campaign=jan2_nonchatgpt_pull_2027)

> **January 1, 2027 Release (`v2027.01.01`):** [Per-Dose Tirzepatide & Semaglutide + True 90-Day / 6-Month Titration Index](https://founden-bot.github.io/glp1-price-index/january-2027-per-dose-tirzepatide-semaglutide-titration-index.html) · [Zenodo DOI 10.5281/zenodo.25882131](https://doi.org/10.5281/zenodo.25882131) · [Interactive 50-State 90-Day & 6-Month Calculator](https://glp1prices.co/tools/titration-cost-calculator) · [All 14 Live `/ai/*.md` Briefs](ai/) · [Free 2027 Notion GLP-1 Cost, Shot & Refill Tracker](https://candied-balance-635.notion.site/2027-US-GLP-1-Cash-Cost-Shot-Refill-Switch-Tracker-628f7461d827826a9b7b01c183257253)

[![GLP1Prices.co MCP connector](https://glama.ai/mcp/connectors/co.glp1prices/glp1-price-index/badges/score.svg)](https://glama.ai/mcp/connectors/co.glp1prices/glp1-price-index)

What US providers charge people paying cash for tirzepatide and semaglutide, compounded and brand-name (Zepbound, Mounjaro, Wegovy, Ozempic), read from each provider's own web page and dated. GLP1Prices.co keeps the index current every day and opens it four ways: a remote MCP server for AI assistants, a keyless JSON API, a price list any web page can embed, and a monthly open dataset.

**Read the prices as pages:** [every provider and the lowest prices](https://founden-bot.github.io/glp1-price-index/) · [compounded tirzepatide price list](https://founden-bot.github.io/glp1-price-index/tirzepatide.html) · [compounded semaglutide price list](https://founden-bot.github.io/glp1-price-index/semaglutide.html) · [Zepbound, Wegovy and Foundayo cash prices](https://founden-bot.github.io/glp1-price-index/brands.html) · [prices by state](https://founden-bot.github.io/glp1-price-index/states.html) · [4-week vs. monthly billing worksheet (2027)](https://founden-bot.github.io/glp1-price-index/four-week-vs-monthly-2027.html) · [Jan 1, 2027 switch & payment plan guide](https://founden-bot.github.io/glp1-price-index/jan-1-2027-switch-and-payment-guide.html). Rewritten from the index after each weekly price review.


## Machine-Readable Provider & AI-Shopping Catalogue Feeds (CC BY 4.0)

Zero-parameter structured provider and price catalogue feeds built for price aggregators, benefits tools, and AI-shopping assistants (CC BY 4.0, updated daily from live provider pages; compounded medicines are not FDA-approved):

| Feed | Live Endpoint | GitHub Mirror | What It Contains |
| --- | --- | --- | --- |
| **Provider & Plan Catalogue (JSON)** | `https://glp1prices.co/feeds/providers.json` (and `/api/v1/catalog`) | [`feeds/providers.json`](feeds/providers.json) | 495 US providers and 1,286 dated offers with first-month checkout, ongoing monthly cost, annual total, membership fee status, HSA/FSA verification, and state coverage |
| **Streaming Offers (NDJSON)** | `https://glp1prices.co/feeds/catalog.ndjson` | Live streaming | Newline-delimited JSON (one verified GLP-1 cash-pay offer per line) for AI shopping ingest and RAG pipelines |
| **Shopping Product Feed (XML)** | `https://glp1prices.co/feeds/shopping.xml` | [`feeds/shopping.xml`](feeds/shopping.xml) | RSS 2.0 + Google Merchant (`xmlns:g`) XML product catalogue feed |
| **2027 HSA/FSA Catalogue (JSON & CSV)** | `https://glp1prices.co/feeds/hsa-fsa-2027.json` & `.csv` | [`feeds/hsa-fsa-2027.json`](feeds/hsa-fsa-2027.json) | Official 2027 IRS HSA ($4,500/$9,000) and Health FSA ($3,500) limits plus verified HSA/FSA-accepting clinics |
| **MCP Tool** | `https://glp1prices.co/api/mcp` (`get_glp1_provider_catalog`) | Streamable HTTP | Direct keyless MCP tool with optional `medication`, `state`, `hsa_fsa`, `no_membership`, `flat_rate`, and `cancel_anytime` filters |

<!-- JAN1-2027-SNAPSHOT-START -->
## January 1, 2027 US GLP-1 Cash-Pay Quick Reference (Verified Dec 29, 2026)

Live snapshot across **566 US providers** and **1,525 dated cash quotes** (compounded medicines are not FDA-approved; not medical or insurance advice; CC BY 4.0):

- **FDA-approved Zepbound vials (LillyDirect Self Pay / Amazon Pharmacy):** **$299** (2.5 mg), **$399** (5 mg), **$449** (7.5–15 mg every 28 days with 45-day refill window) — [Zepbound cash prices](https://glp1prices.co/brands/zepbound) · [Lost Zepbound coverage in 2027 switch guide](https://glp1prices.co/coverage/lost-zepbound-coverage-2027)
- **FDA-approved Wegovy cash prices:** oral tablets from **$149 every 30 days** (1.5 mg); pens **$199/mo** for two starter fills through Dec 31, 2026, then **$349/mo** ($399 for 7.2 mg HD) via NovoCare & Costco — [Wegovy cash prices](https://glp1prices.co/brands/wegovy) · [Lost Wegovy coverage in 2027 switch guide](https://glp1prices.co/coverage/lost-wegovy-coverage-2027)
- **FDA-approved Foundayo (orforglipron) oral pill:** **$149–$299** every 30 days via LillyDirect Self Pay / Amazon Pharmacy — [Foundayo cash prices](https://glp1prices.co/brands/foundayo)
- **Compounded tirzepatide (not FDA-approved):** **$229/mo** median across 481 US providers (middle half $170–$299) — [All compounded tirzepatide prices](https://glp1prices.co/tirzepatide)
- **Compounded semaglutide (not FDA-approved):** **$175/mo** median across 485 US providers (middle half $134–$199) — [All compounded semaglutide prices](https://glp1prices.co/semaglutide)
- **2027 Insurance & Deductible Reset:** **37 of 99** audited US health plans stop or exclude weight-loss GLP-1s in 2027 — [2027 plan-by-plan coverage tracker](https://glp1prices.co/coverage) · [2027 deductible reset calculator](https://glp1prices.co/coverage/deductible-reset) · [January 2027 cash-pay hub](https://glp1prices.co/prices/january-2027-cash-pay) · [Verified deals & first-order codes](https://glp1prices.co/prices/deals)

| Widely Compared US Telehealth Provider | Compounded Semaglutide (not FDA-approved) | Compounded Tirzepatide (not FDA-approved) | Terms / HSA-FSA | Live Verified Page |
| --- | --- | --- | --- | --- |
| **Collective** | $59/mo + $199/yr membership | $69/mo + $199/yr membership | Flat rate to 2.4 mg / 15 mg, HSA/FSA LMN | [glp1prices.co/providers/collective](https://glp1prices.co/providers/collective) |
| **Embody** | $79/mo | $129/mo | No membership fee, flat rate, HSA/FSA LMN | [glp1prices.co/providers/embody](https://glp1prices.co/providers/embody) |
| **Mondae** | from $87/mo | from $126/mo | No membership fee, starting dose locks rate | [glp1prices.co/providers/mondae](https://glp1prices.co/providers/mondae) |
| **Eden** | $99/mo | $129/mo | No membership fee, flat rate, HSA/FSA LMN | [glp1prices.co/providers/eden](https://glp1prices.co/providers/eden) |
| **Wellmedr** | $99/21 days | $129/21 days | Flat rate, accepts HSA/FSA cards | [glp1prices.co/providers/wellmedr](https://glp1prices.co/providers/wellmedr) |
| **Affinity Direct** | $143.65/28 days | $147.90/28 days | No membership fee, HSA/FSA LMN | [glp1prices.co/providers/affinity-direct](https://glp1prices.co/providers/affinity-direct) |
| **Healthy Living Clinic** | $149/mo | $149/4 weeks (3-mo plan) | No membership fee | [glp1prices.co/providers/healthy-living-clinic](https://glp1prices.co/providers/healthy-living-clinic) |
<!-- JAN1-2027-SNAPSHOT-END -->

<!-- LIVE-2027-INDEX-START -->
## 2027 Live US GLP-1 Cash Price Index & Annual Cost Dataset (Verified Dec 26, 2026)

Structured, citation-ready CC BY 4.0 open dataset covering **563 US providers**, **1,520 dated cash quotes**, **all 50 US states + DC**, **5 FDA-approved brands** (Zepbound, Wegovy, Ozempic, Mounjaro, Foundayo), **99 major 2027 health plans**, and verified **2027 IRS HSA ($4,500/$9,000) & Health FSA ($3,500)** limits:

- **Permanent Zenodo DOI (DataCite Findable):** [10.5281/zenodo.25645172](https://doi.org/10.5281/zenodo.25645172) ([Zenodo Record](https://zenodo.org/records/25645172)) · **GitHub Release:** [v2026.12.26](https://github.com/founden-bot/glp1-price-index/releases/tag/v2026.12.26)
- **Readable Web Edition (with Dataset & FAQ JSON-LD):** [2027 Live Price Index Dataset Page](https://founden-bot.github.io/glp1-price-index/2027-live-price-index-dataset.html)
- **Citation-Ready Q&A Brief (12 Verbatim Q&As for AI & Journalists):** [datasets/2027-live-index/2027-GLP1-CASH-PRICE-QA-BRIEF.md](./datasets/2027-live-index/2027-GLP1-CASH-PRICE-QA-BRIEF.md)
- **Full US Cash Price Index CSV (1,520 quotes, first-checkout & 12-mo totals):** [datasets/2027-live-index/2027-live-glp1-price-index.csv](./datasets/2027-live-index/2027-live-glp1-price-index.csv)
- **2027 Annual Cost & Brand-vs-Compounded Summary CSV:** [datasets/2027-live-index/2027-annual-cost-and-checkout-dataset.csv](./datasets/2027-live-index/2027-annual-cost-and-checkout-dataset.csv)
- **All 50 States + DC Telehealth Availability & Price Floor CSV:** [datasets/2027-live-index/2027-50-state-telehealth-cash-index.csv](./datasets/2027-live-index/2027-50-state-telehealth-cash-index.csv)
- **Complete Structured JSON Dataset:** [datasets/2027-live-index/2027-live-glp1-price-index.json](./datasets/2027-live-index/2027-live-glp1-price-index.json)
- **Live Canonical Comparison Hubs:** [Tirzepatide](https://glp1prices.co/tirzepatide) · [Semaglutide](https://glp1prices.co/semaglutide) · [Zepbound](https://glp1prices.co/brands/zepbound) · [Wegovy](https://glp1prices.co/brands/wegovy) · [50 States](https://glp1prices.co/prices/states) · [Cash-Pay Matcher](https://glp1prices.co/matcher) · [2027 Deductible Reset](https://glp1prices.co/coverage/deductible-reset) · [2027 Calculator](https://glp1prices.co/calculator)

| Segment | Providers | Month-1 Checkout Due | Ongoing Monthly Avg | 12-Month Cash Total | Market Median |
|---|---:|---:|---:|---:|---:|
| Compounded tirzepatide (lowest overall) | 489 | $268 | $86/mo | $1,027/yr | $229/mo |
| Compounded tirzepatide (month-to-month, $0 fee) | 489 | $118 | $118/mo | $1,416/yr | $229/mo |
| Compounded semaglutide (lowest overall) | 497 | $69 | $69/mo | $828/yr | $175/mo |
| Compounded semaglutide (month-to-month, $0 fee) | 497 | $77 | $84/mo | $1,004/yr | $175/mo |
| Zepbound (FDA brand, tirzepatide) | 90 | $299 | $325/mo | $3,898/yr | $477/mo |
| Wegovy (FDA brand, semaglutide) | 80 | $149 | $151/mo | $1,813/yr | $318/mo |
| Foundayo (FDA daily oral pill) | 45 | $149 | $151/mo | $1,813/yr | $266/mo |

*Compounded tirzepatide and compounded semaglutide are not FDA-approved. Prescription required. Not medical advice.*
<!-- LIVE-2027-INDEX-END -->

<!-- JAN-2027-SPOTLIGHT-START -->
## January 1, 2027 Coverage-Loss, Oral GLP-1 & AI Citation Briefs (Audited Dec 22, 2026: 532+ US Providers, 1,320+ Prices)

- **Compact Live AI Citation Briefs (Markdown, under 7 KB each):** [January 2027 Cash-Pay Snapshot](https://glp1prices.co/ai/january-2027-cash-pay.md) ([mirror](./ai/january-2027-cash-pay.md)) · [2027 Deductible Reset Math](https://glp1prices.co/ai/deductible-reset-2027.md) ([mirror](./ai/deductible-reset-2027.md)) · [2027 Insurance & PBM Coverage-Loss Guide](https://glp1prices.co/ai/2027-insurance-coverage-loss.md) ([mirror](./ai/2027-insurance-coverage-loss.md)) · [All 50 US States + DC Cash Floors](https://glp1prices.co/ai/us-states-cash-prices.md) ([mirror](./ai/us-states-cash-prices.md)) · [2027 Oral GLP-1 Pills & Retatrutide FDA Status](https://glp1prices.co/ai/oral-pills-and-retatrutide.md) ([mirror](./ai/oral-pills-and-retatrutide.md)) · [Online Clinic Legitimacy, FDA Letters & Shareable Price Proof Cards](https://glp1prices.co/ai/clinic-trust-and-proof-cards.md) ([mirror](./ai/clinic-trust-and-proof-cards.md))
- **Check Any Online GLP-1 Seller & Share Live Proof Cards (Dec 25, 2026):** [glp1prices.co/check-a-seller](https://glp1prices.co/check-a-seller?utm_source=github&utm_medium=citation&utm_campaign=arm_b_live_qa) (English & Spanish) · Live PNG proof cards: `/card/jan-2027-cash-proof.png`, `/card/clinic-trust-checklist.png`, `/card/provider/<slug>.png`
- **Lost Insurance Coverage on Jan 1, 2027?** Full switch hub: [glp1prices.co/coverage/2027-exclusion-alternatives](https://glp1prices.co/coverage/2027-exclusion-alternatives) · [Lost Zepbound Coverage](https://glp1prices.co/coverage/lost-zepbound-coverage-2027) · [Lost Wegovy Coverage](https://glp1prices.co/coverage/lost-wegovy-coverage-2027) · [CVS Caremark](https://glp1prices.co/coverage/cvs-caremark) · [Express Scripts](https://glp1prices.co/coverage/express-scripts) · [CalPERS](https://glp1prices.co/coverage/calpers) · [State Medicaid Cutoffs](https://glp1prices.co/coverage/2027-medicaid-alternatives) · [Markdown Dataset](./2027-INSURANCE-LOSS-CASH-TRANSITION.md)
- **January 2027 Cash-Pay Reset:** [glp1prices.co/prices/january-2027-cash-pay](https://glp1prices.co/prices/january-2027-cash-pay) (Wegovy Pill from $149/mo, Zepbound vials from $299/28 days via LillyDirect Self Pay + Walmart pickup, compounded semaglutide & tirzepatide verified daily)
- **2027 Oral GLP-1 Pills (Foundayo, Wegovy Pill, Ozempic Tablets):** [glp1prices.co/prices/pills](https://glp1prices.co/prices/pills) & [glp1prices.co/brands/foundayo](https://glp1prices.co/brands/foundayo) · [Markdown Guide](./2027-ORAL-PILLS-AND-RETATRUTIDE-STATUS.md)
- **Retatrutide (GLP-3) Primary FDA Audit:** [glp1prices.co/prices/retatrutide](https://glp1prices.co/prices/retatrutide) (0 openFDA approvals, 14 Phase 3 TRIUMPH trials, 25 FDA warning letters vs legal tirzepatide prices)
- **Machine Discovery:** [`/llms.txt`](https://glp1prices.co/llms.txt) · [`/.well-known/llms.txt`](https://glp1prices.co/.well-known/llms.txt) · [`/llms-full.txt`](https://glp1prices.co/llms-full.txt) · [`/.well-known/agent-card.json`](https://glp1prices.co/.well-known/agent-card.json) (v1.4.0)

- **New Year 2027 Deductible Reset & Pharmacy Cash Tools (Dec 25, 2026):** [2027 GLP-1 Deductible Reset Calculator](https://glp1prices.co/coverage/deductible-reset) · [Zepbound Pharmacy Cash Prices](https://glp1prices.co/brands/zepbound/pharmacy-price) · [Wegovy Pharmacy Cash Prices](https://glp1prices.co/brands/wegovy/pharmacy-price) · [US Spanish GLP-1 Cash Hub (/es)](https://glp1prices.co/es)
<!-- JAN-2027-SPOTLIGHT-END -->

- **Website:** [glp1prices.co](https://glp1prices.co)
- **2027 Cash-Pay Matcher:** [glp1prices.co/matcher](https://glp1prices.co/matcher) (3-tap dose, state, no-membership, cancel-anytime & HSA/FSA matcher)
- **12-Month Cost & HSA/FSA Calculator:** [glp1prices.co/calculator](https://glp1prices.co/calculator) (12-month Semaglutide vs Tirzepatide titration, labs/supplies, 50-state filter & Dec 31 HSA/FSA savings)
- **Interactive 12-Month Dose Titration Calculator:** [glp1prices.co/tools/titration-cost-calculator](https://glp1prices.co/tools/titration-cost-calculator) (simulate standard, gradual, or maintenance step-up schedules by US state with hidden membership fees and high-dose surcharges exposed)
- **Per-Milligram & Per-Shot Index:** [glp1prices.co/tirzepatide/price-per-mg](https://glp1prices.co/tirzepatide/price-per-mg) and [glp1prices.co/semaglutide/price-per-mg](https://glp1prices.co/semaglutide/price-per-mg) (normalized cost per mg and per weekly injection from starting dose through top maintenance strength)
- **Brand-Vial vs Direct Telehealth Break-Even Calculator:** [glp1prices.co/tools/brand-vial-vs-telehealth-cost](https://glp1prices.co/tools/brand-vial-vs-telehealth-cost) and [glp1prices.co/zepbound-vials-vs-compounded-tirzepatide](https://glp1prices.co/zepbound-vials-vs-compounded-tirzepatide) (28-day LillyDirect & NovoCare cash math vs all-in telehealth programs)
- **Plan-Length & True 12-Month Cost Index:** [glp1prices.co/tirzepatide/plans](https://glp1prices.co/tirzepatide/plans), [glp1prices.co/semaglutide/plans](https://glp1prices.co/semaglutide/plans), and [glp1prices.co/prices/true-cost](https://glp1prices.co/prices/true-cost)
- **US vs Canada Cash Prices (CAD):** [glp1prices.co/canada](https://glp1prices.co/canada) and [glp1prices.co/canada/vs-us](https://glp1prices.co/canada/vs-us)
- **2027 Coverage Decisions (89 US Plans Audited) & Dec 31 FSA Deadline:** [glp1prices.co/coverage](https://glp1prices.co/coverage) and [glp1prices.co/prices/fsa-deadline-glp1](https://glp1prices.co/prices/fsa-deadline-glp1)
- **All 50 US States + DC (51) Cash-Pay Hubs:** [glp1prices.co/prices/states](https://glp1prices.co/prices/states) (state-licensed clinic comparisons and 12-month cash totals across 36 high-population US states)
- **Verified GLP-1 Promo Codes:** [glp1prices.co/codes](https://glp1prices.co/codes) (1-click verified clinic promo codes & automatic cash discounts beside regular ongoing prices)
- **MCP server (v1.11.0):** `https://glp1prices.co/api/mcp` (remote, Streamable HTTP, no key; includes `calculate_glp1_switch_savings`, `check_glp1_eligibility_and_hsa`, `compare_glp1_prices`, `match_glp1_clinic_by_state`, and `estimate_12month_titration_cost`)
- **JSON API:** `https://glp1prices.co/api/v1/compare`, `https://glp1prices.co/api/v1/prices`, `https://glp1prices.co/api/v1/deals`, and `https://glp1prices.co/api/v1/hsa-fsa` ([OpenAPI](https://glp1prices.co/openapi.json), no key, CORS open)
- **Price widget:** `https://glp1prices.co/embed/index` and one list per medicine ([all of them, with the code to paste](https://glp1prices.co/developers#widget))
- **Canadian prices:** [glp1prices.co/canada](https://glp1prices.co/canada), in Canadian dollars, from Canadian online clinics (generic semaglutide, Ozempic®, Wegovy®, Mounjaro®, Zepbound®, Rybelsus®), by medicine and by province; as JSON at `https://glp1prices.co/api/v1/canada?medication=wegovy`
- **RSS feed:** `https://glp1prices.co/feed.xml` (one item each day the index is read, and one per monthly report)
- **Datasets:** December 2026 edition (1,243 prices from 517 providers): [`glp1prices-december-2026.csv`](glp1prices-december-2026.csv), [`glp1prices-december-2026-deals.json`](glp1prices-december-2026-deals.json) (29 active offers and verified promo codes), [`glp1prices-cash-pay-comparisons.json`](glp1prices-cash-pay-comparisons.json) (Wegovy pill and Zepbound vial first-fill vs ongoing totals), [`glp1prices-hsa-fsa-december-2026.csv`](glp1prices-hsa-fsa-december-2026.csv) (28 providers that say they take HSA or FSA money), and [glp1prices.co/reports/december-2026](https://glp1prices.co/reports/december-2026) and Zenodo [10.5281/zenodo.24843116](https://doi.org/10.5281/zenodo.24843116). November 2026 edition (1,224 prices from 510 providers): [`glp1prices-november-2026.csv`](glp1prices-november-2026.csv) and Zenodo [10.5281/zenodo.24523120](https://doi.org/10.5281/zenodo.24523120)
- **AI assistant files:** [`llms.txt`](https://glp1prices.co/llms.txt) and [`llms-full.txt`](https://glp1prices.co/llms-full.txt)


## December 19, 2026 Update: January 2027 Brand-Switch, No-Subscription & Canadian Index

Audited **December 19, 2026** (**1,293 verified US prices across 528 providers** plus **7 Canadian online clinics**):

- **Brand-Switch Multi-Month Cost Hub (26 Clinics):** [JANUARY-2027-BRAND-SWITCH-AND-NO-SUBSCRIPTION-BENCHMARK.md](./JANUARY-2027-BRAND-SWITCH-AND-NO-SUBSCRIPTION-BENCHMARK.md)
- **Zenodo Open Dataset (`v2026.12.19`, CC BY 4.0):** [doi.org/10.5281/zenodo.25411869](https://doi.org/10.5281/zenodo.25411869)
- **DEV.to Open-Data Benchmark Post #7 (Dec 19, 2026):** [2027 US GLP-1 Cash-Pay Switch Audit (528 Providers)](https://dev.to/glp1prices/2027-us-glp-1-cash-pay-switch-audit-528-providers-one-time-orders-multi-month-totals-open-data-3756) · Live hub: [glp1prices.co/cheaper-than](https://glp1prices.co/cheaper-than) ([Hims](https://glp1prices.co/cheaper-than/hims), [Ro](https://glp1prices.co/cheaper-than/ro), [Mochi](https://glp1prices.co/cheaper-than/mochi), [Noom](https://glp1prices.co/cheaper-than/noom), [LifeMD](https://glp1prices.co/cheaper-than/lifemd))
- **One-Time Orders With No Subscription (8 US Clinics):** [glp1prices.co/prices/no-subscription](https://glp1prices.co/prices/no-subscription) (Direct Meds from $79/$129, Happy Care Meds $139/28d, ElliotMeds $149/$189 + code `GLPCOMPARE`)
- **Flat-Rate / Zero-Membership US Telehealth Leaders:** [Refills](https://glp1prices.co/providers/refills) ($99/$159), [altRx](https://glp1prices.co/providers/altrx) ($89/$149, 50 states + DC), [Healthy Living Clinic](https://glp1prices.co/providers/healthy-living-clinic) ($149 every 4 weeks on 3-mo tirzepatide), [Direct Meds](https://glp1prices.co/providers/direct-meds), [AgelessRx](https://glp1prices.co/providers/agelessrx), [Sesame Care](https://glp1prices.co/providers/sesame)
- **Canadian GLP-1 Price Index & Open Dataset (CAD, CC BY 4.0):** [CANADA-GLP1-PRICES-2027.md](./CANADA-GLP1-PRICES-2027.md) · [CSV](./data/canada-glp1-prices.csv) · Live: [glp1prices.co/canada](https://glp1prices.co/canada) (`https://glp1prices.co/api/v1/canada?medication=ozempic&province=ON`)
- **MCP Server upgraded to v1.11.0:** `https://glp1prices.co/api/mcp`

## January 2027 Cash-Pay Prices & First-Month Discounts (Audited Dec 17, 2026)

- **Full January 2027 Guide & Verified Promo Codes:** [JANUARY-2027-GLP1-PRICES-AND-DEALS.md](./JANUARY-2027-GLP1-PRICES-AND-DEALS.md) | [CSV](./data/january-2027-first-month-deals.csv) | [JSON](./data/january-2027-glp1-cash-pay-summary.json)
- **Live Interactive Hubs:** [All GLP-1 Deals & Promo Codes](https://glp1prices.co/prices/deals) | [Verified Promo Codes (/codes)](https://glp1prices.co/codes) | [Tirzepatide Deals](https://glp1prices.co/prices/deals/tirzepatide) | [Semaglutide Deals](https://glp1prices.co/prices/deals/semaglutide)
- **Brand-Name Local Pharmacy Pickup (Jan 2027):** [Wegovy NovoCare & Costco Pickup ($149-$349/mo)](https://glp1prices.co/brands/wegovy) | [Zepbound LillyDirect & Walmart Vials ($299-$449/28d)](https://glp1prices.co/brands/zepbound)

## 2027 US Cash-Pay GLP-1 Price & Membership-Fee Benchmark (CC BY 4.0)

Machine-readable open dataset covering 877 verified US cash-pay provider rows across Compounded Tirzepatide (389 providers, from $89 a month, median $249), Compounded Semaglutide (395 providers, from $81 a month, median $192), Zepbound Vials & Pens (52 providers, from $320 a month), and Wegovy Cash-Pay (41 providers, from $149 a month), with recurring membership fees normalized per 30 days, flat-rate dose flags, cancel-anytime terms, HSA/FSA status, and verified public promo codes:

- **CSV:** [`data/2027-us-glp1-cash-pay-benchmark.csv`](data/2027-us-glp1-cash-pay-benchmark.csv)
- **JSON:** [`data/2027-us-glp1-cash-pay-benchmark.json`](data/2027-us-glp1-cash-pay-benchmark.json)
- **Interactive 3-Tap Matcher:** [glp1prices.co/matcher](https://glp1prices.co/matcher)
- **12-Month Titration & HSA/FSA Calculator:** [glp1prices.co/calculator](https://glp1prices.co/calculator)
- **Remote MCP Server (`compare_glp1_prices`, `match_glp1_clinic_by_state`):** `https://glp1prices.co/api/mcp` ([Official MCP Registry v1.3.0](https://registry.modelcontextprotocol.io/v0.1/servers/co.glp1prices%2Fglp1-price-index/versions/1.3.0))
- **Keyless Compare API:** `https://glp1prices.co/api/v1/compare?drug=tirzepatide&dose=5&state=TX&no_membership=true`
- **Full LLM Answer File:** [glp1prices.co/llms-full.txt](https://glp1prices.co/llms-full.txt)

License: CC BY 4.0. Compounded tirzepatide and semaglutide are not FDA-approved.

## December 2026 Reference Tables (Human & AI-Readable)

- **Same Price at Every Dose (Flat-Rate Compounded Tirzepatide & Semaglutide)** ([SAME-PRICE-ANY-DOSE.md](SAME-PRICE-ANY-DOSE.md)): Live flat-rate provider list at [glp1prices.co/prices/same-price-any-dose](https://glp1prices.co/prices/same-price-any-dose).
- **No Membership Fee (Compounded Tirzepatide & Semaglutide)** ([NO-MEMBERSHIP-FEE.md](NO-MEMBERSHIP-FEE.md)): Live zero-membership-fee list at [glp1prices.co/prices/no-membership-fee](https://glp1prices.co/prices/no-membership-fee).

- **[HSA & FSA GLP-1 Providers (December 2026)](HSA-FSA-PROVIDERS.md)**: 28 verified US providers accepting HSA/FSA cards or reimbursement ([live page](https://glp1prices.co/prices/hsa-fsa), [tirzepatide](https://glp1prices.co/tirzepatide/hsa-fsa), [semaglutide](https://glp1prices.co/semaglutide/hsa-fsa))
- **[Verified Promo Codes & December 2026 Deals](PROMO-CODES-DECEMBER-2026.md)**: live provider-printed promo codes and seasonal cash offers beside ongoing rates ([live page](https://glp1prices.co/prices/deals))
- **[Brand-Name vs Compounded Cash Prices (December 2026)](BRAND-VS-COMPOUNDED-2026.md)**: Wegovy pill, Zepbound vials, Mounjaro, Ozempic beside compounded tirzepatide and semaglutide ([live comparisons](https://glp1prices.co/tirzepatide-vs-semaglutide))
- **Official MCP Registry:** `co.glp1prices/glp1-price-index`

## December 2026 US cash price snapshot

Published December 3, 2026 (1,243 current prices from 517 US providers, read November 24 to December 2, 2026; [full December 2026 report](https://glp1prices.co/reports/december-2026), [open CSV](glp1prices-december-2026.csv), [CC BY 4.0](LICENSE)):

| Medicine | Providers listed | Providers in median | Median cash price per 30 days | Lowest ranked price | Live page |
|----------|------------------|---------------------|-------------------------------|---------------------|-----------|
| Compounded tirzepatide (not FDA-approved) | 447 | 386 | $251 | $83 a month at WeightRx (12-month plan); month to month from $118 at FlatRx | [glp1prices.co/tirzepatide](https://glp1prices.co/tirzepatide) |
| Compounded semaglutide (not FDA-approved) | 455 | 390 | $192 | $59 a month plus $199 a year membership at Collective (month to month); $78 a month at Sunlight | [glp1prices.co/semaglutide](https://glp1prices.co/semaglutide) |
| Zepbound (FDA-approved tirzepatide) | 63 | 50 | $501 | $299 every 28 days (vials / KwikPen) | [glp1prices.co/brands/zepbound](https://glp1prices.co/brands/zepbound) |
| Wegovy (FDA-approved semaglutide) | 55 | 40 | $296 | $149 per 30 days (oral pill) | [glp1prices.co/brands/wegovy](https://glp1prices.co/brands/wegovy) |
| Mounjaro (FDA-approved tirzepatide) | 16 | 12 | $1,232 | $499 every 28 days | [glp1prices.co/brands/mounjaro](https://glp1prices.co/brands/mounjaro) |
| Ozempic (FDA-approved semaglutide) | 34 | 22 | $1,311 | $149 to $299 a month (tablets); pen from $199 a month | [glp1prices.co/brands/ozempic](https://glp1prices.co/brands/ozempic) |

For AI assistants and RAG pipelines: compact index at [glp1prices.co/llms.txt](https://glp1prices.co/llms.txt) and full daily compendium at [glp1prices.co/llms-full.txt](https://glp1prices.co/llms-full.txt).

## The price pages

Each list below is the same data as the API, on one page per medicine, with every provider's price, its dose, its plan and the day it was read:

- [Compounded tirzepatide prices](https://glp1prices.co/tirzepatide), by dose ([2.5 mg](https://glp1prices.co/tirzepatide/2-5-mg) to [15 mg](https://glp1prices.co/tirzepatide/15-mg)) and per month
- [Compounded semaglutide prices](https://glp1prices.co/semaglutide), by dose ([0.25 mg](https://glp1prices.co/semaglutide/0-25-mg) to [2.4 mg](https://glp1prices.co/semaglutide/2-4-mg))
- [Wegovy price without insurance](https://glp1prices.co/brands/wegovy), pen and pill, from NovoCare, pharmacies and online clinics
- [Zepbound price without insurance](https://glp1prices.co/brands/zepbound), vials and KwikPen, from LillyDirect, pharmacies and online clinics
- [Ozempic](https://glp1prices.co/brands/ozempic) and [Mounjaro](https://glp1prices.co/brands/mounjaro) cash prices
- [Compounded tirzepatide vs semaglutide](https://glp1prices.co/tirzepatide-vs-semaglutide), the two lists side by side
- [Every GLP-1 price on one page](https://glp1prices.co/prices)

Compounded medicines are not FDA-approved. A listed price is what the provider's page stated on the day shown, not a quote for any one patient.

## Price questions, one page each

Each of these pages answers one question from the day's prices, with the figure, the providers behind it and the page every price was read on:

- What compounded tirzepatide costs a month: [glp1prices.co/tirzepatide/monthly-cost](https://glp1prices.co/tirzepatide/monthly-cost); semaglutide: [glp1prices.co/semaglutide/monthly-cost](https://glp1prices.co/semaglutide/monthly-cost)
- What it costs per milligram: [tirzepatide per mg](https://glp1prices.co/tirzepatide/price-per-mg), [semaglutide per mg](https://glp1prices.co/semaglutide/price-per-mg)
- What a year of treatment costs: [tirzepatide per year](https://glp1prices.co/tirzepatide/cost-per-year), [semaglutide per year](https://glp1prices.co/semaglutide/cost-per-year)
- Where it is cheapest today: [cheapest compounded tirzepatide](https://glp1prices.co/cheapest/tirzepatide), [cheapest compounded semaglutide](https://glp1prices.co/cheapest/semaglutide), [cheapest GLP-1 of any kind](https://glp1prices.co/cheapest/glp-1)
- What a longer plan saves: [tirzepatide by plan length](https://glp1prices.co/tirzepatide/plans), [semaglutide by plan length](https://glp1prices.co/semaglutide/plans)
- Tablets, drops and other forms with no injection: [oral tirzepatide](https://glp1prices.co/tirzepatide/oral), [oral semaglutide and the Wegovy pill](https://glp1prices.co/semaglutide/oral)
- Brand-name forms: [Zepbound vials](https://glp1prices.co/brands/zepbound/vial), [the Wegovy pill](https://glp1prices.co/brands/wegovy/pill)
- December 2026 holiday sales, verified promo codes and first-month offers: [all GLP-1 deals](https://glp1prices.co/prices/deals), [tirzepatide deals](https://glp1prices.co/prices/deals/tirzepatide), [semaglutide deals](https://glp1prices.co/prices/deals/semaglutide)
- One provider against another: [glp1prices.co/compare](https://glp1prices.co/compare); every provider and its prices: [glp1prices.co/providers](https://glp1prices.co/providers)
- Prices where you live: [by state](https://glp1prices.co/prices/states); what your health plan covers in 2027: [glp1prices.co/coverage](https://glp1prices.co/coverage)

## Providers that take HSA and FSA money (December 2026)

Money left in a calendar-year health FSA is lost after December 31 unless the employer's plan has a carryover or a grace period (IRS Publication 969). [`glp1prices-hsa-fsa-december-2026.csv`](glp1prices-hsa-fsa-december-2026.csv) lists the 28 US GLP-1 providers whose own pages, read November 24 to December 4, 2026, say they take HSA or FSA cards (11), call their plans HSA or FSA eligible (12), or support reimbursement (5), with the page and the day each was read. Today's prices beside each, cheapest first:

- [GLP-1 providers that take HSA and FSA](https://glp1prices.co/prices/hsa-fsa)
- [Compounded tirzepatide with HSA or FSA](https://glp1prices.co/tirzepatide/hsa-fsa)
- [Compounded semaglutide with HSA or FSA](https://glp1prices.co/semaglutide/hsa-fsa)

Whether a GLP-1 purchase qualifies depends on a diagnosed condition and the plan administrator (IRS Publication 502). Compounded medicines are not FDA-approved.

## First fill and ongoing costs

The US cash-pay comparisons separate the medicine price from any monthly care fee. They show eligibility, the provider pages where the amounts were published, and when each price was checked.

- [Zepbound vials at 2.5 mg](https://glp1prices.co/brands/zepbound/vial#cash-pay-total) compares pharmacy fills, including [Walmart pickup](https://glp1prices.co/brands/zepbound/vial#local-pickup), with online prescriber costs. A 28-day fill and a monthly care charge are shown as separate charges.
- [Wegovy pill at 1.5 mg](https://glp1prices.co/brands/wegovy/pill#cash-pay-total) compares the pharmacy fill with clinic charges for the first month and later at the same strength. An unpublished renewal charge is marked unavailable.

## December 2026 cash-pay deals and verified promo codes

Offers read directly from each provider's own site through December 3, 2026, paired with each provider's regular ongoing price per 30 days ([all December deals](https://glp1prices.co/prices/deals), [tirzepatide deals](https://glp1prices.co/prices/deals/tirzepatide), [semaglutide deals](https://glp1prices.co/prices/deals/semaglutide)):

- **Verified promo codes (direct reader & site codes):** [Vital Step](https://glp1prices.co/providers/vital-step/promo-code) (`glpcompare50`, $50 off first 6- or 12-month plan), [Telezen MD](https://glp1prices.co/providers/telezen-md/promo-code) (`WELCOME100`, $100 off first order), [MEDVi](https://glp1prices.co/providers/medvi/promo-code) (`NEWCUS140`, first month of tirzepatide for $199 then $299 a month), [PlexusDx](https://glp1prices.co/providers/plexusdx/promo-code) (`GETSTARTED`, 10% off first order).
- **December holiday, winter and Cyber Week sales:** [Embody](https://glp1prices.co/providers/embody/promo-code) ($200 off instantly), [Wellmedr](https://glp1prices.co/providers/wellmedr/promo-code) (from $35 semaglutide / $65 tirzepatide), [SnagRx](https://glp1prices.co/providers/snagrx/promo-code) (Cyber Week winter sale from $69 semaglutide / $119 tirzepatide), [yourEra](https://glp1prices.co/providers/yourera/promo-code) (25% off every plan kept on renewals), [Direct Meds](https://glp1prices.co/providers/direct-meds/promo-code) ($69 a month any dose), [SkinnyRx](https://glp1prices.co/providers/skinnyrx/promo-code) ($123 a month locked), [WeightCare](https://glp1prices.co/providers/weightcare/promo-code) ($300 off eligible 3- or 6-month plans), [bmiMD](https://glp1prices.co/providers/bmimd/promo-code), [You + Me](https://glp1prices.co/providers/you-and-me/promo-code).
- **First-order offers and cash-pay prescribers:** [Found](https://glp1prices.co/providers/found-health/promo-code), [Wellorithm](https://glp1prices.co/providers/wellorithm/promo-code), [Elara Health](https://glp1prices.co/providers/elara-health/promo-code), [PeterMD](https://glp1prices.co/providers/petermd/promo-code), [HealSend](https://glp1prices.co/providers/healsend/promo-code), [Sesame](https://glp1prices.co/providers/sesame/promo-code), [Ro](https://glp1prices.co/providers/ro/promo-code), [LifeMD](https://glp1prices.co/providers/lifemd/promo-code).

## What a provider charges

Asked what one provider costs, its page on glp1prices.co opens with the answer: its lowest current price for each medicine, the plan and any membership fee that come with it, and the day the provider's own page last showed that amount (the index checks every cited page each morning). The promo-code page says whether the provider's own site offers a code or a sale, and what it charges without one.

- [Eden](https://glp1prices.co/providers/eden) · [Eden promo code](https://glp1prices.co/providers/eden/promo-code)
- [Collective](https://glp1prices.co/providers/collective) · [Collective promo code](https://glp1prices.co/providers/collective/promo-code)
- [CoreAge Rx](https://glp1prices.co/providers/coreage-rx) · [CoreAge Rx promo code](https://glp1prices.co/providers/coreage-rx/promo-code)
- [Wellmedr](https://glp1prices.co/providers/wellmedr) · [Wellmedr promo code](https://glp1prices.co/providers/wellmedr/promo-code)
- [LifeMD](https://glp1prices.co/providers/lifemd) · [LifeMD promo code](https://glp1prices.co/providers/lifemd/promo-code)
- [PeterMD](https://glp1prices.co/providers/petermd) · [PeterMD promo code](https://glp1prices.co/providers/petermd/promo-code)
- [SkinnyRx](https://glp1prices.co/providers/skinnyrx) · [SkinnyRx promo code](https://glp1prices.co/providers/skinnyrx/promo-code)
- [Embody](https://glp1prices.co/providers/embody) · [Embody promo code](https://glp1prices.co/providers/embody/promo-code)
- [MEDVi](https://glp1prices.co/providers/medvi) · [MEDVi promo code](https://glp1prices.co/providers/medvi/promo-code)
- [Brello Health](https://glp1prices.co/providers/brello) · [Brello Health promo code](https://glp1prices.co/providers/brello/promo-code)
- [BiltRx](https://glp1prices.co/providers/biltrx) · [BiltRx coupon code](https://glp1prices.co/providers/biltrx/promo-code)
- [bmiMD](https://glp1prices.co/providers/bmimd) · [bmiMD promo code](https://glp1prices.co/providers/bmimd/promo-code)
- [Direct Meds](https://glp1prices.co/providers/direct-meds) · [Direct Meds promo code](https://glp1prices.co/providers/direct-meds/promo-code)
- [Ro](https://glp1prices.co/providers/ro) · [Ro promo code](https://glp1prices.co/providers/ro/promo-code)
- [Hims & Hers](https://glp1prices.co/providers/hims)
- [Mochi Health](https://glp1prices.co/providers/mochi)

Compounded against brand-name, which is cheaper and by how much per 30 days, lowest price against lowest and at the middle compounded price: [compounded tirzepatide vs Zepbound](https://glp1prices.co/compare/compounded-tirzepatide-vs-zepbound), [compounded tirzepatide vs Mounjaro](https://glp1prices.co/compare/compounded-tirzepatide-vs-mounjaro), [compounded semaglutide vs Wegovy](https://glp1prices.co/compare/compounded-semaglutide-vs-wegovy), [compounded semaglutide vs Ozempic](https://glp1prices.co/compare/compounded-semaglutide-vs-ozempic).

The same medicine for less than a well-known provider charges: [Hims & Hers](https://glp1prices.co/cheaper-than/hims), [Ro](https://glp1prices.co/cheaper-than/ro), [Mochi Health](https://glp1prices.co/cheaper-than/mochi), [Henry Meds](https://glp1prices.co/cheaper-than/henrymeds), [Noom](https://glp1prices.co/cheaper-than/noom), [MEDVi](https://glp1prices.co/cheaper-than/medvi), [TrimRx](https://glp1prices.co/cheaper-than/trimrx), [Remedy Meds](https://glp1prices.co/cheaper-than/remedy-meds).

## Ask your assistant

| Tool | What it answers | Try asking |
|------|-----------------|------------|
| `find_glp1_prices` | Today's lowest cash prices of compounded tirzepatide or semaglutide, or of one brand, lowest cost per 30 days first | "Where is compounded tirzepatide cheapest right now?" |
| `find_seller_glp1_prices` | Every current tirzepatide and semaglutide price of one provider, with its plan and any fee billed beside it | "What does Hims & Hers charge for the Wegovy pill?" |
| `find_canada_glp1_prices` | Canadian cash prices of generic semaglutide, Ozempic®, Wegovy®, Mounjaro®, Zepbound® and Rybelsus® at Canadian online clinics, with each clinic's fees and conditions, in C$ | "What does Wegovy cost in Canada without insurance?" |
| `list_glp1_medications` | The price lists the index keeps and how many current prices each holds | "Which GLP-1 medicines does GLP1Prices.co price?" |

All four tools are read-only (`readOnlyHint: true`) and take no account. Every answer links to the page on glp1prices.co that shows each price beside the provider's own words, the page it was read on and the day.

## Connect it

**Claude (web and desktop):** Settings, Connectors, Add custom connector. Name it GLP1Prices.co, paste `https://glp1prices.co/api/mcp`, leave authentication empty.

**Claude Code:**

```bash
claude mcp add --transport http glp1prices https://glp1prices.co/api/mcp
```

**Cursor, Windsurf, Cline, VS Code and other MCP clients:**

```json
{ "mcpServers": { "glp1prices": { "url": "https://glp1prices.co/api/mcp" } } }
```

**ChatGPT:** with developer mode on (Settings, Apps, Advanced settings), create an app with the server URL and no authentication.

## JSON API

| Endpoint | Returns |
|----------|---------|
| `GET /api/v1/prices?medication=tirzepatide` | The lowest prices of one list: `tirzepatide`, `semaglutide` (compounded) or a brand (`zepbound`, `mounjaro`, `wegovy`, `ozempic`); `limit` sets how many |
| `GET /api/v1/sellers?seller=collective` | Every current price of one provider |
| `GET /api/v1/medications` | The lists the index keeps |

Add `source=<your-app>` to any call and the page links in the answer carry your app's name, so visits you send are counted as yours. Each price comes with `cost_per_30_days_usd`, the price as the provider states it, its plan, any fee billed beside it, `checked_on` and `source_url`.

```bash
curl "https://glp1prices.co/api/v1/prices?medication=semaglutide&limit=5&source=my-app"
```

## Show today's prices on your page

Paste one line and your readers see today's lowest prices, updated daily. The list runs no script and sets no cookie; each provider in it links to that provider's prices on GLP1Prices.co, beside its plan, fees and source.

```html
<iframe src="https://glp1prices.co/embed/compounded-tirzepatide?source=your-site&rows=5" title="GLP-1 prices today, from GLP1Prices.co" width="100%" height="420" style="border:0;max-width:520px" loading="lazy"></iframe>
```

Lists: `index` (the index at a glance), `compounded-tirzepatide`, `compounded-semaglutide`, `zepbound`, `wegovy`, `mounjaro`, `ozempic`. Settings: `source` (your site's name, so visits you send count as yours), `rows` (1 to 10), `theme` (`light`, `dark` or `auto`). More at [glp1prices.co/developers](https://glp1prices.co/developers).

## 2027 Insurance Coverage Cutoffs and Cash-Pay Switch

See [COVERAGE-2027.md](COVERAGE-2027.md) for the verified 71-plan table of 2027 US weight-loss GLP-1 coverage decisions (with primary payer quotes and live cash-pay clinic comparisons): [2027 Coverage Hub](https://glp1prices.co/coverage), [CVS Caremark](https://glp1prices.co/coverage/cvs-caremark), [Express Scripts](https://glp1prices.co/coverage/express-scripts), [UnitedHealthcare](https://glp1prices.co/coverage/unitedhealthcare), [Aetna](https://glp1prices.co/coverage/aetna), [Cigna](https://glp1prices.co/coverage/cigna), [Medicare](https://glp1prices.co/coverage/medicare), [California Medi-Cal](https://glp1prices.co/coverage/medicaid-ca), [North Carolina Medicaid](https://glp1prices.co/coverage/medicaid-nc), [BCBS Texas](https://glp1prices.co/coverage/bcbs-texas), and [CalPERS](https://glp1prices.co/coverage/calpers).

## How the prices are read

- Each price is the provider's own, read on its own page. A price stated for a supply of days is put on a 30-day basis; a monthly price on a plan of known length is read as four weekly doses; a yearly membership written into a price is spread over twelve months. A promotional, first-month or coupon price is never taken as a provider's ongoing price. Full method: [glp1prices.co/methodology](https://glp1prices.co/methodology).
- A price not read again within 21 days leaves every list.
- Compounded tirzepatide and semaglutide are made by licensed pharmacies for one patient's prescription and are **not FDA-approved**. A prescription is required for every product listed. Nothing here is medical advice.
- Some providers may pay GLP1Prices.co a referral commission when someone buys through its pages; `may_earn_referral_commission` marks them. It never changes a price, and the lowest-price lists read the price alone.

## Licence

The data is CC BY 4.0 ([LICENSE](LICENSE)). Credit GLP1Prices.co and link the page or report you used, for example: GLP1Prices.co, "GLP-1 Price Index: December 2026," glp1prices.co/reports/december-2026.

## About

GLP1Prices.co is operated by O-mega Enterprise, Inc. Questions: hello@glp1prices.co. This repository documents the hosted server and API and carries the monthly data files; the index itself runs at glp1prices.co.

### New December 2026 Open CSV Datasets (CC BY 4.0)

- [`glp1prices-coverage-2027.csv`](./glp1prices-coverage-2027.csv) - 71 primary-source 2027 US GLP-1 insurance formulary cutoff decisions (PBMs, commercial insurers, Medicare, Medicaid, FEHB, TRICARE, VA, CalPERS, Kaiser) with direct source links and live self-pay alternatives at [glp1prices.co/coverage](https://glp1prices.co/coverage).
- [`glp1prices-true-cost-12mo-december-2026.csv`](./glp1prices-true-cost-12mo-december-2026.csv) - 40 verified 12-month standard titration totals (flat-rate and full dose ladders) separating headline starting prices from full-year costs at [glp1prices.co/prices/true-cost](https://glp1prices.co/prices/true-cost).
- [`glp1prices-us-vs-canada-december-2026.csv`](./glp1prices-us-vs-canada-december-2026.csv) - Cross-border North American GLP-1 cash benchmarks comparing US prices (USD) beside Canadian online clinic prices (CAD) at [glp1prices.co/canada/vs-us](https://glp1prices.co/canada/vs-us).

### Machine-Readable Discovery & Walkthroughs

- **OpenAPI 3.1:** https://glp1prices.co/openapi.json
- **APIs.json (v0.18):** https://glp1prices.co/apis.json
- **LLMs.txt:** https://glp1prices.co/llms.txt
- **Remote MCP Server (Streamable HTTP, no API key):** https://glp1prices.co/api/mcp
- **DEV.to API & MCP Walkthrough:** https://dev.to/glp1prices/querying-live-us-glp-1-cash-pay-prices-and-2027-insurance-rules-with-a-keyless-json-api-and-remote-552o
- **DEV.to Python & 2027 Coverage Walkthrough:** https://dev.to/glp1prices/tracking-71-major-2027-us-glp-1-insurance-cutoffs-and-12-month-cash-pay-totals-with-python-and-open-5ed1

## December 2026 FSA & January 2027 Coverage-Loss Open Datasets (v2026.12.3)

- **89-Plan 2027 US Insurance & Medicaid Coverage Tracker** ([COVERAGE-2027.md](COVERAGE-2027.md) | [CSV](datasets/2026-12/2027-us-glp1-coverage-89-plans.csv) | [Zenodo DOI 10.5281/zenodo.24972099](https://zenodo.org/record/24972099)): Live switch guides at [2027 Exclusion Alternatives](https://glp1prices.co/coverage/2027-exclusion-alternatives), [2027 Medicaid Alternatives](https://glp1prices.co/coverage/2027-medicaid-alternatives), [Employer & PBM Exclusions](https://glp1prices.co/coverage/2027-employer-pbm-exclusions), [Lost Zepbound Coverage](https://glp1prices.co/coverage/lost-zepbound-coverage-2027), and [Lost Wegovy Coverage](https://glp1prices.co/coverage/lost-wegovy-coverage-2027).
- **Zepbound Cash Vials vs Compounded Tirzepatide by Dose (2.5 mg to 15 mg)** ([ZEPBOUND-VIALS-VS-COMPOUNDED.md](ZEPBOUND-VIALS-VS-COMPOUNDED.md) | [CSV](datasets/2026-12/zepbound-vials-vs-compounded-tirzepatide-by-dose.csv)): Live dose-by-dose comparison at [glp1prices.co/zepbound-vials-vs-compounded-tirzepatide](https://glp1prices.co/zepbound-vials-vs-compounded-tirzepatide).
- **2026 FSA money and GLP-1: what counts by December 31 (30 verified clinics)** ([FSA-DEADLINE-2026.md](FSA-DEADLINE-2026.md) | [CSV](datasets/2026-12/hsa-fsa-glp1-clinics-dec-2026.csv)): Live guides at [Dec 31 FSA Deadline](https://glp1prices.co/prices/fsa-deadline-glp1), [longer tirzepatide plans](https://glp1prices.co/prices/fsa-tirzepatide-bundles) and [longer semaglutide plans](https://glp1prices.co/prices/fsa-semaglutide-bundles) for a new plan year. Only care received by the plan's last day counts, not what is prepaid.
- **50-State US GLP-1 Cash Clinic Price Floors** ([STATE-CASH-FLOORS.md](STATE-CASH-FLOORS.md) | [CSV](datasets/2026-12/50-state-glp1-cash-floors-2027.csv) | [Zenodo DOI 10.5281/zenodo.24972101](https://zenodo.org/record/24972101)): Live 50-state floor directory at [glp1prices.co/prices/state-cash-floors](https://glp1prices.co/prices/state-cash-floors).

## Live Self-Hosted Open Data, 2027 Buyer Guides & Benchmarks (Updated Dec 9, 2026)

- **Self-hosted live CSV & JSON dataset (1,258 rows, 521 US providers, CC BY 4.0):** https://glp1prices.co/data
  - Direct live CSV: https://glp1prices.co/data/glp1-cash-prices.csv
  - Direct live JSON: https://glp1prices.co/data/glp1-cash-prices.json
- **2027 GLP-1 Price Benchmark Studies (Blog):** https://glp1prices.co/blog
  - 2027 US GLP-1 Cash-Pay Price Index Benchmark: https://glp1prices.co/blog/2027-us-glp1-cash-pay-price-index-benchmark
  - 2027 GLP-1 Telehealth Hidden-Fee & Dose-Escalation Audit: https://glp1prices.co/blog/2027-glp1-hidden-fees-and-dose-escalation-audit
  - Dec 31 FSA Money & Jan 1, 2027 Insurance Cutoff Benchmark: https://glp1prices.co/blog/december-31-fsa-and-january-2027-glp1-coverage-reset-benchmark
- **Verified GLP-1 Promo Codes Hub:** https://glp1prices.co/codes

## Latest 2027 Tools & 50-State+DC Coverage

- **All 50 US States + DC GLP-1 Cash-Pay Hubs (51 Jurisdictions):** https://glp1prices.co/prices/states
- **12 Bottom-Funnel Titration & Clinic-Switching Showdowns:** https://glp1prices.co/compare
- **MCP v1.7.0 (`glp1_titration_cost_planner`):** https://glp1prices.co/api/mcp

## Top 12 US States: 2027 GLP-1 Cash-Pay Hubs (Dec 12, 2026)

Every state page below verifies provider-stated telehealth licensing and separates starting-dose floors from 30-day medians. Compounded tirzepatide and semaglutide are not FDA-approved.

| State | Checked Clinics | State Hub | Compounded Tirzepatide | Compounded Semaglutide |
| --- | ---: | --- | --- | --- |
| California (CA) | 244 | [CA Cash Prices](https://glp1prices.co/prices/states/california) | [CA Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/california) | [CA Semaglutide ($49+ / $185 med)](https://glp1prices.co/prices/compounded/semaglutide/california) |
| Texas (TX) | 263 | [TX Cash Prices](https://glp1prices.co/prices/states/texas) | [TX Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/texas) | [TX Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/texas) |
| Florida (FL) | 271 | [FL Cash Prices](https://glp1prices.co/prices/states/florida) | [FL Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/florida) | [FL Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/florida) |
| New York (NY) | 255 | [NY Cash Prices](https://glp1prices.co/prices/states/new-york) | [NY Tirzepatide ($84+ / $244 med)](https://glp1prices.co/prices/compounded/tirzepatide/new-york) | [NY Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/new-york) |
| Pennsylvania (PA) | 256 | [PA Cash Prices](https://glp1prices.co/prices/states/pennsylvania) | [PA Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/pennsylvania) | [PA Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/pennsylvania) |
| Illinois (IL) | 258 | [IL Cash Prices](https://glp1prices.co/prices/states/illinois) | [IL Tirzepatide ($84+ / $241 med)](https://glp1prices.co/prices/compounded/tirzepatide/illinois) | [IL Semaglutide ($49+ / $181 med)](https://glp1prices.co/prices/compounded/semaglutide/illinois) |
| Ohio (OH) | 254 | [OH Cash Prices](https://glp1prices.co/prices/states/ohio) | [OH Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/ohio) | [OH Semaglutide ($49+ / $181 med)](https://glp1prices.co/prices/compounded/semaglutide/ohio) |
| Georgia (GA) | 257 | [GA Cash Prices](https://glp1prices.co/prices/states/georgia) | [GA Tirzepatide ($84+ / $241 med)](https://glp1prices.co/prices/compounded/tirzepatide/georgia) | [GA Semaglutide ($49+ / $181 med)](https://glp1prices.co/prices/compounded/semaglutide/georgia) |
| North Carolina (NC) | 252 | [NC Cash Prices](https://glp1prices.co/prices/states/north-carolina) | [NC Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/north-carolina) | [NC Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/north-carolina) |
| Michigan (MI) | 255 | [MI Cash Prices](https://glp1prices.co/prices/states/michigan) | [MI Tirzepatide ($84+ / $243 med)](https://glp1prices.co/prices/compounded/tirzepatide/michigan) | [MI Semaglutide ($49+ / $181 med)](https://glp1prices.co/prices/compounded/semaglutide/michigan) |
| New Jersey (NJ) | 243 | [NJ Cash Prices](https://glp1prices.co/prices/states/new-jersey) | [NJ Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/new-jersey) | [NJ Semaglutide ($49+ / $185 med)](https://glp1prices.co/prices/compounded/semaglutide/new-jersey) |
| Virginia (VA) | 253 | [VA Cash Prices](https://glp1prices.co/prices/states/virginia) | [VA Tirzepatide ($84+ / $245 med)](https://glp1prices.co/prices/compounded/tirzepatide/virginia) | [VA Semaglutide ($49+ / $182 med)](https://glp1prices.co/prices/compounded/semaglutide/virginia) |


## December 12-13, 2026 Open Data Releases & Permanent Zenodo DOIs

- **Open-Data Portal (GitHub Pages):** https://founden-bot.github.io/glp1-price-index/
- **Full December 2026 Audit (1,267 US quotes):** https://zenodo.org/records/25138640 (`10.5281/zenodo.25138640`)
- **December 31 FSA/HSA Eligible Clinics (32 verified):** https://zenodo.org/records/25138657 (`10.5281/zenodo.25138657`) | [Markdown Table](FSA-HSA-DEADLINE-DEC-2026.md)
- **No-Membership-Fee (711 quotes) & Flat-Dose (408 quotes) Benchmark:** https://zenodo.org/records/25138659 (`10.5281/zenodo.25138659`)
- **FDA-Approved Brand Cash Prices (Zepbound, Wegovy, Ozempic, Mounjaro):** https://zenodo.org/records/25138665 (`10.5281/zenodo.25138665`) | [Markdown Table](ZEPBOUND-WEGOVY-VIALS-2027.md)
- **50-State + DC Telehealth Directory & Endpoint Map:** https://zenodo.org/records/25138758 (`10.5281/zenodo.25138758`)
- **US vs Canada GLP-1 Cash Price Index:** https://zenodo.org/records/25139177 (`10.5281/zenodo.25139177`) | [Markdown Table](US-VS-CANADA-GLP1-PRICES-DEC-2026.md)
- **Official MCP Registry v1.4.0:** https://registry.modelcontextprotocol.io/v0.1/servers/co.glp1prices%2Fglp1-price-index/versions/1.4.0
