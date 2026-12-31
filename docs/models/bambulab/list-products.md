# Bambu Lab Product Catalog API: pricing, parameters and code examples

`bambulab/list-products` · data API · Bambu Lab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bambu-lab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bambulab%2Flist-products#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding the handle that product needs, or listing what a store carries.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Flist-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bambulab%2Flist-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bambulab/list-products", "store": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bambulab/list-products', {'store': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bambulab/list-products", {
  "store": "us"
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
	result, err := c.Run(ctx, "bambulab/list-products", sandbase.Params{
		"store": "us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bambulab/list-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based, 100 products a page. Default 1.  |
| `store` | string | yes | us for us.store.bambulab.com, eu for eu.store.bambulab.com.  |
| `contains` | string |  | Part of the title or handle, e.g. PLA Basic. Leave out for every product.  |

## Details

This API lists products available in Bambu Lab's US or EU store, covering 3D printers, filaments, accessories, spare parts, and bundles. It requires a target store code and optionally accepts a text substring filter and a page number. Responses return up to 100 items per page with product titles, handles, storefront URLs, images, and modification timestamps, but exclude pricing.

### Use cases

- Looking up product handles required to fetch detailed item data with the product API.
- Cataloging all items currently listed in the US or EU Bambu Lab store.
- Filtering inventory for specific product lines, such as spare parts or PLA filament types.
- Monitoring catalog modifications and newly added items using last-updated timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bambulab/list-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store": "us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Part of the title or handle, e.g. PLA Basic. Leave out for every product. |
| `page` | number | No | 1-based, 100 products a page. Default 1. |
| `store` | string | Yes | us for us.store.bambulab.com, eu for eu.store.bambulab.com. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contains": null,
  "count": 100,
  "next_page": 2,
  "observed_at_ms": 1798474171883,
  "page": 1,
  "results": [
    {
      "handle": "front-housing-assembly-x1-series",
      "image": "https://store.bblcdn.com/s7/default/47e5dc056bd945528f459122568be479/2.png",
      "store": "us",
      "title": "Front Housing Assembly - X1 Series",
      "updated_at": "2025-02-11T17:00:55+08:00",
      "url": "https://us.store.bambulab.com/products/front-housing-assembly-x1-series"
    }
  ],
  "store": "us",
  "total_count": 1357
}
```

### Response fields

| Field | Meaning |
|---|---|
| `store` | The store region queried, either "us" or "eu". |
| `total_count` | Total number of products matching the query across all pages. |
| `page` | Current 1-based page number. |
| `next_page` | Number of the next page, or null if on the final page. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the store data was captured. |
| `results[].handle` | Unique product slug used in store URLs and product detail lookups. |
| `results[].title` | Product display name as shown in the store. |
| `results[].image` | Direct URL to the main product image asset. |
| `results[].url` | Full web address to the item page on the Bambu Lab store. |
| `results[].updated_at` | ISO 8601 timestamp with timezone offset showing when the product listing was last modified. |

### Notes

- The contains parameter evaluates titles and handles as an exact, case-insensitive substring; for example, "PLA Basic" matches, but "basic PLA" does not.
- Responses are paginated in sets of 100 items; follow next_page until it returns null to retrieve all results.
- Pass the returned results[].handle into [bambulab/product](product.md) to inspect individual item specifications and configurations.
- Data comes from Bambu Lab and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bambulab/list-products.json`](../../../catalog/models/bambulab/list-products.json) · Store page: https://www.sandbase.ai/model/bambulab/list-products
