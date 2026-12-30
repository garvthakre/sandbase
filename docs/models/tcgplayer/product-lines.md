# TCGplayer US Product Lines API: pricing, parameters and code examples

`tcgplayer/product-lines` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Fproduct-lines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the product_line url name for search_products and suggest, or the product_line_id for sets.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fproduct-lines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Fproduct-lines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/product-lines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/product-lines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/product-lines", {});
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
	result, err := c.Run(ctx, "tcgplayer/product-lines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/product-lines` with the body above minus `model`.

## Details

This API returns the complete list of TCGplayer product lines, covering trading card games and accessory categories. Each entry includes the category display name, internal numeric ID, URL slug, and direct fulfillment eligibility. It takes no request parameters.

### Use cases

- Look up product_line_id values to query sets via the sets endpoint.
- Obtain url_name strings required for category filtering in search and autocomplete endpoints.
- Populate game or category selection menus in card collection applications.
- Determine which card games or product categories support TCGplayer Direct fulfillment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/product-lines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 73,
  "observed_at_ms": 1798474018288,
  "product_lines": [
    {
      "is_direct": true,
      "name": "Magic: The Gathering",
      "product_line_id": 1,
      "url_name": "magic"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of product lines returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the product line data was observed. |
| `product_lines[]` | List of available TCGplayer product lines. |
| `product_lines[].is_direct` | Boolean indicating whether items under this product line can be fulfilled via TCGplayer Direct. |
| `product_lines[].name` | Standard display name of the game or product category. |
| `product_lines[].product_line_id` | Unique numeric identifier for the product line. |
| `product_lines[].url_name` | URL-safe slug representing the product line. |

### Notes

- This endpoint requires an empty request body and returns all categories in a single unpaginated list.
- Pass product_line_id values from this endpoint to [tcgplayer/sets](sets.md) to fetch expansion sets.
- Use url_name values when filtering by category in [tcgplayer/search-products](search-products.md) or [tcgplayer/suggest](suggest.md).
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/product-lines.json`](../../../catalog/models/tcgplayer/product-lines.json) · Store page: https://www.sandbase.ai/model/tcgplayer/product-lines
