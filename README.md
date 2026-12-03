# FlipperGenie plugin

FlipperGenie keeps a reseller's secondhand inventory: purchases, stock, listing text, sales and profit. This plugin connects Claude to your FlipperGenie workspace and adds skills for resale valuation, localized marketplace listing copy, and listing quality audits.

## What it does

- **Values secondhand finds.** Ask "What is this worth in my workspace’s selling markets?" The skill calls FlipperGenie's `start_valuation` tool, which builds comparables searches for eBay sold and active listings, verified local marketplaces based on the workspace market profile, and Discogs for music. Claude opens those pages with its web tools, keeps only matching items, prefers sold prices and reports an estimate with its evidence.
- **Saves items with the evidence.** When you ask to add a purchase, the estimate and a short note on sources, date and uncertainty are stored with the item, together with listing text in every workspace listing language (primary first), written naturally for local buyers.
- **Writes marketplace-ready listing copy.** Ask to write, rewrite, or tailor copy (`listing-writer`) for your workspace languages and target marketplaces, respecting character caps, condition scales, and policy rules without inventing measurements or claims.
- **Audits listing quality.** Ask whether an ad is good or bad (`listing-quality-audit`) to score drafts or saved items on a 100-point rubric, catch policy or filter blockers, and diagnose stalled listings before discounting or boosting.
- **Manages your inventory.** Find stock, correct details, record completed sales with fees, check totals and profit, and download an Excel workbook.

## Setup

1. Create a FlipperGenie account and workspace at https://www.flippergenie.com and enable chat access in Settings.
2. Install this plugin. In Claude chat: Customize → Plugins → Add → Add marketplace, and enter `sleevezip/flippergenie-plugin`. In Claude Code:

   ```
   /plugin install flippergenie --marketplace sleevezip/flippergenie-plugin
   ```

   Then open the plugin's Connectors tab and connect FlipperGenie. Sign in with your email code and choose Allow.

3. In a chat, try: "Add this book I bought for 2 in my workspace currency at the thrift store."

Item photos are added on the FlipperGenie website. Full instructions: https://www.flippergenie.com/help/connect

## Privacy and support

The connector reads and writes only the workspace you connected. It does not publish marketplace listings, charge buyers or transfer money. Privacy policy: https://www.flippergenie.com/privacy. Support: https://www.flippergenie.com/contact

## Source layout (in the FlipperGenie repository)

This repository (`sleevezip/flippergenie-plugin`) is a generated distribution mirror of FlipperGenie (`sleevezip/flippergenie`); do not edit files here directly. In the main repository, `plugin/skills/` holds the skills (`resale-valuation`, `listing-writer`, `listing-quality-audit`) and `plugin/openai-test-cases.json` holds the ChatGPT review cases. `npm run plugin:build` generates both packages into `artifacts/plugins/`, and `npm run plugin:sync-claude -- --push` syncs this repository from `main`.
