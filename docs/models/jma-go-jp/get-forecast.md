# Japan Meteorological Agency Weather Forecasts API: pricing, parameters and code examples

`jma-go-jp/get-forecast` · data API · Japan Meteorological Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-meteorological-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jma-go-jp%2Fget-forecast#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get weather forecasts, precipitation probabilities, wind and wave conditions, and regional overviews for Japan by providing a six-digit area code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Fget-forecast#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Fget-forecast#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jma-go-jp/get-forecast"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jma-go-jp/get-forecast', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jma-go-jp/get-forecast", {});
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
	result, err := c.Run(ctx, "jma-go-jp/get-forecast", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jma-go-jp/get-forecast` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area_code` | string |  | 6-digit JMA office area code (default 130000 for Tokyo) or a JMA forecast JSON URL.  |

## Details

This API returns weather forecasts, precipitation probabilities, wind and wave conditions, and synopsis overviews issued by the Japan Meteorological Agency. It accepts an optional six-digit office area code or a direct forecast URL, defaulting to Tokyo (130000) if omitted. Weather descriptions, regional overviews, and sub-area names are provided in Japanese alongside structured timestamps.

### Use cases

- Displaying upcoming weather conditions, wind trends, and coastal wave heights for sub-regions within a Japanese prefecture.
- Reading probability of precipitation values across standardized time intervals for trip planning tools.
- Rendering Japanese-language regional weather overviews in local dashboards and dashboards for travel.
- Mapping JMA numerical weather codes to custom graphical weather icons.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jma-go-jp/get-forecast" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area_code` | string | No | 6-digit JMA office area code (default 130000 for Tokyo) or a JMA forecast JSON URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area_code": "130000",
  "areas": [
    {
      "area_code": "130010",
      "area_name": "東京地方",
      "pops": [
        "0"
      ],
      "waves": [
        "１．５メートル　後　１メートル"
      ],
      "weather_codes": [
        "100"
      ],
      "weathers": [
        "晴れ"
      ],
      "winds": [
        "南西の風　２３区西部　では　南西の風　やや強く"
      ]
    }
  ],
  "headline_text": null,
  "overview_text": "関東甲信地方は、高気圧に緩やかに覆われていますが、北日本付近が気圧の谷となっています。\n\n　東京地方は、晴れています。\n\n　２８日は、高気圧に緩やかに覆われますが、気圧の谷や湿った空気の影響を受ける見込みです。このため、晴れるでしょう。伊豆諸島では、雨や雷雨となる所がある見込みです。\n\n　２９日は、西高東低の気圧...",
  "pop_time_defines": [
    "2026-12-28T18:00:00+09:00"
  ],
  "publishing_office": "気象庁",
  "report_datetime": "2026-12-28T17:00:00+09:00",
  "source_url": "https://www.jma.go.jp/bosai/forecast/data/forecast/130000.json",
  "target_area": "東京都",
  "time_defines": [
    "2026-12-28T17:00:00+09:00"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area_code` | The six-digit JMA office area code for the requested prefecture or region. |
| `areas[].area_name` | Name of the local forecast sub-area in Japanese. |
| `areas[].pops[]` | Probability of precipitation as a percentage string corresponding to entries in pop_time_defines. |
| `areas[].weather_codes[]` | Standard numerical JMA weather code identifying the forecasted weather condition. |
| `areas[].weathers[]` | Narrative weather description in Japanese for the corresponding time period. |
| `areas[].winds[]` | Descriptive text for expected wind direction and strength in Japanese. |
| `areas[].waves[]` | Descriptive text for forecasted coastal wave heights in Japanese. |
| `overview_text` | Narrative meteorological summary explaining prevailing pressure systems and regional trends. |
| `time_defines[]` | ISO 8601 timestamps with timezone offsets marking the start of each general weather forecast window. |
| `report_datetime` | ISO 8601 timestamp with timezone offset indicating when the forecast report was issued. |

### Notes

- Omission of the area_code parameter causes the API to default to Tokyo (130000).
- To look up six-digit regional area codes, use [jma-go-jp/list-areas](list-areas.md).
- All narrative forecast strings, area names, and overview text are returned in Japanese.
- Severe weather advisories and warnings for a region can be checked using [jma-go-jp/get-warnings](get-warnings.md).
- Data comes from Japan Meteorological Agency and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jma-go-jp/get-forecast.json`](../../../catalog/models/jma-go-jp/get-forecast.json) · Store page: https://www.sandbase.ai/model/jma-go-jp/get-forecast
