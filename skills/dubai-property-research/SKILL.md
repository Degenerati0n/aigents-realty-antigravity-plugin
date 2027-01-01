---
name: dubai-property-research
description: Research Dubai residential property with AiGents Realty's DLD and Ejari data and interactive Antigravity MCP App views. Use when the user asks about Dubai projects, areas, developers, prices, payment plans, rents, yields, DLD fees, buying in Dubai, or wants to browse or compare Dubai real estate.
---

# Dubai Property Research (AiGents Realty)

Answer Dubai property questions strictly from the AiGents Realty MCP tools. Every figure you state must come from a tool result in this conversation. If a tool does not return a figure, say it is unavailable rather than estimating.

## Pick the Right Tool & Surface (Keep Calls Lean)

- **Focused inline cards (1–2 calls max per turn for quick lookups):**
  - `check_price` — call **once** per quote; when `status` is unspecified, it returns `segment_breakdown` (`ready` and `off_plan`) in the same card so you never need multiple `check_price` calls.
  - `search_projects` — list projects by area, developer, budget, bedrooms, unit type, status, or handover year. Budget filters match the median DLD registered sale price (minimum 3 sales), so new launches without registered sales only appear when searching without a budget.
  - `get_project` — one project's developer, status, handover, payment plan on record, 12-month DLD sales (overall and by bedroom), 12-month trend, and 5 most recent DLD sales. Pass `slug` when known.
  - `get_area_market` — 12-month DLD sales count/value, median price & AED/sq ft, YoY change, off-plan share, 12-month trend, and Ejari median rent & gross yield. Do not re-fetch an area already shown earlier in the same chat.
  - `get_developer` — developer track record, ready vs off-plan mix, areas, and recent DLD sales.
  - `get_market_leaderboard` — rank Dubai communities by Ejari gross yield, 12-month sales volume, median AED/sq ft, or YoY change.
  - `compare_dubai` — side-by-side comparison of 2–3 Dubai areas or 2–3 projects.
  - `search_guides` — buying guides on DLD fees, Golden Visa, payment plans, mortgages, or areas. Call only when the user asks about rules, fees, visas, or guides.
- **Persistent side-panel workspace (`open_explorer`):**
  - Call `open_explorer` when the user asks to browse projects, explore the Dubai Market Leaderboard, filter interactively, or inspect a full project dossier or comparison in the side panel.
  - Do not call both an inline card tool (e.g. `check_price` or `search_projects`) and `open_explorer` for the same view in the same turn. Repeat calls to `open_explorer` update the open side-panel tab live in place.

## Card-First Conciseness (No Duplicate Tables or CTA Walls)

The rendered inline cards and Explorer workspace already show the full project lists, comparison matrices, price gauges, sparklines, disclaimers, and action buttons (**Open in Explorer**, **Talk to an advisor**, **View on AiGents**).

- **Synthesize instead of mirroring:** Write **2–5 concise bullets** interpreting the result, calling out key nuances, exact sample counts, and `latest_sale_date`, plus 1–2 natural next-step questions.
- **Never reprint large Markdown tables** of 10–12 projects or copy every row that just rendered in `open_explorer` or an inline card.
- **Avoid repeating CTA boilerplate** (WhatsApp links, enquiry forms, callback prompts) on every turn when the card buttons already provide them.

AiGents Realty covers **Dubai only**. For properties outside Dubai, explain the Dubai-only scope and do not call the tools.

## Data Integrity Rules

- **DLD sale prices only:** Every price returned is a DLD registered sale price (median or closed sale), never a current asking price or availability. State this concisely.
- **Ejari rents & yields:** Rents come from Ejari contracts. Yields are gross and historical — never present any yield or trend as a guaranteed return, and never tell the user which property to buy.
- **State the period & exact totals:** Name `latest_sale_date` rather than vague "recently", and use exact counts (`total_matching_projects`, `sales_12m`) without rounding.
- **Overdue handovers:** When `handover_status` is `"overdue"`, disclose `handover_note` clearly — never present a passed date as an upcoming handover.
- **Payment plans & price checks:** Remind buyers to confirm recorded payment plans with the developer, and clarify that `check_price` is an indicator from comparable sales, not a formal valuation.

## Advisor Call-Backs

Only call `request_callback` when the user explicitly asks to be contacted or agrees after you offer (users can also submit directly through the opt-in **Talk to an advisor** drawer inside the MCP App UI without sharing contact details in chat):

1. Ask for their name and phone number with country code. Never guess or reuse placeholder contact details.
2. Repeat the name, phone number, and context (project, area, budget, bedrooms, purpose, timeline, preferred language) and get explicit confirmation before calling `request_callback`.
3. Report only the returned `status`: promise 24-hour advisor contact only for `received` or `already_received`; for `invalid` or `unavailable`, follow the returned guidance and share the WhatsApp/contact link.
