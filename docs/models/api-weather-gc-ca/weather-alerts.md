# Environment and Climate Change Weather Alerts API: pricing, parameters and code examples

`api-weather-gc-ca/weather-alerts` · data API · Environment and Climate Change · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/environment-and-climate-change.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-weather-gc-ca%2Fweather-alerts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Is there a weather warning for this place or province right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fweather-alerts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-weather-gc-ca%2Fweather-alerts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-weather-gc-ca/weather-alerts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-weather-gc-ca/weather-alerts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-weather-gc-ca/weather-alerts", {});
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
	result, err := c.Run(ctx, "api-weather-gc-ca/weather-alerts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-weather-gc-ca/weather-alerts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lat` | number |  | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon.  |
| `lon` | number |  | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat.  |
| `lang` | string |  | Language of names and texts: en (English) or fr (French). Numbers are the same in both.  |
| `city_id` | string |  | ECCC city page id, province code plus number: on-143 Toronto, qc-147 Montreal, bc-74 Vancouver, ab-52 Calgary, ns-19 Halifax. Find ids with find_cities. Pattern: ^[A-Za-z]{2}-[0-9A-Za-z]+$.  |
| `province` | string |  | Two-letter province or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `include_ended` | boolean |  | Keep alerts ECCC has marked ended.  |

## Details

This API returns active public weather warnings, watches, advisories, and statements issued by Environment and Climate Change Canada (ECCC). Alerts can be filtered by city identifier, latitude and longitude coordinates, or two-letter province code, and defaults to all of Canada when no location parameter is specified. Alert text is returned verbatim as officially published, with ended alerts filtered out unless explicitly requested.

### Use cases

- Check if an active weather warning or watch is in effect for a given city or coordinate pair.
- Monitor active severe weather events across an entire Canadian province or territory.
- Display official advisory text and severity indicator colors inside a regional navigation or mapping interface.
- Trigger automated operational alerts for transport or logistics teams when severe winter storms or high-impact events occur.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-weather-gc-ca/weather-alerts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | ECCC city page id, province code plus number: on-143 Toronto, qc-147 Montreal, bc-74 Vancouver, ab-52 Calgary, ns-19 Halifax. Find ids with find_cities. Pattern: ^[A-Za-z]{2}-[0-9A-Za-z]+$. |
| `include_ended` | boolean | No | Keep alerts ECCC has marked ended. |
| `lang` | string | No | Language of names and texts: en (English) or fr (French). Numbers are the same in both. |
| `lat` | number | No | Latitude in decimal degrees (Canada spans about 41 to 84). Give with lon. |
| `lon` | number | No | Longitude in decimal degrees, west negative (Canada spans about -142 to -52). Give with lat. |
| `province` | string | No | Two-letter province or territory code. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alerts": [
    {
      "area": "Manic-3 area",
      "area_id": "fea1-1000",
      "code": "WSW",
      "colour": "yellow",
      "confidence": "Moderate",
      "effective_at": "2026-12-29T05:00:00.000Z",
      "event_end_at": "2026-12-30T03:00:00.000Z",
      "expires_at": "2026-12-29T08:38:18.759Z",
      "id": "539061101958433483202612280504_fea1-1000",
      "impact": "High",
      "name": "winter storm warning",
      "province": "QC",
      "published_at": "2026-12-28T16:38:18.759Z",
      "short_name": "Winter storm",
      "status": "continued",
      "status_code": "continued",
      "text": "Major winter system on its way\n\nWhat: Heavy snow, strong winds, and reduced visibilities in blowing snow\n\nWhen: beginning overnight Monday and ending late Tu...",
      "type": "warning"
    }
  ],
  "attribution": "Data Source: Environment and Climate Change Canada",
  "city": null,
  "count": 213,
  "lang": "en",
  "licence_url": "https://eccc-msc.github.io/open-data/licence/readme_en/",
  "observed_at_ms": 1798476135643,
  "scope": "canada",
  "source_url": "https://api.weather.gc.ca/collections/weather-alerts/items?f=json&limit=1000"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `alerts[].id` | Unique identifier for the specific alert and area combination. |
| `alerts[].name` | Official title of the weather alert, such as winter storm warning. |
| `alerts[].type` | Classification of the alert, such as warning, watch, advisory, or statement. |
| `alerts[].colour` | Alert severity color code, such as yellow or red. |
| `alerts[].effective_at` | ISO 8601 UTC timestamp representing when the alert takes effect. |
| `alerts[].expires_at` | ISO 8601 UTC timestamp representing when the alert publication expires. |
| `alerts[].area` | Name of the geographical forecast region covered by the alert. |
| `alerts[].text` | Full, verbatim text description of the hazard and expected timeline issued by ECCC. |
| `count` | Total number of alert objects returned in the response array. |
| `scope` | Geographical scope applied to the query, such as canada, a province code, or a specific city. |

### Notes

- Coordinate searches require both `lat` and `lon` supplied together in decimal degrees.
- City identifiers require the ECCC city page format such as `on-143` or `qc-147`, which can be retrieved using [api-weather-gc-ca/find-cities](find-cities.md).
- If no alerts are active for the requested location, the API returns an empty `alerts` list with `count` set to 0.
- Expired or cancelled alerts are dropped by default unless `include_ended` is set to `true`.
- Data comes from Environment and Climate Change and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-weather-gc-ca/weather-alerts.json`](../../../catalog/models/api-weather-gc-ca/weather-alerts.json) · Store page: https://www.sandbase.ai/model/api-weather-gc-ca/weather-alerts
