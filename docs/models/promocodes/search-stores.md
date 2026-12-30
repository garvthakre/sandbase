# Promocodes.com coupons and promo codes Search Stores API: pricing, parameters and code examples

`promocodes/search-stores` · data API · Promocodes.com coupons and promo codes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/promocodes-com-coupons-and-promo-codes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=promocodes%2Fsearch-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the store slug for get_store_coupons when the user names a store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=promocodes%2Fsearch-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=promocodes%2Fsearch-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "promocodes/search-stores", "query": "nike"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('promocodes/search-stores', {'query': 'nike'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("promocodes/search-stores", {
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
	result, err := c.Run(ctx, "promocodes/search-stores", sandbase.Params{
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

Same call via the path form: `POST /v1/api/promocodes/search-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Store name or part of it, e.g. nike.  |

## Details

Searches for merchant profiles on Promocodes.com by full or partial store name. Returns an array of matching stores with their identifiers, slugs, direct website links, and available coupon counts. Requires a single string input parameter named query.

### Use cases

- Resolving user-typed store names into unique store slugs to fetch coupons.
- Powering autocomplete or instant search bars in deal and cashback applications.
- Checking whether a merchant has active coupons before presenting it to shoppers.
- Mapping external merchant directories to Promocodes.com store pages using website domains.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/promocodes/search-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "nike"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Store name or part of it, e.g. nike. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "observed_at_ms": 1798473899859,
  "query": "nike",
  "source_url": "https://backend.discountcodes.com/api/v1/stores/search-stores/?search_text=nike&client=8",
  "stores": [
    {
      "coupon_count": 10,
      "id": 22133,
      "logo_url": "https://cdn.discountcodes.com/img/merchants/1760/120-logo/v6/nike-coupons.png",
      "name": "Nike",
      "rank": "Super",
      "slug": "nike",
      "updated_at": "2026-12-19T17:23:06.442867Z",
      "url": "https://www.promocodes.com/nike-coupons",
      "website": "https://www.nike.com/us/en_us/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching store profiles returned for the query. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search query was processed. |
| `query` | Search text evaluated for the query. |
| `stores[].id` | Unique integer identifier for the store. |
| `stores[].name` | Display name of the merchant. |
| `stores[].slug` | URL-safe text identifier used to query coupons for this specific store. |
| `stores[].coupon_count` | Total count of active coupons and offers currently available for the store. |
| `stores[].rank` | Merchant popularity classification tier, such as Super or Runner-up. |
| `stores[].website` | Official external website URL of the merchant. |
| `stores[].updated_at` | Timestamp indicating when the store details were last modified, in ISO 8601 format. |

### Notes

- The query parameter accepts partial names, such as submitting 'nike' to match 'Nike' and 'Nike Strength'.
- When no merchants match the search term, count is 0 and stores is an empty array.
- For top-ranked deals across all merchants rather than store-specific search, see [promocodes/list-top-coupons](list-top-coupons.md).
- Data comes from Promocodes.com coupons and promo codes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/promocodes/search-stores.json`](../../../catalog/models/promocodes/search-stores.json) · Store page: https://www.sandbase.ai/model/promocodes/search-stores
