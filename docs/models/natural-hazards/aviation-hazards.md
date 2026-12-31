# Natural Hazards Aviation Weather Advisories API: pricing, parameters and code examples

`natural-hazards/aviation-hazards` · data API · Natural Hazards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/natural-hazards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=natural-hazards%2Faviation-hazards#inspect)

**Price:** $0.058791 per run in this example (actual price may vary) · **Modes:** sync

List active SIGMET and AIRMET advisories or nearby pilot weather reports filtered by hazard type, bulletin scope, or airport station code.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.058791 |
| limit=200 | 0.058791 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.058791 * Math.ceil(Math.min(200.0, Math.max(1.0, (params.limit ?? 200) * 1.0)) / 200.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=natural-hazards%2Faviation-hazards#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=natural-hazards%2Faviation-hazards#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "natural-hazards/aviation-hazards"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('natural-hazards/aviation-hazards', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("natural-hazards/aviation-hazards", {});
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
	result, err := c.Run(ctx, "natural-hazards/aviation-hazards", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/natural-hazards/aviation-hazards` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Rows to return, 1 to 200 (default 200). Billed per block of 200 rows. default `200`; range 1–200 |
| `hazard` | string |  | Hazard code such as TS, TURB, ICE, VA or CONVECTIVE; not for pilot_reports.  |
| `station` | string |  | ICAO code of the airport to search around, such as KORD; required for pilot_reports and only used there.  |
| `bulletin` | string |  | international for SIGMETs worldwide (default), us for US SIGMETs and AIRMETs, or pilot_reports, which needs station.  |
| `radius_nm` | string |  | Distance from station in nautical miles, 1 to 500; 200 when left out. Only for pilot_reports.  |

## Details

This endpoint provides active SIGMET and AIRMET weather advisories worldwide or within the United States, as well as pilot reports around a specified airport. Queries accept filters for bulletin category, specific hazard codes, and airport distance radiuses. Responses supply raw message transcripts alongside structured altitude ranges and validity intervals.

### Use cases

- Monitoring active volcanic ash and turbulence SIGMET advisories across international flight information regions.
- Retrieving local pilot weather reports within a defined nautical mile radius of a destination airport.
- Displaying convective and icing warnings on an informational aviation operations display.
- Checking altitude floors and ceilings for weather restrictions during preliminary route reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/natural-hazards/aviation-hazards" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bulletin` | string | No | international for SIGMETs worldwide (default), us for US SIGMETs and AIRMETs, or pilot_reports, which needs station. |
| `hazard` | string | No | Hazard code such as TS, TURB, ICE, VA or CONVECTIVE; not for pilot_reports. |
| `radius_nm` | string | No | Distance from station in nautical miles, 1 to 500; 200 when left out. Only for pilot_reports. |
| `station` | string | No | ICAO code of the airport to search around, such as KORD; required for pilot_reports and only used there. |
| `limit` | integer | No | Rows to return, 1 to 200 (default 200). Billed per block of 200 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "aviation_hazards",
  "count": 140,
  "platform": "natural_hazards",
  "results": [
    {
      "attribution": "Aviation weather data from NOAA Aviation Weather Center (https://aviationweather.gov); for informational reference, not an official flight briefing product.",
      "base_ft": 0,
      "bulletin": "international",
      "collected_at": "2026-12-27T14:53:54+00:00",
      "fir_id": "WAAF",
      "fir_name": "WAAF UJUNG PANDANG",
      "hazard": "VA",
      "icao": "WAAA",
      "license": "US-Public-Domain",
      "platform": "natural_hazards",
      "qualifier": "ERUPTION MT IBU",
      "rank": 1,
      "raw_text": "WVID21 WAAA 270900\nWAAF SIGMET 14 VALID 270900/271500 WAAA- WAAF UJUNG PANDANG FIR VA\nERUPTION MT IBU PSN N0129 E12738 VA CLD OBS AT 0840Z WI N0128 E12742\n- ...",
      "source": "noaa_awc",
      "top_ft": 7000,
      "total_count": 140,
      "valid_from_at": "2026-12-27T09:00:00+00:00",
      "valid_to_at": "2026-12-27T15:00:00+00:00"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of hazard records returned in the current response. |
| `results[].hazard` | Code identifying the weather hazard type, such as VA for volcanic ash or TS for thunderstorms. |
| `results[].fir_name` | Name of the Flight Information Region covering the airspace affected by the advisory. |
| `results[].base_ft` | Lower altitude boundary of the reported hazard in feet. |
| `results[].top_ft` | Upper altitude boundary of the reported hazard in feet. |
| `results[].valid_from_at` | Timestamp indicating when the advisory takes effect in ISO 8601 format. |
| `results[].valid_to_at` | Timestamp indicating when the advisory expires in ISO 8601 format. |
| `results[].raw_text` | Unparsed alphanumeric text string of the weather bulletin. |

### Notes

- Querying pilot reports requires setting bulletin to pilot_reports and specifying an ICAO airport code in station.
- Pagination is not supported; each query returns up to 200 items in a single response.
- The hazard parameter filters for codes like TS, TURB, ICE, VA, or CONVECTIVE, but does not apply when querying pilot reports.

### Pricing

$0.058791 per block of 200 rows: the default 200 rows cost $0.058791, up to 200 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/natural-hazards/aviation-hazards.json`](../../../catalog/models/natural-hazards/aviation-hazards.json) · Store page: https://www.sandbase.ai/model/natural-hazards/aviation-hazards
