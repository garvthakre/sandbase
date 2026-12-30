# PriceCharting Collectibles & Games Search Products API: pricing, parameters and code examples

`pricecharting/search-products` · data API · PriceCharting Collectibles & Games · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pricecharting-collectibles-games.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pricecharting%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When searching for collectibles or video game market prices by title or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pricecharting%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pricecharting%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pricecharting/search-products", "query": "super mario 64"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pricecharting/search-products', {'query': 'super mario 64'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pricecharting/search-products", {
  "query": "super mario 64"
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
	result, err := c.Run(ctx, "pricecharting/search-products", sandbase.Params{
		"query": "super mario 64",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pricecharting/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Optional sort order ('popularity', 'name', 'lowest-price', 'highest-price').  |
| `limit` | number |  | Maximum number of products to return (default 20, max 100).  |
| `query` | string | yes | Search keywords (e.g. 'super mario 64', 'charizard', 'zelda').  |
| `broad_category` | string |  | Optional category filter, one of PriceCharting's category slugs. trading-cards covers every card category. Any other value is refused with invalid_input.  |

## Details

This endpoint searches PriceCharting's catalog for video games, trading cards, comics, and other collectibles based on keywords. It requires a search query string and accepts optional parameters for broad category filtering, result sorting, and response limits. Responses return matched items with their catalog identifiers, platform names, and estimated market values across multiple conditions.

### Use cases

- Looking up current loose and boxed market values for retro video games by title.
- Finding specific product IDs to query detailed price histories in [pricecharting/get-product](get-product.md).
- Filtering collectible card searches strictly within the trading-cards category.
- Sorting search results by lowest or highest price to identify extreme value ranges for an item.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pricecharting/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "super mario 64"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `broad_category` | string | No | Optional category filter, one of PriceCharting's category slugs. trading-cards covers every card category. Any other value is refused with invalid_input. |
| `limit` | number | No | Maximum number of products to return (default 20, max 100). |
| `query` | string | Yes | Search keywords (e.g. 'super mario 64', 'charizard', 'zelda'). |
| `sort` | string | No | Optional sort order ('popularity', 'name', 'lowest-price', 'highest-price'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "products": [
    {
      "category": "video-games",
      "cib_price_usd": 127.11,
      "console_name": "Nintendo 64",
      "console_uid": null,
      "id": "3924",
      "image_url": null,
      "loose_price_usd": 45,
      "new_price_usd": 1324.55,
      "product_name": "Super Mario 64",
      "product_url": "https://www.pricecharting.com/game/3924"
    }
  ],
  "query": "super mario 64",
  "total_returned": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].id` | Unique catalog identifier string for the product. |
| `products[].product_name` | Full title or name of the item. |
| `products[].category` | Category slug for the product, such as video-games. |
| `products[].console_name` | Gaming console or hardware platform associated with the title. |
| `products[].loose_price_usd` | Estimated market price for a loose, cartridge- or disc-only item in US dollars. |
| `products[].cib_price_usd` | Estimated market price for a complete-in-box (CIB) item in US dollars. |
| `products[].new_price_usd` | Estimated market price for a brand-new, factory-sealed item in US dollars. |
| `products[].product_url` | Web URL linking directly to the product page on PriceCharting. |
| `total_returned` | Number of product entries returned in the current response. |

### Notes

- The `limit` parameter defaults to 20 and can be set up to a maximum of 100 items.
- The `broad_category` parameter only accepts valid PriceCharting category slugs (such as `video-games` or `trading-cards`); invalid slugs return an `invalid_input` error.
- When search results rely on quick search fallback, `image_url` and `console_uid` values return as null.
- Pass the `products[].id` value into [pricecharting/get-product](get-product.md) to retrieve full product details and graded price tiers.
- Data comes from PriceCharting Collectibles & Games and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pricecharting/search-products.json`](../../../catalog/models/pricecharting/search-products.json) · Store page: https://www.sandbase.ai/model/pricecharting/search-products
