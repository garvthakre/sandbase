# Steel City Collectibles Related Products API: pricing, parameters and code examples

`steelcitycollectibles/related-products` · data API · Steel City Collectibles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steel-city-collectibles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steelcitycollectibles%2Frelated-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_product or a listing, with the numeric product `id`, to find the case/box/pack siblings and similar products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Frelated-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steelcitycollectibles%2Frelated-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steelcitycollectibles/related-products", "product_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steelcitycollectibles/related-products', {'product_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steelcitycollectibles/related-products", {
  "product_id": 10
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
	result, err := c.Run(ctx, "steelcitycollectibles/related-products", sandbase.Params{
		"product_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steelcitycollectibles/related-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_id` | number | yes | Numeric product id (`id` of a card or of get_product).  |

## Details

This API retrieves related product recommendations associated with a specific item on Steel City Collectibles, such as pack, box, and case variations or similar trading card sets. It requires a single numeric product ID as input. The response provides a list of recommended product cards along with item counts and retrieval metadata.

### Use cases

- Locate different packaging tiers such as cases or individual packs for a specific hobby box.
- Populate 'You May Also Like' cross-sell carousels on product detail pages.
- Discover complementary card releases and memorabilia related to a target product.
- Audit sibling SKUs to monitor availability across related inventory lines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steelcitycollectibles/related-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | number | Yes | Numeric product id (`id` of a card or of get_product). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "observed_at_ms": 1798474483539,
  "product_id": 10,
  "products": [],
  "source_url": "https://www.steelcitycollectibles.com/ajax/related-products/10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of related products returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the related product data was captured. |
| `product_id` | Numeric identifier of the parent product queried. |
| `products` | List of recommended product objects associated with the target item. |
| `source_url` | Direct URL of the storefront endpoint queried for the related products. |

### Notes

- An empty `products` array and a `count` of 0 indicate that the storefront does not currently assign any related recommendations to the given product ID.
- Obtain valid numeric product IDs by searching inventory with [steelcitycollectibles/search-products](search-products.md) or fetching individual item details with [steelcitycollectibles/get-product](get-product.md).
- Results are returned in a single batch without pagination.
- Data comes from Steel City Collectibles and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steelcitycollectibles/related-products.json`](../../../catalog/models/steelcitycollectibles/related-products.json) · Store page: https://www.sandbase.ai/model/steelcitycollectibles/related-products
