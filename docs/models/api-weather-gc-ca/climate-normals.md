# Environment and Climate Change Weather Normals API: pricing, parameters and code examples

`api-weather-gc-ca/climate-normals` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fclimate-normals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Typical climate of a place by month: normal January temperature, average annual snowfall, frost-free period.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-normals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fclimate-normals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/climate-normals", "climate_id": "6158355"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/climate-normals', {'climate_id': '6158355'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/climate-normals", {
  "climate_id": "6158355"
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
	result, err := c.Run(ctx, "api-weather-gc-ca/climate-normals", sandbase.Params{
		"climate_id": "6158355",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/climate-normals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `climate_id` | string | yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$.  |

## Details

This API returns the 1981–2010 Canadian Climate Normals for an Environment and Climate Change Canada (ECCC) monitoring station. It requires a 7-character station climate_id and accepts an optional lang parameter for English or French labels. The response includes station metadata and monthly and annual statistical averages for climate elements such as temperatures, precipitation, sunshine, and frost dates.

### Use cases

- Estimating baseline heating and cooling degree days to project seasonal building energy demand.
- Assessing 30-year average monthly precipitation and frost dates for agricultural crop planning.
- Benchmarking current daily or monthly temperatures against historical 30-year station averages.
- Analyzing historical local snowfall and temperature thresholds for civil engineering and site selection.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/climate-normals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"climate_id": "6158355"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `climate_id` | string | Yes | ECCC Climate ID of a climate station (7 characters, e.g. 6158355 TORONTO CITY, 6158350 TORONTO, 1108447 VANCOUVER INTL A). Find ids with climate_stations. Pattern: ^[0-9A-Za-z]+$. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Data Source: Environment and Climate Change Canada",
  "count": 0,
  "elements": [],
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "observed_at_ms": 1798476124934,
  "period": "1981-2010",
  "source_url": "https://api.weather.gc.ca/collections/climate-normals/items?f=json&CLIMATE_IDENTIFIER=6158355&skipGeometry=true&limit=3000",
  "station": {
    "climate_id": "6158355",
    "daily_first_date": "2002-06-04",
    "daily_last_date": "2026-12-26",
    "distance_km": null,
    "elevation_m": 112.5,
    "first_date": "2002-06-04",
    "has_hourly": true,
    "has_monthly_summary": true,
    "has_normals": false,
    "hourly_first_date": "2002-06-04",
    "hourly_last_date": "2026-12-26",
    "last_date": "2026-12-26",
    "latitude": 43.665,
    "longitude": -79.395,
    "monthly_first_date": "2003-07-01",
    "monthly_last_date": "2006-12-01",
    "name": "TORONTO CITY",
    "operator": "Environment and Climate Change Canada - Meteorological Service of Canada",
    "province": "ON",
    "province_name": "ONTARIO",
    "station_id": 31688,
    "tc_id": "XTO",
    "timezone": "EST",
    "wmo_id": "71508"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `period` | The 30-year baseline observation period for the climate normals, fixed to 1981-2010. |
| `count` | The total number of climate normal element records returned in the elements array. |
| `elements` | List of climate elements, each detailing 12 monthly values, an annual value, and measurement quality codes. |
| `station.climate_id` | The 7-character alphanumeric identifier assigned to the climate station by ECCC. |
| `station.name` | The official operational name of the climate station. |
| `station.elevation_m` | The station elevation above sea level in meters. |
| `station.latitude` | The latitude of the station in decimal degrees. |
| `station.longitude` | The longitude of the station in decimal degrees. |
| `station.has_normals` | Boolean flag indicating whether 1981–2010 climate normals exist for the specified station. |

### Notes

- Station identifiers can be retrieved via the [api-weather-gc-ca/climate-stations](climate-stations.md) API.
- Stations without calculated normals return an empty elements array and have station.has_normals set to false.
- Data is limited to the 1981–2010 climate normals period; 1991–2020 normals are not available.
- Submitting an unrecognized climate_id returns a not_found error response.
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/climate-normals.json`](../../../catalog/models/api-weather-gc-ca/climate-normals.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/climate-normals
