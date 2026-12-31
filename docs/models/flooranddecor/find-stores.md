# Floor & Decor Store Locator API: pricing, parameters and code examples

`flooranddecor/find-stores` · data API · Floor & Decor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/floor-decor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flooranddecor%2Ffind-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a store id for get_store, or to price and filter products by store in search_products and get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Ffind-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flooranddecor%2Ffind-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flooranddecor/find-stores", "query": "City, ST"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flooranddecor/find-stores', {'query': 'City, ST'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flooranddecor/find-stores", {
  "query": "City, ST"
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
	result, err := c.Run(ctx, "flooranddecor/find-stores", sandbase.Params{
		"query": "City, ST",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flooranddecor/find-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | US ZIP code or `City, ST`.  |
| `radius_miles` | number |  | Search radius in miles; the site's selector offers 25 to 300.  |

## Details

The Floor & Decor Find Stores API locates Floor & Decor retail locations within a defined distance of a US location. It requires a location query provided as a ZIP code or city/state combination and accepts an optional radius in miles. The response returns an array of matching store records along with location metrics and match counts.

### Use cases

- Find local store IDs to check store-specific inventory and pricing via [flooranddecor/get-product](get-product.md).
- Obtain store identifiers required for detailed operating and pickup schedules in [flooranddecor/get-store](get-store.md).
- Filter product catalog searches by nearby store locations using [flooranddecor/search-products](search-products.md).
- Identify the closest retail warehouse for in-store order pickup based on a customer's postal code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flooranddecor/find-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "City, ST"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | US ZIP code or `City, ST`. |
| `radius_miles` | number | No | Search radius in miles; the site's selector offers 25 to 300. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "US",
  "observed_at_ms": 1798474267118,
  "query": "City, ST",
  "radius_miles": 100,
  "stores": [],
  "total_in_radius": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of store records returned in the current `stores` array. |
| `country` | The country code for the search region, typically "US". |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the query was executed. |
| `query` | The location search term submitted in the request, such as a ZIP code or "City, ST". |
| `radius_miles` | The search radius distance applied to the query, expressed in miles. |
| `stores` | An array of store objects found within the requested radius. |
| `total_in_radius` | The total number of stores found within the designated search radius. |

### Notes

- The `query` parameter expects either a 5-digit US ZIP code or a location formatted as `City, ST`.
- The `radius_miles` parameter accepts numeric values, with standard site options ranging from 25 to 300 miles (defaults to 100 if omitted).
- If no stores exist within the given radius, `stores` returns an empty array with `count` and `total_in_radius` set to `0`.
- Store IDs retrieved from `stores` can be passed into [flooranddecor/get-store](get-store.md) for complete department and appointment details.
- Data comes from Floor & Decor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flooranddecor/find-stores.json`](../../../catalog/models/flooranddecor/find-stores.json) · Store page: https://www.sandbase.ai/model/flooranddecor/find-stores
