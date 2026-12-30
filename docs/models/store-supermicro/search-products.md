# Supermicro eStore Search Products API: pricing, parameters and code examples

`store-supermicro/search-products` · data API · Supermicro eStore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supermicro-estore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=store-supermicro%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Supermicro systems or parts by model, CPU platform or keyword ("epyc", "SYS-112H-TN", "4U GPU").

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=store-supermicro%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "store-supermicro/search-products", "query": "SYS-112H-TN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('store-supermicro/search-products', {'query': 'SYS-112H-TN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("store-supermicro/search-products", {
  "query": "SYS-112H-TN"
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
	result, err := c.Run(ctx, "store-supermicro/search-products", sandbase.Params{
		"query": "SYS-112H-TN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/store-supermicro/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Keywords or a SKU.  |
| `page_size` | number |  | Page size.  |

## Details

This API searches the Supermicro US eStore catalog for server systems, workstations, GPU platforms, and components. It accepts a search query along with optional pagination parameters and returns matching products with their SKUs, names, pricing, and configurability status.

### Use cases

- Locate specific server systems and chassis models by searching for exact model identifiers or SKUs.
- Find compatible server nodes and workstations by searching for specific CPU platforms or form factors.
- Extract baseline starting prices for configurable server bundles.
- Discover catalog SKUs to supply to downstream product detail and configuration endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/store-supermicro/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "SYS-112H-TN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Keywords or a SKU. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "next_page": 2,
  "observed_at_ms": 1798474587841,
  "page": 1,
  "page_size": 20,
  "query": "SYS-112H-TN",
  "region": "US",
  "results": [
    {
      "configurable": true,
      "image": "https://store.supermicro.com/us_en/pub/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/s/y/sys-112h-tnmainview.jpg",
      "name": "Supermicro 1U Hyper SuperServer (SYS-112H-TN)",
      "price": 3486.52,
      "price_is_starting_at": true,
      "product_type": "bundle",
      "regular_price": 3486.52,
      "sku": "SYS-112H-TN",
      "stock_status": null,
      "url": "https://store.supermicro.com/us_en/x14-1u-hyper-sys-112h-tn.html"
    }
  ],
  "total_count": 561,
  "total_pages": 29
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter currency code for listed product prices, such as USD. |
| `total_count` | Total number of matching catalog results found for the query. |
| `results[].sku` | Supermicro catalog identifier or part number. |
| `results[].name` | Full display name of the system or component. |
| `results[].price` | Listed item price or minimum base price in the designated currency. |
| `results[].price_is_starting_at` | Boolean flag indicating if the price represents a base starting cost for configurable bundles. |
| `results[].configurable` | Boolean indicating whether the system supports component customization. |
| `results[].product_type` | Catalog classification for the listing, such as bundle or individual part. |
| `results[].url` | Web address for the product page on the Supermicro US eStore. |

### Notes

- Pagination is controlled using the `page` and `page_size` parameters, and `next_page` indicates the next available page index.
- Server systems with `price_is_starting_at` set to `true` reflect base chassis prices rather than fully configured builds.
- Use the returned `sku` value to fetch complete item details via [store-supermicro/product](product.md) or view customizable parts with [store-supermicro/configurator-options](configurator-options.md).
- Data comes from Supermicro eStore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/store-supermicro/search-products.json`](../../../catalog/models/store-supermicro/search-products.json) · Store page: https://www.sandbase.ai/model/store-supermicro/search-products
