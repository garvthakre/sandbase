# DealNews Store Lookup API: pricing, parameters and code examples

`dealnews/find-stores` · data API · DealNews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dealnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dealnews%2Ffind-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before store_deals or store_coupons when the store name is ambiguous (Best Buy vs Best Buy Mobile), or to find a store's DealNews id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Ffind-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dealnews%2Ffind-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dealnews/find-stores", "query": "best buy"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dealnews/find-stores', {'query': 'best buy'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dealnews/find-stores", {
  "query": "best buy"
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
	result, err := c.Run(ctx, "dealnews/find-stores", sandbase.Params{
		"query": "best buy",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dealnews/find-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Store name or part of it, e.g. best buy.  |

## Details

This API searches DealNews's directory of approximately 10,000 retailers to return matching store profiles, IDs, slugs, and URLs. It takes a store name or partial search term and an optional result limit.

### Use cases

- Look up a store's DealNews ID and slug before querying retailer-specific deals.
- Disambiguate similar retailer brands, such as Best Buy and Best Buy Mobile.
- Implement store name autocomplete or search bars in consumer-facing shopping tools.
- Retrieve canonical DealNews store URLs for linking to merchant landing pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dealnews/find-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "best buy"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `query` | string | Yes | Store name or part of it, e.g. best buy. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "observed_at_ms": 1798474005853,
  "query": "best buy",
  "source_url": "https://www.dealnews.com/sitemap/sitemap-stores.xml.gz",
  "stores": [
    {
      "id": "560",
      "name": "Best Buy",
      "slug": "Best-Buy",
      "url": "https://www.dealnews.com/s560/Best-Buy/"
    }
  ],
  "total": 4
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of store records returned in the current response array. |
| `observed_at_ms` | The timestamp when the store data was checked or fetched, expressed in Unix milliseconds. |
| `query` | The input text string used to filter the store directory. |
| `source_url` | The URL of the DealNews source sitemap file where the store records originate. |
| `stores[].id` | The unique identifier string assigned to the store by DealNews. |
| `stores[].name` | The display name of the retailer. |
| `stores[].slug` | The URL-friendly slug used to identify the store in DealNews links. |
| `stores[].url` | The direct web address to the store's profile page on DealNews. |
| `total` | The total number of store records matching the query. |

### Notes

- Results prioritize exact name matches first, followed by prefix and substring matches.
- Set the optional `limit` parameter to constrain the number of returned stores.
- Use the returned store `id` to query merchant inventory via [dealnews/store-deals](store-deals.md).
- Data comes from DealNews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dealnews/find-stores.json`](../../../catalog/models/dealnews/find-stores.json) · Store page: https://www.sandbase.ai/model/dealnews/find-stores
