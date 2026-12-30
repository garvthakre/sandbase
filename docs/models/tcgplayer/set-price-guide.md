# TCGplayer US Set Price Guide API: pricing, parameters and code examples

`tcgplayer/set-price-guide` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fset-price-guide#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Whole-set pricing for a set_id from sets or the set_id of a product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fset-price-guide#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fset-price-guide#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/set-price-guide", "set_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/set-price-guide', {'set_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/set-price-guide", {
  "set_id": 10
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
	result, err := c.Run(ctx, "tcgplayer/set-price-guide", sandbase.Params{
		"set_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/set-price-guide` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rows` | number |  | Rows per call, 1-500; default 100.  |
| `offset` | number |  | Row offset; default 0.  |
| `set_id` | number | yes | setNameId from sets, product.set_id or search facets.  |
| `product_type_id` | number |  | 1 Cards (default), 25 Sealed Products.  |

## Details

This API retrieves pricing data for all products within a specific TCGplayer set, split by product condition and printing. It requires a target set identifier and optionally accepts pagination parameters and a product type filter for cards or sealed items.

### Use cases

- Auditing catalog-wide market values across an entire card expansion.
- Comparing low price versus market price across different card conditions.
- Populating set-level inventory pricing benchmarks for collection trackers.
- Tracking pricing specifically for sealed product lines within a designated set.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/set-price-guide" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"set_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Row offset; default 0. |
| `product_type_id` | number | No | 1 Cards (default), 25 Sealed Products. |
| `rows` | number | No | Rows per call, 1-500; default 100. |
| `set_id` | number | Yes | setNameId from sets, product.set_id or search facets. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "country": "US",
  "currency": "USD",
  "next_offset": 100,
  "observed_at_ms": 1798474042668,
  "offset": 0,
  "product_type_id": 1,
  "rows": [
    {
      "condition": "Heavily Played Foil",
      "game": "Magic",
      "is_supplemental": false,
      "low_price": 0.01,
      "market_price": 1.13,
      "name": "Aether Mutation",
      "number": "91",
      "printing": "Foil",
      "product_id": 8055,
      "product_type": "Cards",
      "rarity": "Uncommon",
      "sales": 0,
      "set_abbreviation": "APC",
      "set_name": "Apocalypse",
      "sku_id": 0,
      "url": "https://www.tcgplayer.com/product/8055"
    }
  ],
  "rows_requested": 100,
  "set_id": 10,
  "set_name": "Apocalypse",
  "total": 1255
}
```

### Response fields

| Field | Meaning |
|---|---|
| `set_id` | The unique numerical identifier for the set. |
| `set_name` | The plain text name of the set. |
| `total` | The total count of condition and printing pricing records available for the set. |
| `next_offset` | The offset value to pass in subsequent requests to fetch the next page of results. |
| `rows[].product_id` | The unique numerical identifier for the product. |
| `rows[].condition` | The condition, printing variant, and optional language variant of the item. |
| `rows[].market_price` | The current market price for the item condition in USD. |
| `rows[].low_price` | The lowest current listed price for the item condition in USD. |
| `rows[].rarity` | The rarity classification of the card within its set. |

### Notes

- Set IDs can be discovered using [tcgplayer/sets](sets.md).
- Use `product_type_id` set to `1` for single cards (default) or `25` for sealed products.
- Pagination is controlled using `offset` and `rows`, where `rows` accepts a value between 1 and 500 (defaults to 100).
- Product-specific details can be retrieved by passing `rows[].product_id` to [tcgplayer/product](product.md).
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/set-price-guide.json`](../../../catalog/models/tcgplayer/set-price-guide.json) · Store page: https://www.sandbase.ai/model/tcgplayer/set-price-guide
