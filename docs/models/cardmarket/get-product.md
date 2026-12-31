# Cardmarket Trading Card Prices Product Details API: pricing, parameters and code examples

`cardmarket/get-product` · data API · Cardmarket Trading Card Prices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cardmarket-trading-card-prices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cardmarket%2Fget-product#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Look up the EU market price of a specific Cardmarket idProduct, for example one found with search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cardmarket%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cardmarket%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cardmarket/get-product", "game": "one-piece", "id_product": 690368}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cardmarket/get-product', {'game': 'one-piece', 'id_product': 690368})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cardmarket/get-product", {
  "game": "one-piece",
  "id_product": 690368
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "cardmarket/get-product", sandbase.Params{
		"game": "one-piece",
		"id_product": 690368,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cardmarket/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Instead of game and id_product: a Cardmarket URL carrying idProduct, e.g. https://www.cardmarket.com/Magic/Products?idProduct=9188. Name-slug product URLs are not supported.  |
| `game` | string |  | Trading card game: magic, pokemon, yugioh, one-piece, lorcana, flesh-and-blood, digimon, dragon-ball-super, star-wars-unlimited, force-of-will, riftbound, weiss-schwarz, vanguard, final-fantasy, gundam. Required with…  |
| `id_product` | number |  | Cardmarket idProduct. Required with game.  |

## Details

This endpoint returns catalog details and European market pricing metrics for an exact trading card printing or sealed item on Cardmarket. It requires either a Cardmarket product identifier with its associated game, or a direct Cardmarket product URL containing an idProduct parameter. The returned data includes current price benchmarks such as the lowest listing, overall trend, and rolling averages in EUR.

### Use cases

- Monitoring short- and medium-term price movements for specific card printings using 1-day, 7-day, and 30-day EUR averages.
- Fetching the lowest current market listing for a card after locating its product ID via search.
- Differentiating between standard and foil valuation metrics for a specific card printing.
- Validating product catalog metadata such as expansion IDs, category names, and official Cardmarket product URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cardmarket/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"game": "one-piece", "id_product": 690368}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `game` | string | No | Trading card game: magic, pokemon, yugioh, one-piece, lorcana, flesh-and-blood, digimon, dragon-ball-super, star-wars-unlimited, force-of-will, riftbound, weiss-schwarz, vanguard, final-fantasy, gundam. Required with id_product. |
| `id_product` | number | No | Cardmarket idProduct. Required with game. |
| `url` | string | No | Instead of game and id_product: a Cardmarket URL carrying idProduct, e.g. https://www.cardmarket.com/Magic/Products?idProduct=9188. Name-slug product URLs are not supported. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_created_at": "2026-12-28T10:34:43+0100",
  "category": "One Piece Single",
  "date_added": "2022-12-28 22:11:43",
  "expansion_id": 5229,
  "game": "one-piece",
  "id_product": 690368,
  "metacard_id": 415369,
  "name": "Roronoa Zoro (OP01-001)",
  "price_guide_created_at": "2026-12-28T02:41:41+0100",
  "prices": {
    "avg": 2.43,
    "avg_1d": 2.19,
    "avg_30d": 2.39,
    "avg_7d": 2.46,
    "currency": "EUR",
    "foil": {
      "avg": null,
      "avg_1d": null,
      "avg_30d": null,
      "avg_7d": null,
      "low": null,
      "trend": null
    },
    "low": 0.8,
    "trend": 2.64
  },
  "product_type": "single",
  "url": "https://www.cardmarket.com/OnePiece/Products?idProduct=690368"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id_product` | The unique numeric Cardmarket identifier for the specific card printing or sealed product. |
| `name` | The full name of the item, typically including card title and set numbering. |
| `prices.currency` | The three-letter currency code for all returned price points, represented as EUR. |
| `prices.low` | The lowest active listing price on Cardmarket in EUR. |
| `prices.trend` | The calculated Cardmarket price trend metric in EUR. |
| `prices.avg_30d` | The average selling price over the preceding 30 days in EUR. |
| `prices.foil.trend` | The calculated price trend metric in EUR for the foil version of the product, or null if unavailable. |
| `price_guide_created_at` | An ISO 8601 timestamp with timezone offset showing when the price guide export was calculated. |

### Notes

- Requests require either both `game` and `id_product`, or a `url` parameter containing the `idProduct` query string.
- Name-slug product URLs are not supported by the `url` parameter.
- To obtain valid `id_product` values, search by card name using [cardmarket/search-products](search-products.md).
- This endpoint provides aggregated price guide figures and does not return individual seller listings or available stock.
- Data comes from Cardmarket Trading Card Prices and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cardmarket/get-product.json`](../../../catalog/models/cardmarket/get-product.json) · Store page: https://www.sandbase.ai/model/cardmarket/get-product
