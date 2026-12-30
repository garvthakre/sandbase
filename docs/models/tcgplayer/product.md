# TCGplayer US Product API: pricing, parameters and code examples

`tcgplayer/product` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known productId (from search_products, suggest, set_price_guide) or a tcgplayer.com/product/{id} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/product", "product_id": 8055}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/product', {'product_id': 8055})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/product", {
  "product_id": 8055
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
	result, err := c.Run(ctx, "tcgplayer/product", sandbase.Params{
		"product_id": 8055,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://www.tcgplayer.com/product/{productId} URL; alternative to product_id.  |
| `product_id` | number |  | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}.  |

## Details

The TCGplayer US Product API retrieves details, pricing, and SKU configurations for a single product on TCGplayer. It requires either a numeric TCGplayer product ID or a direct product page URL. The response includes current market prices, listed medians, live listing counts, card metadata, and SKU-level condition breakdowns.

### Use cases

- Look up the current TCGplayer market price and lowest listing price for a single trading card or sealed item.
- Retrieve game-specific metadata such as rarity, artist, set information, and card text.
- Enumerate all available SKU combinations of condition, language, and printing for a specific product ID.
- Compare market price differences between foil and normal printings using the price points array.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 8055}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | No | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}. |
| `url` | string | No | A https://www.tcgplayer.com/product/{productId} URL; alternative to product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": {
    "#": "91",
    "Artist": "Ron Spencer",
    "Card Type": "Sorcery",
    "Description": "Return target creature to its owner’s hand. Put X 1/1 green Saproling creature tokens into play, where X is its converted mana cost.",
    "Rarity": "U"
  },
  "country": "US",
  "currency": "USD",
  "custom_attributes": {
    "cardType": [
      "Sorcery"
    ],
    "color": [
      "Blue"
    ],
    "convertedCost": "5",
    "description": "Return target creature to its owner’s hand. Put X 1/1 green Saproling creature tokens into play, where X is its converted mana cost.",
    "flavorText": "",
    "formats": null,
    "fullType": "Sorcery",
    "number": "91",
    "power": null,
    "powerNumber": null,
    "rarityDbName": "U",
    "releaseDate": "2001-06-04T00:00:00Z",
    "toughness": null,
    "toughnessNumber": null
  },
  "custom_listing_count": 0,
  "description": "Return target creature to its owner’s hand. Put X 1/1 green Saproling creature tokens into play, where X is its converted mana cost.",
  "detail_note": null,
  "foil_only": false,
  "image_count": 1,
  "image_url": "https://tcgplayer-cdn.tcgplayer.com/product/8055_in_1000x1000.jpg",
  "listing_count": 500,
  "lowest_price": 0.01,
  "lowest_price_with_shipping": 0.08,
  "market_price": 0.23,
  "max_fulfillable_quantity": 255,
  "median_price": 0.3,
  "name": "Aether Mutation",
  "normal_only": false,
  "number": "91",
  "observed_at_ms": 1798477180054,
  "price_points": [
    {
      "buylist_market_price": null,
      "listed_median_price": 0.3,
      "market_price": 0.23,
      "printing": "Normal"
    }
  ],
  "product_id": 8055,
  "product_line_id": 1,
  "product_line_name": "Magic: The Gathering",
  "product_line_url_name": "Magic",
  "product_type_id": 1,
  "product_type_name": "Cards",
  "rarity": "Uncommon",
  "release_date": "2001-06-04T00:00:00Z",
  "sealed": false,
  "seller_count": 371,
  "set_code": "APC",
  "set_id": 10,
  "set_name": "Apocalypse",
  "set_url_name": "Apocalypse",
  "skus": [
    {
      "calculated_at": null,
      "condition": "Near Mint",
      "highest_price": null,
      "language": "Chinese (S)",
      "lowest_price": null,
      "market_price": null,
      "price_count": null,
      "printing": "Normal",
      "sku_id": 2326567
    }
  ],
  "url": "https://www.tcgplayer.com/product/8055"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique numerical identifier for the product on TCGplayer. |
| `market_price` | The calculated TCGplayer market price for the item in USD. |
| `lowest_price_with_shipping` | The lowest active listing price including the base shipping cost, denominated in USD. |
| `listing_count` | The total number of active seller listings available for this product. |
| `price_points[].printing` | The printing style for this price summary, such as Normal or Foil. |
| `price_points[].market_price` | The current market price in USD specific to this printing variant. |
| `skus[].sku_id` | The unique numeric identifier for a specific combination of condition, language, and printing. |
| `skus[].condition` | The physical condition grade for the SKU, such as Near Mint or Lightly Played. |
| `custom_attributes.releaseDate` | The official product release date formatted as an ISO 8601 timestamp. |

### Notes

- Provide either `product_id` as an integer or `url` as a full TCGplayer product URL; only one identifier is needed per request.
- To view active individual seller offers for this product, use the [tcgplayer/listings](listings.md) endpoint.
- For historical pricing trends or completed order transactions rather than live summary rates, consult [tcgplayer/price-history](price-history.md) or [tcgplayer/recent-sales](recent-sales.md).
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/product.json`](../../../catalog/models/tcgplayer/product.json) · Store page: https://www.sandbase.ai/model/tcgplayer/product
