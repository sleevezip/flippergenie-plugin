# FlipperGenie plugin

Check resale prices, decide what to pay at the thrift store and track actual profit after the sale. This plugin connects Claude to your FlipperGenie workspace and adds eight skills for resale valuation, sourcing assessment, localized marketplace listing copy, listing quality audits, finishing saved listings, unsold inventory reviews and enrichment, and completed sale reconciliation.

## What it does

- **Assesses buys, channels, and offers (`sourcing-assessment`).** Ask "What can I pay for a used Switch game that sells for 35, with 5 in costs and a 12 profit target? Don't save." Uses read-only `assess_purchase` with seller-confirmed totals or breakdowns (including percentage fees), compares selling channels, and checks buyer offer floors without running a market lookup for supplied what-if scenarios or assuming automatic fee schedules.
- **Values secondhand finds and saves confirmed purchases (`resale-valuation`).** Ask "What is a used Nintendo Switch copy of Zelda: Breath of the Wild worth?" Runs `check_market_prices` once per item for a sold/asking range in your workspace currency with the matching listings, and adds `start_valuation` research (eBay, local marketplaces from the workspace market profile, and Discogs for music) when that evidence is thin. When you explicitly ask to save a purchase, stores the price paid, known facts, and the estimate with its evidence. For items you have not bought, it can keep the prices in a named price list.
- **Writes marketplace-ready listing copy (`listing-writer`).** Ask to write, rewrite, or tailor copy for your workspace languages and target marketplaces, respecting character caps, condition scales, and policy rules without inventing measurements or claims.
- **Audits listing quality (`listing-quality-audit`).** Ask whether an ad is good or bad to score drafts or saved items on a 100-point rubric (`audit_listing`), catch policy or filter blockers, and diagnose stalled listings before discounting or boosting.
- **Finishes one saved listing (`finish-listing`).** Ask to finish the listing of a saved item. The skill starts with the read-only `get_listing_gaps` tool, fills blank listing text and details that the saved item already makes clear, and then offers numbered suggestions. Reply with just a number to have one carried out. It asks for input or extra photos only when needed, never guesses facts, and runs a price check or replaces existing text only after you pick that suggestion.
- **Reviews unsold stock and markdowns (`inventory-review`).** Ask which items have been listed over 60 days or can take a 10% markdown while still meeting a minimum profit. Runs read-only `review_inventory` with no bulk edits and no automatic per-item lookups.
- **Fills gaps in unsold stock (`inventory-enrichment`).** Ask to review unsold items for verified missing details. Each run reviews up to five items by default, or up to ten on request. The skill starts with the read-only `get_enrichment_candidates` tool and shows proposals by default. It runs zero price checks unless you set a budget. Autopilot requires explicit permission and fills only fields that are still blank, with an item version check.
- **Records sales and reconciles forecasts (`sale-review`).** Record already-completed sales with actual seller-paid costs (and optional itemized actuals) via `record_sale`, compare realized profit against saved purchase forecasts, remind you of remaining platforms to delist manually, review store/category/marketplace performance via `review_sales` and `get_summary`, and export an Excel workbook on request.

## What the FlipperGenie MCP server can do

Every tool runs strictly inside the single FlipperGenie workspace you authorize via OAuth:

- **Read & research:** search inventory (`find_items`), view item details and history (`get_item`), reopen saved price lists and reuse fresh evidence (`get_price_lists`), read personal forecasting defaults (`get_seller_preferences`), estimate fees for confirmed eligible private domestic eBay sales in supported European markets (`estimate_seller_fees`), assess buy ceilings, channel proceeds, and offer floors (`assess_purchase`), build valuation search links (`start_valuation`), run an automated sold/asking price check from the workspace's monthly allowance (`check_market_prices`), score listings (`audit_listing`), find what one saved listing still needs (`get_listing_gaps`), review aged/unlisted stock and safe markdowns (`review_inventory`), find candidates with blank item fields (`get_enrichment_candidates`), review completed sales and forecast error (`review_sales`), summarize totals and profit (`get_summary`), inspect spreadsheet migration drafts (`get_inventory_migration`), and create short-lived private Excel export links (`get_export_link`).
- **Create, update, and import:** save your own sourcing defaults (`set_seller_preferences`), log general expenses (`add_expense`), record completed bundles (`record_bundle_sale`), add confirmed purchases and evenly or unevenly split lots with optional purchase forecasts (`add_items`), keep price checks in a named price list without adding inventory (`save_price_checks`), edit item fields (`update_item`), set the workspace's selling countries when the owner names them (`set_selling_countries`), upload and attach item photos (`prepare_item_photo_uploads`, `attach_item_photos`), record already-completed sales with actual total or itemized costs (`record_sale`), and stage/import historical inventory spreadsheets (`inspect_inventory_migration`, `review_inventory_migration`, `import_inventory_migration`).
- **Delete items (recoverable Trash):** move an inventory item to Trash (`delete_item`) only when you explicitly confirm deletion. Deleted items are removed from active stock and summaries and can be restored on the FlipperGenie website.
- **What it never does:** The server never publishes, revises, or delists external marketplace listings, never messages buyers, never charges or transfers payments, never buys or prints shipping labels, never assumes automatic marketplace fee schedules without seller confirmation, and never changes workspace permissions or account access.

## Scheduling enrichment

Ask Claude Cowork or ChatGPT to schedule enrichment if your client supports scheduled access to the FlipperGenie connector. Scheduled runs use review mode and zero price checks by default. To allow autopilot or price checks, explicitly authorize them for the schedule. The client owns the schedule.

## Setup

1. Add this plugin from the Claude plugin directory. Then open the plugin's Connectors tab and connect FlipperGenie. You do not need a FlipperGenie account beforehand.
2. Sign in with the code FlipperGenie emails you. If you are new, this creates your account and you set up your workspace right there. Then choose Allow.
3. Try "Resale 35, costs 5, target profit 12. What can I pay? Don’t save." Expect a maximum bid of 18, without using a price check.
4. For a live find, ask "Should I buy this for 60?" Provide model, condition and costs. Save only after buying, or keep the estimate in a price list.
5. Next time, try "Open my Saturday Finds list" or "Which three items should I focus on today?"

Item photos can be attached through supported Claude code-execution uploads or added on the FlipperGenie website. Step-by-step help is on the website's Connect help page.

## Privacy and support

The connector reads, updates, and deletes (to Trash) only inside the workspace you connected. It does not publish marketplace listings, send messages, charge buyers, transfer money, buy shipping labels, or modify user access permissions. The privacy policy and support contact are linked from this plugin's directory listing.
