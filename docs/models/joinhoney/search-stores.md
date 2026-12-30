# Honey coupons Search Stores API: pricing, parameters and code examples

`joinhoney/search-stores` · data API · Honey coupons · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/honey-coupons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=joinhoney%2Fsearch-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolving a store name to the Honey label before store_coupons, or checking whether Honey covers a store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Fsearch-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=joinhoney%2Fsearch-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "joinhoney/search-stores", "query": "nike"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('joinhoney/search-stores', {'query': 'nike'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("joinhoney/search-stores", {
  "query": "nike"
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
	result, err := c.Run(ctx, "joinhoney/search-stores", sandbase.Params{
		"query": "nike",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/joinhoney/search-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum stores to return.  |
| `query` | string | yes | Store name or part of it, e.g. nike or home depot.  |

## Details

This API searches Honey's retailer database using their autocomplete engine to find stores matching a text query. It takes a store name or partial keyword along with an optional result limit. Each response returns matched merchants with their IDs, URL slugs, countries, and Honey shop links, alongside related product search suggestions.

### Use cases

- Resolve an arbitrary retailer name into the exact Honey store label needed for coupon lookups.
- Verify whether Honey covers and indexes coupons for a specific merchant.
- Power a store autocomplete search bar in an e-commerce or savings application.
- Discover related product search terms recommended by Honey for a given brand.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/joinhoney/search-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "nike"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum stores to return. |
| `query` | string | Yes | Store name or part of it, e.g. nike or home depot. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "observed_at_ms": 1798473954320,
  "query": "nike",
  "source_url": "https://d.joinhoney.com/v3?operationName=web_autocomplete&variables=%7B%22query%22%3A%22nike%22%7D",
  "stores": [
    {
      "country": "US",
      "label": "nike",
      "name": "Nike",
      "shop_url": "https://www.joinhoney.com/shop/nike",
      "store_id": "7359188627743309100"
    }
  ],
  "suggested_queries": [
    "nike socks"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of store results returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |
| `query` | The search term submitted in the request. |
| `stores[].store_id` | Unique numeric identifier for the retailer on Honey, formatted as a string. |
| `stores[].name` | The display name of the merchant. |
| `stores[].label` | The unique store slug used in Honey URLs and downstream coupon endpoints. |
| `stores[].country` | Two-letter ISO country code associated with the store listing. |
| `stores[].shop_url` | Full URL to the retailer's merchant profile page on joinhoney.com. |
| `suggested_queries[]` | Related search phrase or product query suggested by Honey's search engine. |

### Notes

- The stores array is empty when no merchant matches the supplied query string.
- Use the optional limit parameter to restrict the maximum number of store matches returned.
- The label field can be stored and used directly as the identifier for store coupon lookups.
- To discover popular merchants instead of searching by name, refer to [joinhoney/top-stores](top-stores.md).
- Data comes from Honey coupons and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/joinhoney/search-stores.json`](../../../catalog/models/joinhoney/search-stores.json) · Store page: https://www.sandbase.ai/model/joinhoney/search-stores
