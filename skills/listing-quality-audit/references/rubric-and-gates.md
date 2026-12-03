# 100-Point Ad Quality Scoring Rubric & Hard Gates

**Checked:** 2026-12-03. Weights reflect filter-gating impact, policy-takedown risk, SNAD/INAD dispute cost, and evidence strength. Never assume a marketplace is free or apply another country's fee schedule; verify live fees per market.

## 1. Scoring Matrix

Score each applicable criterion from `0.0` to `1.0`, multiply by `Weight`, sum earned points, and normalize: `Final Score = round((Earned / ApplicableMax) * 100)`. Raw weights sum to `110` so inapplicable items drop out cleanly.

| # | Criterion | Pass / Scoring Criteria | Weight | Check Mode |
| :-: | :--- | :--- | :-: | :--- |
| 1 | **Title fit & clarity** | Within target cap (`0` if over cap: FlipperGenie saved/Marktplaats/2dehands 60, Kleinanzeigen 65, eBay 80, Vinted 100 with core words in first 40–60, Etsy 140) and concise without filler. Never penalize concise saved titles like `Main title – Author`. | 6 | Deterministic |
| 2 | **Title keyword order** | Core identifier (`creator`/brand + model/title/item type) appears in the first 40 chars, plus key distinguishing variant/attribute when applicable to the target draft. | 8 | Deterministic |
| 3 | **Title hygiene `[GATE]`** | No ALL CAPS spam (>1 of 3 words), no repeated `!!!`, no gimmicks (`L@@K`, `WOW`, `must see`, `cheap`, `free shipping`, `on sale`), no duplicate words, **no unrelated brand names** (`like`, `inspired`, `similar`, `replica`), and not over the target title cap. | 6 | Deterministic |
| 4 | **Photo count `[GATE]`** | **`photoCount === 0` = Hard Gate Fail (`Blocked`).** Full credit: apparel `≥5` (ideal 6–8), electronics/home `≥6` (ideal 8–12); heavy penalty for 1–2 photos. | 12 | Deterministic |
| 5 | **Photo technical `[GATE]`** | Long side `≥1600 px` (fail `<500 px` on eBay); no borders, text overlays, or watermarks; **no cover collage on Vinted**; **not a stock/catalog photo** (stock primary allowed on eBay only for books/movies/music/games; banned on Vinted). | 8 | Hybrid (Meta + Vision) |
| 6 | **Cover photo quality** | Whole item visible, single item (or whole bundle), sharp, daylight, uncluttered neutral background. | 6 | Vision |
| 7 | **Proof & flaw angles** | Apparel: brand, size, and care/material tags; shoes: soles + rear heels; bags: base, 4 corners, lining, serial/date code; electronics: powered-on/test screen; **close-up photo for every flaw named in text**. | 6 | Vision |
| 8 | **Core specifics `[GATE]`** | Ratio of category-applicable specifics filled. **Gate fail** if `condition` is missing; or `creator` is missing on media (`Book`, `CD`, `Vinyl`, `Cassette`, `DVD`, `Blu-ray`, `Game`); or `specifics.brand` is missing on brand-bearing non-media categories unless explicitly unbranded/handmade; or `specifics.size` is missing on apparel/shoes. | 14 | Deterministic |
| 9 | **Attribute-text consistency** | Brand/`creator`, model/reference, size (and country scale), and colour match across title, `specifics`, `description`, `conditionNote`, and visible tags. Zero contradictions. | 5 | Hybrid |
| 10 | **Condition grade validity** | Valid FlipperGenie `condition` (`New/sealed`, `Like new`, `Very good`, `Good`, `Fair`, `Poor`) or target-marketplace grade; **flag contradiction** if a high grade appears alongside defect words (Section 3). | 8 | Deterministic |
| 11 | **Condition note quality** | Non-empty; names concrete wear/flaws (type + location) and testing limits, or states *"No visible flaws found"*; penalize bare *"Good condition"* or blanket AI disclaimers. | 6 | Deterministic / LLM |
| 12 | **Measurements / key specs** | Apparel: `≥2` flat-lay measurements (`cm`) + tagged size & country scale; shoes: insole `cm`; books/home/furniture: verified `L×W×H` (skip dimensions for standard CD/DVD/Blu-ray/cassette/game cases); electronics: storage/battery/shutter; media: edition/pressing/region. | 6 | Deterministic |
| 13 | **Copy structure** | Evaluate `description + conditionNote` together for saved items (flaws/repairs/odours belong in `conditionNote`). Plain text, soft range `40–250` words (`≤650` chars on Wallapop), line breaks / `• ` bullets, key facts in **first 160 chars** (local classifieds snippet); omits price/shipping terms in saved description. | 6 | Deterministic |
| 14 | **Policy compliance `[GATE]`** | Zero URLs, emails, phone numbers, `WhatsApp`/`Instagram` handles, other marketplace names, verified prohibited/safety-banned items, Etsy ivory (any age) or <20-yr vintage claims, or "no returns/warranty" boilerplate on commercial EU distance sales. | 5 | Deterministic |
| 15 | **Price & shipping ready** | Asking price > 0 and plausible vs. `estResale` / `suggestedListPrice` (warn if >20% above target or missing researched comps); `specifics.shippingSize` / `specifics.weight` populated and suitable for target carriers. | 4 | Deterministic |
| 16 | **Category specificity** | Saved FlipperGenie item: `category !== "Other"` and non-empty specific `itemType`. Pasted marketplace draft: specific leaf category selected rather than generic *"Other"*. | 4 | Deterministic |

## 2. Grading Bands, Hard Gate Override & Provisional Verdicts

- **Hard Gate Override (checked first):** If **any `[GATE]` criterion (3, 4 at `0` photos, 5, 8, or 14)** fails, **cap the score at `≤60` AND force the verdict to `Blocked`** (never `Weak`, `Good`, or `Publish-ready`).
- **Provisional Verdicts (when `photoCount > 0` and image pixels are uninspected):** If no checked gate failed, mark Criteria 5–7 as `Unverified (photos not inspected)`, exclude their 20 points from `ApplicableMax`, and assign a band-matched provisional verdict:
  - **90–100:** `Provisional — Text-ready (photos unverified)` *(never unqualified `Publish-ready`)*
  - **70–89:** `Provisional — Good (photos unverified)`
  - **50–69:** `Provisional — Weak (photos unverified)`
  - **<50:** `Blocked`
- **Standard Bands (when no gate failed and photos are verified):**
  - **90–100 — Publish-ready:** Clean retrieval, trust, and compliance.
  - **70–89 — Good:** Solid listing with 1–3 targeted quick fixes.
  - **50–69 — Weak:** Significant visibility gap or return risk; fix before posting or boosting.
  - **<50 — Blocked / Rewrite:** Major missing fields or weak copy; rewrite before listing.

## 3. Condition-vs-Flaw Contradiction Triggers

Flag Criterion 10 only when a high condition grade (`New/sealed`, `Like new`, `Very good`, `New with tags`, `New without tags`, `Pre-owned - Excellent`, `Nieuw`, `Zo goed als nieuw`, `Neu`, `Wie neu`, `Sehr gut`, `Neuf`, `Comme neuf`, `Très bon état`) appears alongside an **affirmative** defect assertion — **exclude negated disclosures** (e.g. EN `no` / `without` / `free of`, NL `geen` / `zonder`, DE `keine` / `kein` / `ohne`, FR `aucun` / `aucune` / `sans` / `pas de`, such as `"No stains, holes or odour"`):
- **EN:** stain, hole, pinhole, moth, tear, rip, crack, chip, heavy pilling, peeling, flaking, delamination, crumbling, odour/smell/smoke, broken, faulty, missing parts, repaired.
- **NL:** vlek, gat, gaatje, scheur, barst, chip, pilling, schilfert, geur/rook, kapot, defect, mist/ontbreekt, gerepareerd.
- **DE:** Fleck, Loch, Riss, Sprung, Pilling, blättert ab, Geruch/Rauch, defekt, kaputt, fehlt, repariert.
- **FR:** tache, trou, déchirure, fissure, bouloches, s'écaille, odeur/fumée, cassé, défectueux, manquant, réparé.

## 4. Platform Policy Reminders (Verify Live Terms Before Acting)

- **Vinted:** Delete-and-relist and unauthorized external bots/scrapers are prohibited; check default bundle discounts on new accounts; follow strict rigid-box packaging standards on fragile/high-value shipments and check platform carrier compensation limits.
- **eBay:** Blank required/recommended specifics drop listings from sidebar filters; Money Back Guarantee overrides "no returns" for not-as-described claims; verify seller fees for the user's registration country before quoting margins.
- **Local classifieds (`Marktplaats`, `2dehands`, `Kleinanzeigen`, `Leboncoin`, `Wallapop`):** Keep payment and chat inside the platform; check country-specific buyer-protection and shipping integrations rather than assuming parity across borders.
- **Specialist venues (`Etsy`, `Vestiaire Collective`, `Catawiki`):** Etsy enforces strict 20+ year vintage eligibility and bans ivory regardless of age; Vestiaire prohibits fast-fashion brands and live fee previews should be checked before listing; Catawiki expert estimates are not guaranteed sale prices.
