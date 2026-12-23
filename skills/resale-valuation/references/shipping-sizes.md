# Dimensions, weight and shipping size

When preparing an item for listing, record its dimensions and packed weight as applicable.

1. **Standard media needs no research.** CD, DVD, Blu-ray, cassette and game cases are letterbox parcels. Rough packed weights: CD 130 g, DVD/Blu-ray/game 150 g, cassette 80 g. Leave their dimensions out of the description.
2. **Look up everything else.** For books, box sets, LPs and household items, search the published dimensions and weight of the exact ISBN, edition or model on publisher, retailer, manufacturer or database pages. Otherwise use measurements the user gives you. Never estimate them from photos. If nothing is verifiable, ask the user to weigh and measure, or leave the fields empty.
3. **Save them.** Put the dimensions in `specifics.dimensions` and as a `• ` line in each description. Put the packed weight in whole grams in `specifics.weight`: the item's weight plus packaging, about 30 g for a padded envelope and 150–300 g for a box. Set `specifics.shippingSize` to the smallest tier that fits. Never put shipping size or weight in the description.

| `shippingSize` | Packed limit | Vinted | Marktplaats (NL) | eBay US / USPS |
| --- | --- | --- | --- | --- |
| `letterbox` | 38 × 26 × 3 cm, 2 kg | Small up to 0.5 kg (DHL Brievenbuspakje), otherwise by weight | Brievenbuspakje (PostNL or DHL) | Large envelope only if flexible, under 0.75 in thick and 13 oz; otherwise package (rigid cases count as packages) |
| `small` | 0.5 kg | Small | PostNL klein pakket or DHL up to 3 kg | Package: Ground Advantage, or Media Mail for books and recordings |
| `medium` | 1 kg | Medium | PostNL klein pakket or DHL up to 3 kg | Package |
| `large` | 2 kg | Large | PostNL klein pakket or DHL up to 3 kg | Package |
| `largeHeavy` | 5 kg | Large & heavy | PostNL or DHL up to 10 kg | Package |
| `extraLarge` | 23 kg, standard parcel | Not offered; ship it yourself | PostNL up to 23 kg, DHL up to 20 kg (80 × 50 × 35 cm) | Package or large package |
| `oversized` | Bigger than standard parcels | Pickup only | Pickup or a courier such as Brenger | Freight or local pickup |

A 12-inch LP is too wide for a letterbox. Each carrier also has its own box limits within a tier. For example, Vinted Small allows 80 × 50 × 35 cm at DHL ServicePoint but only 35 × 25 × 10 cm at DHL Express. Tell the user when a parcel is too big for some carriers.
