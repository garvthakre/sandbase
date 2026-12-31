# NOAA Aviation Weather Center SIGMET Advisories API: pricing, parameters and code examples

`aviationweather/list-sigmets` · data API · NOAA Aviation Weather Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/noaa-aviation-weather-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aviationweather%2Flist-sigmets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring active en-route aviation weather hazards such as turbulence, icing, volcanic ash, or convective activity across international FIRs or US domestic airspace.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Flist-sigmets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aviationweather%2Flist-sigmets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aviationweather/list-sigmets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aviationweather/list-sigmets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aviationweather/list-sigmets", {});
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
	result, err := c.Run(ctx, "aviationweather/list-sigmets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aviationweather/list-sigmets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum SIGMETs to return (default 50).  |
| `scope` | string |  | Airspace scope: international (isigmet, default) or us (airsigmet).  |
| `hazard` | string |  | Optional hazard filter (case-insensitive substring match, e.g. TURB, ICE, VA, TS, CONV).  |

## Details

This API returns active SIGMET and AIRMET weather hazard advisories covering international Flight Information Regions (FIRs) or US domestic airspace. It accepts optional parameters to filter by hazard type, restrict airspace scope, and cap the number of returned records.

### Use cases

- Identifying active volcanic ash clouds or severe turbulence along planned international flight routes.
- Alerting airline operations centers to severe convective hazards in US domestic airspace.
- Displaying en-route weather hazard altitude ceilings and floors on flight dispatch maps.
- Screening regional airspace for icing conditions prior to issuing general aviation pilot briefings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aviationweather/list-sigmets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hazard` | string | No | Optional hazard filter (case-insensitive substring match, e.g. TURB, ICE, VA, TS, CONV). |
| `limit` | number | No | Maximum SIGMETs to return (default 50). |
| `scope` | string | No | Airspace scope: international (isigmet, default) or us (airsigmet). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "advisory_type": "ISIGMET",
      "base_ft": 0,
      "fir_id": "WAAF",
      "fir_name": "WAAF UJUNG PANDANG",
      "hazard": "VA",
      "icao_id": "WAAA",
      "movement_dir": "S",
      "movement_speed_kt": "5",
      "qualifier": "ERUPTION MT SEMERU",
      "raw_text": "WVID21 WAAA 281040\nWAAF SIGMET 25 VALID 281040/281640 WAAA- WAAF UJUNG PANDANG FIR VA\nERUPTION MT SEMERU PSN S0806 E11255 VA CLD OBS AT 1020Z WI S0802\nE11258...",
      "series_id": "25",
      "top_ft": 16000,
      "valid_from": 1798454400,
      "valid_to": 1798476000
    }
  ],
  "scope": "international",
  "source_url": "https://aviationweather.gov/api/data/isigmet?format=json",
  "total": 109
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].advisory_type` | The advisory category code, such as ISIGMET. |
| `items[].hazard` | The weather hazard code identifier, such as VA for volcanic ash or TURB for turbulence. |
| `items[].base_ft` | The lower vertical boundary of the weather hazard in feet above sea level. |
| `items[].top_ft` | The upper vertical boundary of the weather hazard in feet above sea level. |
| `items[].movement_dir` | The cardinal direction toward which the hazard system is moving. |
| `items[].movement_speed_kt` | The observed or forecast speed of hazard movement in knots. |
| `items[].valid_from` | The start timestamp of the advisory validity window in Unix epoch seconds. |
| `items[].valid_to` | The end timestamp of the advisory validity window in Unix epoch seconds. |
| `items[].raw_text` | The complete raw text bulletin as transmitted by the issuing meteorological authority. |
| `total` | The total number of active advisories found for the given query. |

### Notes

- The `scope` parameter accepts either `international` (default) or `us` to switch between global FIR advisories and domestic US products.
- The `hazard` parameter performs a case-insensitive substring search matching identifiers such as `TURB`, `ICE`, `VA`, `TS`, or `CONV`.
- Combine en-route hazard warnings with local terminal condition reports using [aviationweather/get-metar](get-metar.md) and [aviationweather/get-taf](get-taf.md).
- Data comes from NOAA Aviation Weather Center and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aviationweather/list-sigmets.json`](../../../catalog/models/aviationweather/list-sigmets.json) · Store page: https://www.sandbase.ai/model/aviationweather/list-sigmets
