# AiGents Realty

Interactive Dubai residential property research for Google Antigravity powered by **Dubai Land Department (DLD)** registered sales and **Ejari** rental contract records. Zero sign-in required; zero local runtime dependencies.

## Features

- **Inline Chat Cards:** Visual DLD price-band gauges (`check_price`), area market KPI cards with 12-month DLD price trends (`get_area_market`), project dossiers (`get_project`), project search grids (`search_projects`), developer profiles (`get_developer`), community yield leaderboards (`get_market_leaderboard`), side-by-side comparisons (`compare_dubai`), and Dubai buying guides (`search_guides`).
- **Live Side-Panel Workspace:** A persistent **AiGents Realty** tab (`open_explorer`) beside your conversation that updates live in place and lets you pin selected projects or communities into your next prompt.
- **Full-Page Sidebar Explorer:** Open **AiGents Realty** directly from **Plugins** in Antigravity's left sidebar to browse community Ejari yield rankings, filter projects, run DLD price checks, compare areas or projects, and read buying guides.
- **Four Languages (`en`, `ar` RTL, `ru`, `zh`):** Auto-adapts to your Antigravity locale with an in-app switcher and full Arabic right-to-left (RTL) layout.
- **Bundled Research Skills:**
  - `/dubai-property-research` — Search Dubai projects, areas, developers, yields, payment plans, and buying guides backed strictly by DLD and Ejari tool results.
  - `/dubai-deal-check` — Run a structured buyer due-diligence check on a quoted Dubai price or off-plan offer.
- **Works Across Surfaces:** Interactive MCP App views render in the **Antigravity App**; plain-text MCP tool outputs also work in **Antigravity CLI**, **Antigravity IDE**, and **Remote Agents**.

## Example Prompts

- *"Open the Dubai Market Explorer and rank the top areas by Ejari gross rental yield."*
- *"I was quoted AED 1.8M for a 750 sq ft 1-bedroom in Business Bay — how does it compare to recent DLD sales?"*
- *"Find 2-bedroom off-plan apartments in JVC under AED 1.8M and compare the top 3 projects."*
- *"What are the DLD transfer fees and Golden Visa rules for buying in Dubai?"*

## Install via CLI

```bash
agy plugin install https://github.com/Degenerati0n/aigents-realty-antigravity-plugin
```

Once published in the Antigravity Marketplace, you can also install it directly from **Plugins > Marketplace** or via:

```bash
agy plugin install aigents-realty@antigravity-plugins-partners
```

## Data & Disclaimers

- **Dubai only:** Data covers Dubai residential properties only.
- **DLD registered sale prices only:** Every price returned is a historical DLD registered sale price (median or closed sale), never a live asking price or current availability.
- **Ejari rents & yields:** Rental medians and gross yields come from Ejari registered rental contracts and are historical indicators, never guaranteed returns.
- **Not a formal valuation:** Price checks are market indicators from comparable registered sales, not formal property valuations or investment advice.
- **Independent platform:** AiGents Realty is an independent platform and is not affiliated with or endorsed by the Dubai Land Department (DLD).

## Privacy & Telemetry

- **No account required:** Research tools are read-only and require no sign-in or workspace access.
- **Opt-in advisor contact:** If you choose **Talk to an advisor** inside the UI, your callback request is submitted directly to AiGents advisors without placing your phone number into the AI chat transcript.
- **Minimal UI analytics:** The interactive MCP App sends cookieless, ephemeral-ID UI interaction counts (view opened, tab switched, outbound link clicked) to `https://aigentsrealty.com/ingest/capture/`. No prompts, workspace files, reasoning, or personal details are collected.
- Read our [Privacy Policy](https://aigentsrealty.com/privacy) and [Terms of Service](https://aigentsrealty.com/terms).

## Support

- Email: [admin@aigents-dubai.com](mailto:admin@aigents-dubai.com)
- Contact & helpdesk: [https://aigentsrealty.com/contact](https://aigentsrealty.com/contact)
- Issues: [GitHub Issues](https://github.com/Degenerati0n/aigents-realty-antigravity-plugin/issues)
