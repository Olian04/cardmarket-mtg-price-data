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

## Repository history

If the default branch has had no commit for 45 days, the action adds an empty one. GitHub disables scheduled workflows in inactive public repositories after 60 days.
