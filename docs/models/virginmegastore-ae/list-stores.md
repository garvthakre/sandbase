# Virgin Megastore UAE Store Locations API: pricing, parameters and code examples

`virginmegastore-ae/list-stores` · data API · Virgin Megastore UAE · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virgin-megastore-uae.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virginmegastore-ae%2Flist-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Virgin Megastore retail branch names, street addresses, and phone numbers across the UAE, with optional filtering by emirate.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Flist-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virginmegastore-ae%2Flist-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virginmegastore-ae/list-stores"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virginmegastore-ae/list-stores', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virginmegastore-ae/list-stores", {});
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
	result, err := c.Run(ctx, "virginmegastore-ae/list-stores", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virginmegastore-ae/list-stores` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `emirate` | string |  | Optional case-insensitive filter on the emirate group name (e.g. `Dubai`, `Abu Dhabi`, `Sharjah`).  |

## Details

Returns physical retail store directory information for Virgin Megastore branches in the United Arab Emirates, including store names, street addresses, and telephone numbers. The endpoint accepts an optional filter parameter to narrow results by emirate.

### Use cases

- Displaying store locator listings and contact numbers on customer support pages.
- Presenting available retail branch addresses for customer pickup or in-person visits.
- Mapping retail footprint and outlet distribution across UAE emirates.
- Cross-referencing store identifiers when managing physical branch locations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virginmegastore-ae/list-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `emirate` | string | No | Optional case-insensitive filter on the emirate group name (e.g. `Dubai`, `Abu Dhabi`, `Sharjah`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "emirates": [
    "Dubai"
  ],
  "observed_at_ms": 1798474532419,
  "source_url": "https://www.virginmegastore.ae/en/store-finder/json",
  "stores": [
    {
      "address_line1": "Dubai Hills Mall, Level 1, Cinema parking – Level P4, Dubai Hills Estate, Dubai, UAE. Intersection between Al Khail and Umm Suqeim",
      "cellphone": null,
      "country_iso": "AE",
      "emirate": "Dubai",
      "formatted_address": "Dubai Hills Mall, Level 1, Cinema parking – Level P4, Dubai Hills Estate, Dubai, UAE. Intersection between Al Khail and Umm Suqeim, Dubai",
      "name": "Virgin Megastore Dubai Hills Mall",
      "phone": "+971 4 284 2318",
      "store_id": "437",
      "town": "Dubai"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of store records returned in the response. |
| `emirates[]` | List of emirate names present across the directory. |
| `stores[].store_id` | Unique string identifier for the store branch. |
| `stores[].name` | Full display name of the branch location. |
| `stores[].address_line1` | Street, mall level, and unit location details for the store. |
| `stores[].formatted_address` | Complete single-string postal address including the town or city. |
| `stores[].emirate` | The UAE emirate where the store is situated, such as Dubai or Abu Dhabi. |
| `stores[].phone` | Primary landline telephone contact number formatted with the country calling code. |
| `stores[].cellphone` | Mobile contact number formatted with country code, or null if not provided. |
| `stores[].country_iso` | Two-letter ISO 3166-1 alpha-2 country code (AE). |

### Notes

- The optional `emirate` filter accepts case-insensitive strings such as `Dubai`, `Abu Dhabi`, or `Sharjah`.
- This endpoint returns directory and contact details only; per-store stock levels are not included.
- To view product catalog items available through the retailer, query [virginmegastore-ae/search-products](search-products.md) or [virginmegastore-ae/get-product](get-product.md).
- Data comes from Virgin Megastore UAE and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virginmegastore-ae/list-stores.json`](../../../catalog/models/virginmegastore-ae/list-stores.json) · Store page: https://www.sandbase.ai/model/virginmegastore-ae/list-stores
