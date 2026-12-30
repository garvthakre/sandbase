# ACIS Station Daily History API: pricing, parameters and code examples

`rcc-acis/station-daily-history` · data API · ACIS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/acis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rcc-acis%2Fstation-daily-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Actual gauge readings near a field rather than the gridded estimate; a rain total from the nearest CoCoRaHS or airport station.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rcc-acis%2Fstation-daily-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rcc-acis%2Fstation-daily-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rcc-acis/station-daily-history", "uid": 29871}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rcc-acis/station-daily-history', {'uid': 29871})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rcc-acis/station-daily-history", {
  "uid": 29871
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
	result, err := c.Run(ctx, "rcc-acis/station-daily-history", sandbase.Params{
		"uid": 29871,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rcc-acis/station-daily-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Last day, YYYY-MM-DD, not in the future. Defaults to yesterday (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `sid` | string |  | Station id with its network code, e.g. `USC00403280 6` or `US1TNWL0099 6`; a bare ICAO/FAA id like `KBNA` also resolves.  |
| `uid` | number |  | ACIS unified station id, as returned by nearby_stations.  |
| `start` | string |  | First day, YYYY-MM-DD. Defaults to 30 days before `end`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns daily observed weather records and aggregated summary statistics for a single ACIS station. Requests accept either an ACIS unified station identifier (`uid`) or a station network code string (`sid`), with optional start and end dates. The response includes daily precipitation, temperature limits, station metadata, and window metrics such as longest dry spell and cumulative precipitation.

### Use cases

- Retrieving physical rain gauge measurements near an agricultural plot instead of modeled gridded estimates.
- Auditing freeze events by inspecting daily minimum temperatures at an airport weather station.
- Analyzing historical drought patterns by tracking consecutive dry days over a season.
- Collecting daily rainfall observations from community networks such as CoCoRaHS for local flood analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rcc-acis/station-daily-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uid": 29871}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end` | string | No | Last day, YYYY-MM-DD, not in the future. Defaults to yesterday (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `sid` | string | No | Station id with its network code, e.g. `USC00403280 6` or `US1TNWL0099 6`; a bare ICAO/FAA id like `KBNA` also resolves. |
| `start` | string | No | First day, YYYY-MM-DD. Defaults to 30 days before `end`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `uid` | number | No | ACIS unified station id, as returned by nearby_stations. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "ACIS daily station observations",
  "days": [
    {
      "date": "2026-11-28",
      "precip_flag": null,
      "precip_mm": 0,
      "tavg_c": 9.2,
      "tmax_c": 17.8,
      "tmin_c": 0.6
    }
  ],
  "end": "2026-12-27",
  "location": {
    "area_m2": 0,
    "bbox": [
      -86.68815
    ],
    "centroid": [
      -86.68815
    ],
    "kind": "Point",
    "vertex_count": 1
  },
  "missing": [],
  "observed_at_ms": 1798478752128,
  "sources": [
    {
      "name": "ACIS StnData (NOAA Regional Climate Centers)",
      "observed_at": "2026-12-28T17:25:52Z",
      "url": "https://data.rcc-acis.org/StnData"
    }
  ],
  "spatial_precision": "point",
  "start": "2026-11-28",
  "station": {
    "county_fips": "47037",
    "elevation_ft": 587,
    "lat": 36.11054,
    "lon": -86.68815,
    "name": "NASHVILLE INTL AP",
    "sids": [
      {
        "id": "13897",
        "network": "WBAN",
        "network_code": "1",
        "sid": "13897 1"
      }
    ],
    "state": "TN",
    "uid": 29871,
    "valid_daterange": {
      "avgt": {
        "end": "2026-12-27",
        "start": "1940-01-01"
      },
      "maxt": {
        "end": "2026-12-27",
        "start": "1940-01-01"
      },
      "mint": {
        "end": "2026-12-27",
        "start": "1940-01-01"
      },
      "pcpn": {
        "end": "2026-12-27",
        "start": "1940-01-01"
      }
    }
  },
  "summary": {
    "coldest_night": {
      "date": "2026-12-16",
      "value": -4.4
    },
    "days_in_window": 30,
    "days_missing": 0,
    "days_with_precip_data": 30,
    "dry_days": 21,
    "dry_spell_at_end": null,
    "hottest_day": {
      "date": "2026-12-05",
      "value": 23.9
    },
    "longest_dry_spell": {
      "days": 6,
      "end": "2026-12-12",
      "start": "2026-12-07"
    },
    "mean_tmax_c": 14,
    "mean_tmin_c": 2.7,
    "precip_total_mm": 161.03,
    "wet_day_threshold_mm": 1,
    "wet_days": 9,
    "wettest_day": {
      "date": "2026-12-06",
      "value": 56.39
    }
  },
  "units": {
    "elevation": "ft",
    "precip": "mm",
    "temperature": "degC"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `days[].date` | Observation date formatted as YYYY-MM-DD. |
| `days[].precip_mm` | Total precipitation recorded for the day in millimeters. |
| `days[].tmax_c` | Maximum observed air temperature for the day in degrees Celsius. |
| `days[].tmin_c` | Minimum observed air temperature for the day in degrees Celsius. |
| `station.name` | Official station name string. |
| `station.elevation_ft` | Station elevation above sea level in feet. |
| `summary.precip_total_mm` | Cumulative precipitation recorded over the query window in millimeters. |
| `summary.longest_dry_spell.days` | Length in days of the longest sequence without precipitation meeting the wet-day threshold. |

### Notes

- Date queries support windows up to 366 days; when omitted, `end` defaults to yesterday (UTC) and `start` defaults to 30 days before `end`.
- Stations can be queried either by numeric `uid` or by `sid` using station IDs with network codes (e.g., `USC00403280 6`) or standalone airport identifiers (e.g., `KBNA`).
- Missing observer readings are converted to `null` in the daily records and tracked under the `missing` array.
- Data comes from ACIS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rcc-acis/station-daily-history.json`](../../../catalog/models/rcc-acis/station-daily-history.json) · Store page: https://www.sandbase.ai/model/rcc-acis/station-daily-history
