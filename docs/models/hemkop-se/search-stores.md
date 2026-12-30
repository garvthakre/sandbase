# Hemköp Search Stores API: pricing, parameters and code examples

`hemkop-se/search-stores` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fsearch-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get a store_id for list_store_offers or get_store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/search-stores", "query": "mjölk"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/search-stores', {'query': 'mjölk'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/search-stores", {
  "query": "mjölk"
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
	result, err := c.Run(ctx, "hemkop-se/search-stores", sandbase.Params{
		"query": "mjölk",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/search-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Town, area or store name, e.g. 'stockholm'.  |

## Details

This API searches for Hemköp grocery stores matching a free-text location or store name query. It accepts a search term such as a town, area, or branch name and returns matching store records including identifiers, addresses, geographic coordinates, and opening hours.

### Use cases

- Look up a store ID to query local promotions with the store offers API.
- Retrieve address and coordinate data to plot Hemköp locations on a map.
- Find opening hours and contact details for stores in a specific city or district.
- Validate whether Hemköp operates a physical branch in a given Swedish municipality.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/search-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "mjölk"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Town, area or store name, e.g. 'stockholm'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "SE",
  "currency": "SEK",
  "language": "sv",
  "observed_at_ms": 1798474475831,
  "query": "mjölk",
  "stores": [],
  "total_results": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of store records returned in the current response. |
| `country` | Two-letter ISO country code associated with the store results, such as SE. |
| `currency` | Three-letter currency code used by the matching stores, such as SEK. |
| `language` | Two-letter language code for the response data, such as sv. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the store query was executed. |
| `query` | The search string submitted in the request. |
| `total_results` | Total number of stores matching the query. |

### Notes

- Queries should contain geographic locations or store names; product-related queries will return an empty stores list with count and total_results set to 0.
- Use store identifiers retrieved from this endpoint to fetch detailed branch information via [hemkop-se/get-store](get-store.md).
- Store IDs from this endpoint can also be passed to [hemkop-se/list-store-offers](list-store-offers.md) to retrieve store-specific weekly deals.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/search-stores.json`](../../../catalog/models/hemkop-se/search-stores.json) · Store page: https://www.sandbase.ai/model/hemkop-se/search-stores
