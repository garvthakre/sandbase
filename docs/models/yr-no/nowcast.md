# Yr Nowcast API: pricing, parameters and code examples

`yr-no/nowcast` · data API · Yr · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=yr-no%2Fnowcast#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare observed station precipitation with what the radar sees right now, or answer 'will it rain in the next hour'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fnowcast#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=yr-no%2Fnowcast#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "yr-no/nowcast", "location_id": "1-73738"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('yr-no/nowcast', {'location_id': '1-73738'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("yr-no/nowcast", {
  "location_id": "1-73738"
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
	result, err := c.Run(ctx, "yr-no/nowcast", sandbase.Params{
		"location_id": "1-73738",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/yr-no/nowcast` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern.  |
| `language` | string |  | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami).  |
| `location_id` | string |  | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$.  |

## Details

The Yr Nowcast API returns short-term, radar-based precipitation forecasts for Nordic locations in five-minute intervals covering approximately the next 90 minutes. It provides expected rain intensity, precipitation phase, chart display thresholds, and localized text descriptions. Requests require a location identifier or a Yr page URL, with an optional language parameter.

### Use cases

- Check whether precipitation is expected at a specific coordinate or city in the next hour.
- Render high-resolution precipitation charts using standardized intensity levels and 5-minute forecast intervals.
- Verify whether weather radar equipment covering a specific region is currently operational.
- Display localized text summaries of short-term weather conditions in English, Bokmål, Nynorsk, or Northern Sami.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/yr-no/nowcast" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "1-73738"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Text language for names and descriptions: en (English), nb (Bokmål), nn (Nynorsk), sme (Northern Sami). |
| `location_id` | string | No | Yr location id `<source>-<number>` (e.g. 1-73738 Blindern, 1-92416 Bergen, 2-2950159 Berlin). Station ids `5-<MET station number>` (e.g. 5-18700) pin observations to that station. Pattern: ^[0-9]+-[0-9]+$. |
| `url` | string | No | A yr.no page URL containing the location id, e.g. https://www.yr.no/en/forecast/daily-table/1-73738/Norway/Oslo/Oslo/Blindern. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart_levels": [
    {
      "id": "light",
      "max": 0.9,
      "min": 0
    }
  ],
  "created": "2026-12-28T18:17:56+01:00",
  "description": [
    "Next 90 minutes: No rain."
  ],
  "language": "en",
  "location_id": "1-73738",
  "observed_at_ms": 1798478647024,
  "points": [
    {
      "chart_value": 0,
      "intensity": 0,
      "phase": "None",
      "time": "2026-12-28T18:20:00+01:00"
    }
  ],
  "radar_is_down": false,
  "source_url": "https://www.yr.no/api/v0/locations/1-73738/forecast/now?language=en",
  "update": "2026-12-28T18:22:56+01:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `points[].time` | The forecast timestamp for the individual five-minute interval in ISO 8601 format with timezone offset. |
| `points[].intensity` | The expected precipitation intensity value for the given five-minute time point. |
| `points[].phase` | The precipitation phase type, such as 'None' or rain. |
| `points[].chart_value` | A normalized numeric value mapped for plotting directly on precipitation charts. |
| `chart_levels[].id` | Identifier for the precipitation category, such as 'light', 'moderate', or 'heavy'. |
| `chart_levels[].min` | The lower intensity threshold for the category. |
| `chart_levels[].max` | The upper intensity threshold for the category. |
| `description[]` | A localized summary sentence describing anticipated precipitation over the upcoming 90-minute window. |
| `radar_is_down` | Boolean flag indicating whether the weather radar servicing the location is currently offline. |
| `observed_at_ms` | Unix millisecond timestamp when the underlying radar observation was captured. |

### Notes

- Radar coverage is restricted to Nordic territories; locations outside this zone or experiencing outages will have no radar data or show `radar_is_down` as true.
- You must specify the location using `location_id` matching `^[0-9]+-[0-9]+$` (e.g., `1-73738`) or provide a full Yr page URL via `url`.
- You can look up valid location IDs using [yr-no/search-locations](search-locations.md) or pair this data with weather station readings from [yr-no/observations](observations.md).
- Data comes from Yr and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/yr-no/nowcast.json`](../../../catalog/models/yr-no/nowcast.json) · Store page: https://www.sandbase.ai/model/yr-no/nowcast
