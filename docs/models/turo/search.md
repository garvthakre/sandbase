# Turo Rental Search API: pricing, parameters and code examples

`turo/search` · data API · Turo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/turo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=turo%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search US Turo rentals around coordinates with optional make, vehicle type and sort.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=turo%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=turo%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "turo/search", "latitude": 10, "longitude": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('turo/search', {'latitude': 10, 'longitude': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("turo/search", {
  "latitude": 10,
  "longitude": 10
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
	result, err := c.Run(ctx, "turo/search", sandbase.Params{
		"latitude": 10,
		"longitude": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/turo/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$.  |
| `sort` | string |  | Sort.  |
| `limit` | number |  | Limit.  |
| `makes` | array |  | Makes.  |
| `start` | string |  | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$.  |
| `latitude` | number | yes | Latitude.  |
| `longitude` | number | yes | Longitude.  |
| `driver_age` | number |  | Age used for the anonymous estimate; default 30. Prices may depend on age.  |
| `vehicle_type` | string |  | Vehicle type.  |

## Details

The Turo Search API retrieves available vehicle rentals in the United States around specific geographic coordinates, along with anonymous pricing estimates and trip details. It requires latitude and longitude coordinates, with optional filters for rental dates, vehicle makes, vehicle types, driver age, and sort order. If dates are omitted, the search defaults to a 3-day rental starting 21 days ahead at 10:00 local time.

### Use cases

- Find available peer-to-peer car rentals near specific GPS coordinates for specified travel dates.
- Filter rental options by manufacturer and vehicle category, such as SUVs or cars.
- Retrieve anonymous rental price estimates and fee breakdowns based on driver age.
- Compare vehicle availability across different geographic regions and sort modes like relevance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/turo/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 10, "longitude": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `driver_age` | number | No | Age used for the anonymous estimate; default 30. Prices may depend on age. |
| `end` | string | No | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$. |
| `latitude` | number | Yes | Latitude. |
| `limit` | number | No | Limit. |
| `longitude` | number | Yes | Longitude. |
| `makes` | array<string> | No | Makes. |
| `sort` | string | No | Sort. |
| `start` | string | No | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$. |
| `vehicle_type` | string | No | Vehicle type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "location_permitted": false,
  "observed_at_ms": 1798441717687,
  "query": {
    "driver_age": 30,
    "end": "2027-01-21T10:00",
    "latitude": 10,
    "limit": 10,
    "longitude": 10,
    "makes": [],
    "sort": "RELEVANCE",
    "start": "2027-01-18T10:00",
    "vehicle_type": null
  },
  "source_url": "https://turo.com/us/en/search",
  "total_matches": 0,
  "truncated": false,
  "upstream_window_count": 0,
  "vehicles": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of vehicle records returned in the current response array. |
| `location_permitted` | Boolean indicating whether Turo permits rental searches in the specified geographic location. |
| `observed_at_ms` | Timestamp representing when the search was executed, expressed in milliseconds since Unix epoch. |
| `query.start` | The trip start time formatted as YYYY-MM-DDTHH:MM in local wall-clock time at the pickup location. |
| `query.end` | The trip end time formatted as YYYY-MM-DDTHH:MM in local wall-clock time at the pickup location. |
| `source_url` | The direct public web URL corresponding to the search parameters. |
| `total_matches` | Total count of vehicles matching the query across the available search window. |
| `truncated` | Boolean flag indicating whether the search window capped the available vehicle results. |
| `vehicles` | Array of vehicle rental objects matching the search coordinates and criteria. |

### Notes

- Rental start and end timestamps must be provided together without UTC offsets in the format YYYY-MM-DDTHH:MM.
- The endpoint returns up to 50 vehicles per request up to an observed source window cap of 200, with no cursor-based pagination.
- Vehicle price estimates are not final booking prices; indicative daily prices should not be multiplied into trip totals.
- To retrieve full details for a specific vehicle found in the search results, use the [turo/vehicle](vehicle.md) API.
- Data comes from Turo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/turo/search.json`](../../../catalog/models/turo/search.json) · Store page: https://www.sandbase.ai/model/turo/search
