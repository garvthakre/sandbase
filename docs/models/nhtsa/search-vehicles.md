# NHTSA Search Vehicles API: pricing, parameters and code examples

`nhtsa/search-vehicles` · data API · NHTSA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nhtsa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nhtsa%2Fsearch-vehicles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the NHTSA vehicle_id for a year/make/model when you do not have a VIN, or list every trim/series variant.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fsearch-vehicles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nhtsa%2Fsearch-vehicles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nhtsa/search-vehicles", "query": "2020 Toyota Camry"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nhtsa/search-vehicles', {'query': '2020 Toyota Camry'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nhtsa/search-vehicles", {
  "query": "2020 Toyota Camry"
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
	result, err := c.Run(ctx, "nhtsa/search-vehicles", sandbase.Params{
		"query": "2020 Toyota Camry",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nhtsa/search-vehicles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `max` | number |  | Page size.  |
| `query` | string | yes | Free text, typically 'year make model'.  |
| `offset` | number |  | Zero-based offset; pass next_offset to continue.  |

## Details

The NHTSA Search Vehicles API performs a free-text search across NHTSA vehicle records to return matching vehicle configurations, identifiers, and safety issue aggregates. It accepts a search query string, typically a year, make, and model, along with optional offset and limit parameters for pagination. The response includes internal NHTSA IDs, NCAP safety rating IDs, drive configurations, and counts for recalls, investigations, and complaints.

### Use cases

- Look up a NHTSA vehicle_id for a year, make, and model combination when you do not possess a VIN.
- Enumerate all drive variants, series, and trims available for a specific model year.
- Check high-level counts of active safety recalls and consumer complaints across related vehicle trims.
- Obtain an ncap_id to retrieve official crash test and safety rating details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nhtsa/search-vehicles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "2020 Toyota Camry"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max` | number | No | Page size. |
| `offset` | number | No | Zero-based offset; pass next_offset to continue. |
| `query` | string | Yes | Free text, typically 'year make model'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "next_offset": null,
  "observed_at_ms": 1798437509998,
  "offset": 0,
  "query": "2020 Toyota Camry",
  "total": 3,
  "vehicles": [
    {
      "active": false,
      "artemis_id": 3953719,
      "class": null,
      "counts": {
        "complaints": 281,
        "investigations": 0,
        "manufacturer_communications": 253,
        "recalls": 3
      },
      "make": "TOYOTA",
      "manufacturer": "TOYOTA MOTOR CORPORATION",
      "model": "CAMRY",
      "model_year": 2020,
      "ncap_id": 14720,
      "ncap_rated": true,
      "over_the_air_update": false,
      "park_it": false,
      "park_outside": false,
      "picture_url": "https://static.nhtsa.gov/images/vehicles/13080_st0640_046.png",
      "series": "FWD",
      "source_url": "https://api.nhtsa.gov/vehicles/12050/details?data=recalls&productDetail=minimal",
      "trim": "4 DR",
      "vehicle_id": 12050
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of vehicle records matching the search query across all pages. |
| `next_offset` | The zero-based offset value to pass in the subsequent request for pagination, or null if there are no more results. |
| `vehicles[].vehicle_id` | The unique NHTSA numeric identifier assigned to the specific vehicle configuration. |
| `vehicles[].ncap_id` | The identifier used to locate safety ratings within the NHTSA New Car Assessment Program. |
| `vehicles[].series` | The drivetrain or series configuration of the vehicle, such as FWD or AWD. |
| `vehicles[].counts.recalls` | The total number of safety recall campaigns associated with this vehicle model variant. |
| `vehicles[].counts.complaints` | The total count of consumer safety complaints submitted to the NHTSA for this configuration. |
| `vehicles[].counts.investigations` | The number of formal safety defect investigations opened for this vehicle. |
| `vehicles[].picture_url` | A direct URL pointing to an image of the vehicle configuration hosted on the NHTSA static server. |

### Notes

- Searches are standard free text; passing 'YYYY Make Model' (such as '2020 Toyota Camry') provides the most accurate matches.
- Pagination is controlled using the zero-based `offset` parameter and the page size `max`; fetch subsequent pages by passing the returned `next_offset` value.
- When you have a 17-character VIN instead of a text query, use [nhtsa/decode-vin](decode-vin.md) to resolve vehicle specifications.
- Use the retrieved `vehicle_id` to query detailed safety records with [nhtsa/vehicle-recalls](vehicle-recalls.md) or [nhtsa/vehicle-complaints](vehicle-complaints.md).
- Data comes from NHTSA and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nhtsa/search-vehicles.json`](../../../catalog/models/nhtsa/search-vehicles.json) · Store page: https://www.sandbase.ai/model/nhtsa/search-vehicles
