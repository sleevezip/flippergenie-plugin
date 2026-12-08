# FlipperGenie plugin

FlipperGenie keeps a reseller's secondhand inventory: purchases, stock, listing text, sales and profit. This plugin connects Claude to your FlipperGenie workspace and adds skills for resale valuation, localized marketplace listing copy, and listing quality audits.

## What it does

- **Values secondhand finds.** Ask "What is a used Nintendo Switch copy of Zelda: Breath of the Wild worth?" The skill calls FlipperGenie's `start_valuation` tool, which builds comparables searches for eBay sold and active listings, verified local marketplaces based on the workspace market profile, and Discogs for music. `check_market_prices` adds an automated sold/asking price range. Claude opens the pages with its web tools, keeps only matching items, prefers sold prices and reports an estimate with its evidence.
- **Saves and updates items with evidence.** When you ask to add a purchase or edit stock, FlipperGenie stores the estimate, notes, item specifics, and listing text in every workspace listing language (primary first), written naturally for local buyers.
- **Writes marketplace-ready listing copy.** Ask to write, rewrite, or tailor copy (`listing-writer`) for your workspace languages and target marketplaces, respecting character caps, condition scales, and policy rules without inventing measurements or claims.
- **Audits listing quality.** Ask whether an ad is good or bad (`listing-quality-audit`) to score drafts or saved items on a 100-point rubric (`audit_listing`), catch policy or filter blockers, and diagnose stalled listings before discounting or boosting.
- **Manages inventory, sales, and Trash.** Find stock, update item details, attach item photos, import spreadsheets, record already-completed sales with fees and net profit, delete items to recoverable Trash after confirmation, check totals, and download an Excel workbook.

## What the FlipperGenie MCP server can do

Every tool runs strictly inside the single FlipperGenie workspace you authorize via OAuth:

- **Read & research:** search inventory (`find_items`), view item details and history (`get_item`), build valuation search links (`start_valuation`), run an automated sold/asking price check from the workspace's monthly allowance (`check_market_prices`), score listings (`audit_listing`), summarize totals and profit (`get_summary`), inspect spreadsheet migration drafts (`get_inventory_migration`), and create short-lived private Excel download links (`get_export_link`).
- **Create, update, and import:** add purchases (`add_items`), edit item fields (`update_item`), upload and attach item photos (`prepare_item_photo_uploads`, `attach_item_photos`), record already-completed sales (`record_sale`), and stage/import historical inventory spreadsheets (`inspect_inventory_migration`, `review_inventory_migration`, `import_inventory_migration`).
- **Delete items (recoverable Trash):** move an inventory item to Trash (`delete_item`) only when you explicitly confirm deletion. Deleted items are removed from active stock and summaries and can be restored on the FlipperGenie website.
- **What it never does:** The server never publishes or posts external marketplace listings, sends emails or messages to buyers, charges or transfers payments, or changes workspace permissions or account access.

## Setup

1. Create a FlipperGenie account and workspace at https://www.flippergenie.com and enable chat access in Settings.
2. Install this plugin. In Claude chat: Customize → Plugins → Add → Add marketplace, and enter `sleevezip/flippergenie-plugin`. In Claude Code:

   ```
   /plugin install flippergenie --marketplace sleevezip/flippergenie-plugin
   ```

   Then open the plugin's Connectors tab and connect FlipperGenie. Sign in with your email code and choose Allow.

3. In a chat, try: "Add this book I bought for 2 in my workspace currency at the thrift store."

Item photos can be attached through supported Claude code-execution uploads or added on the FlipperGenie website. Full instructions: https://www.flippergenie.com/help/connect

## Privacy and support

The connector reads, updates, and deletes (to Trash) only inside the workspace you connected. It does not publish marketplace listings, send messages, charge buyers, transfer money, or modify user access permissions. Privacy policy: https://www.flippergenie.com/privacy. Support: https://www.flippergenie.com/contact
