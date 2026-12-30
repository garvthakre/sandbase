# Coupons.com Search Stores API: pricing, parameters and code examples

`coupons/search-stores` · data API · Coupons.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coupons-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coupons%2Fsearch-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a store name to the slug get_store_coupons takes, or check whether coupons.com covers a store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coupons%2Fsearch-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coupons%2Fsearch-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coupons/search-stores", "query": "home depot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coupons/search-stores', {'query': 'home depot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coupons/search-stores", {
  "query": "home depot"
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
	result, err := c.Run(ctx, "coupons/search-stores", sandbase.Params{
		"query": "home depot",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coupons/search-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum stores to return.  |
| `query` | string | yes | Store name or part of it, e.g. "home depot".  |

## Details

This API searches the Coupons.com store directory by merchant name or slug and returns matching stores with their standardized slugs and coupon page URLs. It requires a search string via the query parameter, with an optional limit parameter to constrain the number of results returned.

### Use cases

- Resolve merchant display names to exact store slugs needed for coupon retrieval endpoints.
- Verify whether Coupons.com currently lists a specific retailer in its coupon directory.
- Power auto-complete suggestions in store search bars for coupon applications.
- Extract direct web links to merchant coupon pages across indexed retailers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coupons/search-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "home depot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum stores to return. |
| `query` | string | Yes | Store name or part of it, e.g. "home depot". |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "directory_size": 576,
  "observed_at_ms": 1798473922054,
  "query": "home depot",
  "source_url": "https://www.coupons.com/coupon-codes",
  "stores": [
    {
      "name": "Home Depot",
      "slug": "homedepot",
      "url": "https://www.coupons.com/coupon-codes/homedepot"
    }
  ],
  "total_matches": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of store entries returned in the stores array. |
| `directory_size` | The total number of stores present in the full directory. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the directory data was retrieved. |
| `query` | The search term supplied in the request. |
| `source_url` | The web URL of the Coupons.com all-stores directory page. |
| `stores[].name` | The display name of the matching store. |
| `stores[].slug` | The unique URL identifier for the store. |
| `stores[].url` | The absolute URL to the store's coupon page on Coupons.com. |
| `total_matches` | The total number of directory entries that matched the query before applying limits. |

### Notes

- Results prioritize exact and prefix matches before displaying broader substring matches.
- Use the limit parameter to cap the number of returned store records.
- When a query matches no stores, the stores array is empty and total_matches is 0.
- Data comes from Coupons.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coupons/search-stores.json`](../../../catalog/models/coupons/search-stores.json) · Store page: https://www.sandbase.ai/model/coupons/search-stores
