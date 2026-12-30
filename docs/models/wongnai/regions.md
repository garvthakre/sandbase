# Wongnai Regions API: pricing, parameters and code examples

`wongnai/regions` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Fregions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Thai provinces, cities, districts, and region IDs with coordinates and venue counts. Filter by city slug or search query in Thai and English.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fregions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fregions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/regions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/regions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/regions", {});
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
	result, err := c.Run(ctx, "wongnai/regions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/regions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Name filter (Thai or English substring).  |
| `city_url` | string |  | City slug from a previous call (`url`), e.g. `chiangmai`, `bangkok`, to list its districts and neighbourhoods. Pattern: ^[a-z0-9-]{2,60}$.  |

## Details

This API returns Wongnai's geographic hierarchy for Thailand, covering cities, provinces, districts, and neighborhoods with their IDs, names, coordinates, and business counts. Calling it without parameters lists all indexed cities and provinces, while supplying a city slug returns its local subdivisions. An optional text query filters places by Thai or English name.

### Use cases

- Resolve place names into numeric region IDs required by restaurant search queries.
- Fetch districts and neighborhoods for a specific city by passing its URL slug.
- Power location autocomplete pickers by filtering Thai and English place names with substring queries.
- Compare restaurant and business densities across Thai provinces using venue counts and coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/regions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_url` | string | No | City slug from a previous call (`url`), e.g. `chiangmai`, `bangkok`, to list its districts and neighbourhoods. Pattern: ^[a-z0-9-]{2,60}$. |
| `query` | string | No | Name filter (Thai or English substring). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "city_url": null,
  "count": 107,
  "language": "th",
  "market": "TH",
  "observed_at_ms": 1798475809421,
  "query": null,
  "regions": [
    {
      "business_count": 767881,
      "city_id": 1,
      "city_name": "กรุงเทพมหานคร",
      "city_url": "bangkok",
      "id": 1,
      "latitude": 13.71883485510152,
      "longitude": 100.71398690672608,
      "name": "กรุงเทพมหานคร",
      "name_english": "Bangkok",
      "restaurant_count": 684458,
      "type": "CITY",
      "url": "bangkok"
    }
  ],
  "scope": "cities",
  "source_url": "https://www.wongnai.com/_api/regions.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of regions returned in the current response. |
| `scope` | Geographic scope level of the result set, such as "cities". |
| `regions[].id` | Unique numeric identifier for the region, used to filter searches by location. |
| `regions[].name` | Official name of the region in Thai script. |
| `regions[].name_english` | Name of the region in English. |
| `regions[].url` | URL slug for the region, passed as city_url to retrieve its districts. |
| `regions[].latitude` | Centroid latitude coordinate of the region in decimal degrees. |
| `regions[].longitude` | Centroid longitude coordinate of the region in decimal degrees. |
| `regions[].restaurant_count` | Total number of restaurants indexed by Wongnai in this region. |
| `regions[].type` | Classification type of the administrative division, such as "CITY". |

### Notes

- Leave city_url empty to retrieve top-level cities and provinces, or supply a slug like "bangkok" or "chiangmai" to retrieve districts.
- The query parameter accepts Thai or English text and matches substrings case-insensitively.
- Use the returned regions[].id value as the region filter parameter when calling [wongnai/search-restaurants](search-restaurants.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/regions.json`](../../../catalog/models/wongnai/regions.json) · Store page: https://www.sandbase.ai/model/wongnai/regions
