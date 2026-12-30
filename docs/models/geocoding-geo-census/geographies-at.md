# US Census Bureau Geocoder Geographies At API: pricing, parameters and code examples

`geocoding-geo-census/geographies-at` · data API · US Census Bureau Geocoder · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-census-bureau-geocoder.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geocoding-geo-census%2Fgeographies-at#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use when you already have coordinates (from a GPS fix, openstreetmap-org or another geocoder) and need the census tract, county FIPS code or districts for them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geocoding-geo-census%2Fgeographies-at#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geocoding-geo-census%2Fgeographies-at#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geocoding-geo-census/geographies-at", "latitude": 10, "longitude": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geocoding-geo-census/geographies-at', {'latitude': 10, 'longitude': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geocoding-geo-census/geographies-at", {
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
	result, err := c.Run(ctx, "geocoding-geo-census/geographies-at", sandbase.Params{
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

Same call via the path form: `POST /v1/api/geocoding-geo-census/geographies-at` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `layers` | string |  | Geocoder layer ids or names, comma-separated, or all (19 layers, adding school districts, ZCTAs, metro and micro areas and more). Omit for the default 10 or so layers. The geocoder ignores an unknown layer. Pattern:…  |
| `vintage` | string |  | Geography release for the benchmark, such as Current_Current (the default for Public_AR_Current), ACS2025_Current, Census2020_Current, or Census2020_Census2020 and Census2010_Census2020 with Public_AR_Census2020.…  |
| `latitude` | number | yes | Latitude, such as 37.7749.  |
| `benchmark` | string |  | Address-range release: Public_AR_Current (default), Public_AR_ACS2026, Public_AR_LUCA or Public_AR_Census2020. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$.  |
| `longitude` | number | yes | Longitude, such as -122.4194 (west is negative).  |

## Details

This API returns US Census Bureau geographic entities that intersect a specified latitude and longitude. It requires coordinates and maps them to FIPS codes, census tracts, blocks, and various statistical and administrative boundaries. You can optionally specify benchmarks, vintages, and layer selections to align with specific census releases.

### Use cases

- Identify the census tract and block group for a GPS coordinate captured in a mobile app.
- Determine the congressional and state legislative districts that cover a specific property location.
- Map user coordinates to county and state FIPS codes for regional demographic reporting.
- Assign school district and ZCTA identifiers to coordinates resolved by an external geocoder.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geocoding-geo-census/geographies-at" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"latitude": 10, "longitude": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `benchmark` | string | No | Address-range release: Public_AR_Current (default), Public_AR_ACS2026, Public_AR_LUCA or Public_AR_Census2020. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$. |
| `latitude` | number | Yes | Latitude, such as 37.7749. |
| `layers` | string | No | Geocoder layer ids or names, comma-separated, or all (19 layers, adding school districts, ZCTAs, metro and micro areas and more). Omit for the default 10 or so layers. The geocoder ignores an unknown layer. Pattern: ^[^\r\n]+$. |
| `longitude` | number | Yes | Longitude, such as -122.4194 (west is negative). |
| `vintage` | string | No | Geography release for the benchmark, such as Current_Current (the default for Public_AR_Current), ACS2025_Current, Census2020_Current, or Census2020_Census2020 and Census2010_Census2020 with Public_AR_Census2020. Defaults to the benchmark's default vintage. An unknown name fails as invalid_input listing the valid ones. Pattern: ^[A-Za-z0-9_]{1,60}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benchmark": {
    "description": "Public Address Ranges - Current Benchmark",
    "name": "Public_AR_Current"
  },
  "census": null,
  "geographies": [],
  "observed_at_ms": 1798474777477,
  "query": {
    "latitude": 10,
    "longitude": 10
  },
  "source_url": "https://geocoding.geo.census.gov/geocoder/geographies/coordinates?x=10&y=10&benchmark=Public_AR_Current&vintage=Current_Current&format=json",
  "vintage": {
    "description": "Current Vintage - Current Benchmark",
    "name": "Current_Current"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `benchmark.name` | Identifier of the address-range benchmark used for the query, such as Public_AR_Current. |
| `benchmark.description` | Human-readable label of the selected address-range benchmark. |
| `census` | Census block and tract match details, or null when the coordinates fall outside coverage. |
| `geographies` | List of matched census geographic layers, empty when coordinates are outside the US and its territories. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the request was processed. |
| `query.latitude` | Input latitude coordinate evaluated by the geocoder. |
| `query.longitude` | Input longitude coordinate evaluated by the geocoder. |
| `source_url` | Direct upstream Census Bureau endpoint URL constructed with the query parameters. |
| `vintage.name` | Identifier of the geographic boundary vintage applied to the query. |
| `vintage.description` | Human-readable label of the selected geographic vintage. |

### Notes

- Coordinates outside the United States, Puerto Rico, and Island Areas return an empty geographies array and a null census object.
- Negative longitude values denote locations in the Western Hemisphere.
- Setting layers to 'all' returns up to 19 boundary types, including school districts, ZCTAs, and metropolitan statistical areas.
- If you only have street addresses instead of coordinates, convert them first using [geocoding-geo-census/geocode](geocode.md).
- Data comes from US Census Bureau Geocoder and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geocoding-geo-census/geographies-at.json`](../../../catalog/models/geocoding-geo-census/geographies-at.json) · Store page: https://www.sandbase.ai/model/geocoding-geo-census/geographies-at
