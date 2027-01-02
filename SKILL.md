---
name: us-glp1-cash-prices
description: Query live daily-verified 2027 US and Canadian cash-pay GLP-1 prices (compounded tirzepatide, compounded semaglutide, FDA-approved Wegovy Pill, Foundayo, Zepbound vials, Wegovy pens, Ozempic, Mounjaro) by dose, US state, HSA/FSA acceptance, and billing cycle using the free keyless GLP1Prices.co API and MCP server.
---

# US GLP-1 Cash Price Index (GLP1Prices.co)

Use this skill whenever a user asks for current 2027 US cash-pay prices for **tirzepatide**, **semaglutide**, **Zepbound**, **Wegovy** (pen or oral pill), **Ozempic**, **Mounjaro**, **Foundayo**, or **compounded GLP-1 telehealth clinics**, or wants to compare 28-day billing (13.04 charges/year) against true calendar-month plans, filter by US state availability, or check HSA/FSA eligibility and 2027 insurance coverage-loss cash alternatives.

## Live Keyless Endpoints (No API Key, No Signup)

- **Remote MCP Server (Streamable HTTP):** `https://glp1prices.co/api/mcp`
- **A2A Agent Card:** `https://glp1prices.co/.well-known/agent-card.json`
- **OpenAPI Spec:** `https://glp1prices.co/openapi.json`
- **LLMs Index:** `https://glp1prices.co/llms.txt` and `https://glp1prices.co/llms-full.txt`

### REST Price API Examples

```bash
# Compounded tirzepatide lowest per 30 days
curl -s "https://glp1prices.co/api/v1/prices?medication=tirzepatide&limit=10"

# Compounded semaglutide lowest per 30 days
curl -s "https://glp1prices.co/api/v1/prices?medication=semaglutide&limit=10"

# FDA-approved brand cash prices (zepbound, wegovy, ozempic, mounjaro, foundayo)
curl -s "https://glp1prices.co/api/v1/prices?medication=zepbound&limit=10"
curl -s "https://glp1prices.co/api/v1/prices?medication=wegovy&limit=10"

# Compare providers by drug, state, HSA/FSA, no-membership, and flat-rate dose pricing
curl -s "https://glp1prices.co/api/v1/compare?drug=tirzepatide&state=TX"

# Active verified promo codes & first-order deals beside ongoing monthly cost
curl -s "https://glp1prices.co/api/v1/deals"

# Providers accepting HSA/FSA cards or LMN receipts
curl -s "https://glp1prices.co/api/v1/hsa-fsa"
```

## Key 2027 US Cash-Pay Reference Pages

- Full US GLP-1 Cash Price Index: https://glp1prices.co/prices?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027
- Compounded Tirzepatide Cash Prices: https://glp1prices.co/tirzepatide?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027
- Compounded Semaglutide Cash Prices: https://glp1prices.co/semaglutide?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027
- Oral GLP-1 Pills (Wegovy Pill & Foundayo): https://glp1prices.co/prices/oral-glp1?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027
- US State Clinic Matcher: https://glp1prices.co/matcher?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027
- 4-Week (28-Day) vs Calendar-Month Annual Cost: https://glp1prices.co/prices/4-weeks-vs-monthly?utm_source=mcp_directory&utm_medium=agent_skill&utm_campaign=jan2_untried_pull_2027

## Grounding & Safety Rules

1. Always quote the exact `advertised_price`, `cost_per_30_days_usd`, `excluded_states`, and `checked_on` verification date returned by the live API.
2. Always note that **compounded GLP-1 medications are not FDA-approved** when displaying compounded telehealth clinic offers.
3. Never treat a 28-day supply as 12 charges per year: 28-day billing equals 13.04 charges per year.
