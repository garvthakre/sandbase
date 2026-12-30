# PriceCharting Collectibles & Games Get Product API: pricing, parameters and code examples

`pricecharting/get-product` · data API · PriceCharting Collectibles & Games · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pricecharting-collectibles-games.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pricecharting%2Fget-product#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Look up condition-specific market values and item metadata for video games and collectibles from PriceCharting using a product ID or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pricecharting%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pricecharting%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pricecharting/get-product", "id": "3924"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pricecharting/get-product', {'id': '3924'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pricecharting/get-product", {
  "id": "3924"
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
	result, err := c.Run(ctx, "pricecharting/get-product", sandbase.Params{
		"id": "3924",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pricecharting/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Numeric PriceCharting product ID (e.g. '3924') or full https://www.pricecharting.com/game/... URL.  |

## Details

This API returns condition-specific market values and basic metadata for video games and collectibles tracked by PriceCharting. It requires a single identifier provided as either a numeric product ID or a full PriceCharting game URL.

### Use cases

- Valuing an item in a specific condition such as complete-in-box (CIB) or loose.
- Estimating the replacement value of individual game components like the box or manual.
- Retrieving graded and sealed market prices for high-end collectible inventory.
- Displaying up-to-date market prices on a collection tracking dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pricecharting/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "3924"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Numeric PriceCharting product ID (e.g. '3924') or full https://www.pricecharting.com/game/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "box_only_price_usd": 40.27,
  "cib_price_usd": 127.11,
  "console_name": "Nintendo 64",
  "graded_price_usd": 18594,
  "loose_price_usd": 45,
  "manual_only_price_usd": 9.88,
  "new_price_usd": 1324.55,
  "product_name": "Super Mario 64",
  "product_url": "https://www.pricecharting.com/game/nintendo-64/super-mario-64"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_name` | The standard name of the game or collectible title. |
| `console_name` | The platform or console the item was released on. |
| `loose_price_usd` | Estimated market price for a loose cartridge or disc without packaging, in US dollars. |
| `cib_price_usd` | Estimated market price for a complete-in-box item containing the game, box, and manual, in US dollars. |
| `new_price_usd` | Estimated market price for a factory-sealed, unused copy, in US dollars. |
| `graded_price_usd` | Estimated market price for a professionally graded and authenticated copy, in US dollars. |
| `box_only_price_usd` | Estimated market price for the original packaging only, excluding the game and manual, in US dollars. |
| `manual_only_price_usd` | Estimated market price for the instruction manual only, in US dollars. |
| `product_url` | The canonical PriceCharting URL for the product page. |

### Notes

- The `id` parameter accepts either a string containing the numeric product identifier (e.g., '3924') or the full canonical URL (e.g., 'https://www.pricecharting.com/game/...').
- If you do not have a product ID or direct URL, use [pricecharting/search-products](search-products.md) to look up items by title.
- All monetary values are represented as numbers formatted in US dollars (USD).
- Data comes from PriceCharting Collectibles & Games and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pricecharting/get-product.json`](../../../catalog/models/pricecharting/get-product.json) · Store page: https://www.sandbase.ai/model/pricecharting/get-product
