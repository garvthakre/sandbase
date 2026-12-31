# Ravenol Shop Vehicle Type Search API: pricing, parameters and code examples

`ravenol-shop-de/find-vehicle-types` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Ffind-vehicle-types#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search vehicle entries by text query and category to get matching brands, models, production year ranges, and unique vehicle type identifiers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Ffind-vehicle-types#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Ffind-vehicle-types#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/find-vehicle-types", "query": "Golf VII"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/find-vehicle-types', {'query': 'Golf VII'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/find-vehicle-types", {
  "query": "Golf VII"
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
	result, err := c.Run(ctx, "ravenol-shop-de/find-vehicle-types", sandbase.Params{
		"query": "Golf VII",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/find-vehicle-types` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Vehicle search text: model name, engine or type, e.g. `Golf VII`. Not blank.  |
| `max_results` | number |  | Rows to return (the site answers every match on one page), 1-200. Default 50.  |
| `vehicle_category_id` | number |  | Oil finder vehicle category id; 1 = PKW (passenger cars). Default 1.  |

## Details

This API performs a free-text search across vehicle entries in the shop's oil finder database. It accepts a search query along with an optional vehicle category and maximum row count, returning matching vehicle brands, models, production year ranges, and unique type identifiers. The resulting identifiers can be passed directly to downstream recommendation endpoints.

### Use cases

- Look up the 16-character hexadecimal type ID for a specific car model like Golf VII or A4 1.4 TFSI.
- Present an autocomplete or search interface for users selecting their vehicle make, model, and engine trim.
- Differentiate vehicle model variations across specific production year spans.
- Retrieve vehicle type keys to supply as inputs to [ravenol-shop-de/get-vehicle-oil-recommendations](get-vehicle-oil-recommendations.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/find-vehicle-types" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Golf VII"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_results` | number | No | Rows to return (the site answers every match on one page), 1-200. Default 50. |
| `query` | string | Yes | Vehicle search text: model name, engine or type, e.g. `Golf VII`. Not blank. |
| `vehicle_category_id` | number | No | Oil finder vehicle category id; 1 = PKW (passenger cars). Default 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "observed_at_ms": 1798474271505,
  "query": "Golf VII",
  "total": 99,
  "truncated": true,
  "types": [
    {
      "brand": "Volkswagen (VW) (AUS)",
      "label": "Volkswagen (VW) (AUS) - Golf VII, 5G / AU - Golf VII 103 TSI",
      "model": "Golf VII, 5G / AU",
      "type": "Golf VII 103 TSI",
      "type_id": "5609db342f95e76b",
      "url": "https://www.ravenol-shop.de/oil_finder/productList/type/5609db342f95e76b",
      "years": "2012-2014"
    }
  ],
  "vehicle_category_id": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of vehicle type records returned in this response. |
| `total` | Total count of matching vehicle entries found across the database for the query. |
| `truncated` | Boolean flag indicating whether the results were capped by the requested max_results limit. |
| `types[].brand` | Manufacturer and regional specification of the vehicle. |
| `types[].model` | Vehicle model generation or chassis code. |
| `types[].type` | Engine designation or specific trim identifier for the vehicle. |
| `types[].type_id` | A 16-character hexadecimal identifier required to retrieve oil recommendations. |
| `types[].years` | Production year range for this specific vehicle model and engine configuration. |
| `types[].url` | Direct URL to the oil finder product recommendation page on the shop website. |

### Notes

- The query parameter must not be blank and accepts model names, engine codes, or series descriptions.
- The vehicle_category_id defaults to 1, which represents passenger cars (PKW).
- Results can be limited between 1 and 200 items using max_results, which defaults to 50.
- Pass the returned types[].type_id value to [ravenol-shop-de/get-vehicle-oil-recommendations](get-vehicle-oil-recommendations.md) to retrieve compatible lubricants.
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/find-vehicle-types.json`](../../../catalog/models/ravenol-shop-de/find-vehicle-types.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/find-vehicle-types
