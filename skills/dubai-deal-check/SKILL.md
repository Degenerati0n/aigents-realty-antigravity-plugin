---
name: dubai-deal-check
description: Run a structured Dubai real estate buyer due-diligence check combining a DLD price check, project dossier, area market & Ejari yield context, developer track record, and relevant buying guides. Use when a user shares a broker quote, asks whether a Dubai deal is fair, or wants a full evaluation of a specific Dubai project or off-plan offer.
---

# Dubai Deal & Price Due Diligence (AiGents Realty)

When a user asks whether a quoted Dubai property price is fair or wants to evaluate a specific project/offer, run a focused, non-repetitive DLD evidence check using AiGents Realty's MCP tools.

## Tool Economy & Anti-Repetition Rules

Every focused tool renders an interactive inline card in Antigravity, so keep tool calls lean (usually **1–2 calls per turn**):

1. **Call `check_price` ONCE per quote:**
   - Pass `area`, `price_aed`, and whenever provided: `size_sqft`, `bedrooms`, `building`, `property_type`, and `status` (`off_plan` / `ready`).
   - **Never fan out multiple `check_price` calls (`any`, `ready`, `off_plan`) in the same turn.** When `status` is omitted or `any`, `check_price` automatically returns `segment_breakdown` (`ready` and `off_plan`) inside that single card with an in-card switcher.
   - If the user did not supply `size_sqft`, still call `check_price` once and ask for the unit size in sq ft.
2. **Call `get_project` ONLY when a specific building or project is named:**
   - Check `handover_status` (flag `"overdue"` immediately with `handover_note` and `dld_percent_completed` if present), `dld_sales_by_unit`, `recent_sales`, and `payment_plans`.
   - Call `get_developer` only if the user asks about the developer's track record or risk.
3. **Add `get_area_market` sparingly:**
   - Include `get_area_market` only if you have not already fetched that area in this conversation and community yield/trend context meaningfully helps answer the question.
4. **Call `search_guides` on demand, not automatically:**
   - Only call `search_guides` when the user asks about DLD fees, Golden Visa, mortgages, escrow, or buying rules (do not attach an unrequested Guides card to every price check).
5. **Do not double-render inline + `open_explorer`:**
   - Never call `check_price` AND `open_explorer(view: "price_check")` in the same turn. Use `check_price` for quick checks; switch to `open_explorer` only when the user asks to browse projects, compare alternatives, or open the side-panel workspace.

## Concise Card-First Output

Because the rendered card already displays the DLD gauge, Ready/Off-Plan toggle, KPIs, trend chart, source disclaimers, and action buttons (**Talk to an advisor**, **View on AiGents**, **Open in Explorer**), **do not reprint full Markdown tables, duplicate KPI grids, or repeat WhatsApp/site CTA blocks in chat**.

Instead, write a tight **3–5 bullet executive synthesis**:
- **Verdict & Ready vs. Off-Plan Split:** State the quoted AED/sq ft (or total price if `size_sqft` is missing), `% vs median` across overall / Ready / Off-Plan segments from `segment_breakdown`, comparable sales count, and `latest_sale_date`. Note briefly that DLD registered sales are an indicator, not a formal valuation or current asking price.
- **Project / Area Takeaway (when fetched):** Call out only the decision-moving facts (e.g. overdue handover, recorded payment plan caveat, community YoY trend, or historical Ejari gross yield and its `gross_yield_basis`).
- **Missing Details & Next Step:** Ask 1–2 concrete follow-up questions (e.g. building name, unit size in sq ft, or ready vs. off-plan status) or offer to open the Explorer to compare towers. Mention advisor contact only once per conversation if relevant (never repeat WhatsApp links every turn).
