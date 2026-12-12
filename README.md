# FlipperGenie plugin

FlipperGenie keeps a reseller's secondhand inventory: purchases, stock, listing text, sales and profit. This plugin connects Claude to your FlipperGenie workspace and adds six skills for resale valuation, sourcing assessment, localized marketplace listing copy, listing quality audits, unsold inventory reviews, and completed sale reconciliation.

## What it does

- **Assesses buys, channels, and offers (`sourcing-assessment`).** Ask "What can I pay for a used Switch game that sells for 35, with 5 in costs and a 12 profit target? Don't save." Uses read-only `assess_purchase` with seller-confirmed totals or breakdowns (including percentage fees), compares selling channels, and checks buyer offer floors without running a market lookup for supplied what-if scenarios or assuming automatic fee schedules.
- **Values secondhand finds and saves confirmed purchases (`resale-valuation`).** Ask "What is a used Nintendo Switch copy of Zelda: Breath of the Wild worth?" Calls `start_valuation` for comparables searches (eBay sold and active listings, verified local marketplaces from the workspace market profile, and Discogs for music) plus `check_market_prices` once per item for an automated sold/asking range. When you explicitly ask to save a purchase, stores verified specifics, optional purchase forecast data, evidence, and localized listing text.
- **Writes marketplace-ready listing copy (`listing-writer`).** Ask to write, rewrite, or tailor copy for your workspace languages and target marketplaces, respecting character caps, condition scales, and policy rules without inventing measurements or claims.
- **Audits listing quality (`listing-quality-audit`).** Ask whether an ad is good or bad to score drafts or saved items on a 100-point rubric (`audit_listing`), catch policy or filter blockers, and diagnose stalled listings before discounting or boosting.
- **Reviews unsold stock and markdowns (`inventory-review`).** Ask which items have been listed over 60 days or can take a 10% markdown while still meeting a minimum profit. Runs read-only `review_inventory` with no bulk edits and no automatic per-item lookups.
- **Records sales and reconciles forecasts (`sale-review`).** Record already-completed sales with actual seller-paid costs (and optional itemized actuals) via `record_sale`, compare realized profit against saved purchase forecasts, remind you of remaining platforms to delist manually, review store/category/marketplace performance via `review_sales` and `get_summary`, and export an Excel workbook on request.

## What the FlipperGenie MCP server can do

Every tool runs strictly inside the single FlipperGenie workspace you authorize via OAuth:

- **Read & research:** search inventory (`find_items`), view item details and history (`get_item`), assess buy ceilings, channel proceeds, and offer floors (`assess_purchase`), build valuation search links (`start_valuation`), run an automated sold/asking price check from the workspace's monthly allowance (`check_market_prices`), score listings (`audit_listing`), review aged/unlisted stock and safe markdowns (`review_inventory`), review completed sales and forecast error (`review_sales`), summarize totals and profit (`get_summary`), inspect spreadsheet migration drafts (`get_inventory_migration`), and create short-lived private Excel export links (`get_export_link`).
- **Create, update, and import:** add confirmed purchases with optional purchase forecasts (`add_items`), edit item fields (`update_item`), upload and attach item photos (`prepare_item_photo_uploads`, `attach_item_photos`), record already-completed sales with actual total or itemized costs (`record_sale`), and stage/import historical inventory spreadsheets (`inspect_inventory_migration`, `review_inventory_migration`, `import_inventory_migration`).
- **Delete items (recoverable Trash):** move an inventory item to Trash (`delete_item`) only when you explicitly confirm deletion. Deleted items are removed from active stock and summaries and can be restored on the FlipperGenie website.
- **What it never does:** The server never publishes, revises, or delists external marketplace listings, never messages buyers, never charges or transfers payments, never buys or prints shipping labels, never assumes automatic marketplace fee schedules without seller confirmation, never runs scheduled background reviews, and never changes workspace permissions or account access.

## Setup

1. Create a FlipperGenie account and workspace at https://www.flippergenie.com and enable chat access in Settings.
2. Install this plugin. In Claude chat: Customize → Plugins → Add → Add marketplace, and enter `sleevezip/flippergenie-plugin`. In Claude Code:

   ```
   /plugin install flippergenie --marketplace sleevezip/flippergenie-plugin
   ```

   Then open the plugin's Connectors tab and connect FlipperGenie. Sign in with your email code and choose Allow.

3. In a chat, try: "What can I pay for a used Switch game that sells for 35, with 5 in costs and a 12 profit target? Don't save." or "Add this book I bought for 2 in my workspace currency at the thrift store."

Item photos can be attached through supported Claude code-execution uploads or added on the FlipperGenie website. Full instructions: https://www.flippergenie.com/help/connect

## Privacy and support

The connector reads, updates, and deletes (to Trash) only inside the workspace you connected. It does not publish marketplace listings, send messages, charge buyers, transfer money, buy shipping labels, run scheduled background jobs, or modify user access permissions. Privacy policy: https://www.flippergenie.com/privacy. Support: https://www.flippergenie.com/contact
