# Cardmarket Magic: The Gathering price data

A [GitHub Action](.github/workflows/update-price-data.yml) downloads Cardmarket's public data files once a day and publishes them as assets on a release.

## Download

These links always point to the newest files:

| File | Contents |
| --- | --- |
| [price_guide_1.json](https://github.com/Olian04/cardmarket-mtg-price-data/releases/latest/download/price_guide_1.json) | Prices per product |
| [products_singles_1.json](https://github.com/Olian04/cardmarket-mtg-price-data/releases/latest/download/products_singles_1.json) | Single cards |
| [products_nonsingles_1.json](https://github.com/Olian04/cardmarket-mtg-price-data/releases/latest/download/products_nonsingles_1.json) | Sealed products and other non-singles |

Join prices to product names on `idProduct`.

Only the newest release is kept, so there is no price history.

## For agents

Copy this prompt to your agent:

```text
Use the Cardmarket Magic: The Gathering price data published at
https://github.com/Olian04/cardmarket-mtg-price-data

Download (follow redirects). BASE is
https://github.com/Olian04/cardmarket-mtg-price-data/releases/latest/download
  BASE/price_guide_1.json          {version, createdAt, priceGuides: [...]}
  BASE/products_singles_1.json     {version, createdAt, products: [...]}
  BASE/products_nonsingles_1.json  {version, createdAt, products: [...]}

The files are tens of megabytes. Save them to disk and query them with code;
do not read them into your context. They are refreshed about once a day and
each file has its own createdAt. Tell me the price guide's createdAt when you
quote a price.

Product fields: idProduct, name, idCategory, categoryName, idExpansion,
idMetacard, dateAdded.

Price fields: idProduct, idCategory, avg, low, trend, avg1, avg7, avg30, and
the foil variants avg-foil, low-foil, trend-foil, avg1-foil, avg7-foil,
avg30-foil. low is the lowest price, trend is Cardmarket's trend price, and
avg1, avg7 and avg30 are averages over 1, 7 and 30 days. Prices are in euros.

How to read it:
- Join prices to products on idProduct. Singles and non-singles are separate
  files with no ids in common. A few singles have no price entry.
- Any price can be null or missing. trend and trend-foil are also often 0.
  Treat null, missing and 0 as "no data", never as free.
- A name is not unique: each printing is its own idProduct, and reprinted
  cards have many. For singles, idMetacard groups the printings of a card.
- The files have no set names, set codes or collector numbers, only
  idExpansion. Do not guess which printing I mean. If it matters, show me the
  candidates with their idProduct, idExpansion, dateAdded and price.
- The price guide has no breakdown by language or condition.
- Only the latest data is published. There is no price history.
```

## Repository history

If the default branch has had no commit for 45 days, the action adds an empty one. GitHub disables scheduled workflows in inactive public repositories after 60 days.
