# Japan Meteorological Agency Recent Earthquakes API: pricing, parameters and code examples

`jma-go-jp/list-earthquakes` · data API · Japan Meteorological Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/japan-meteorological-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jma-go-jp%2Flist-earthquakes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recent seismic activity in Japan with epicenter names, magnitudes, maximum JMA seismic intensities, and timestamps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Flist-earthquakes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jma-go-jp%2Flist-earthquakes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jma-go-jp/list-earthquakes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jma-go-jp/list-earthquakes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jma-go-jp/list-earthquakes", {});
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
	result, err := c.Run(ctx, "jma-go-jp/list-earthquakes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jma-go-jp/list-earthquakes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum earthquakes to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive epicenter filter (Japanese or English).  |
| `min_magnitude` | number |  | Optional minimum magnitude filter.  |

## Details

This API retrieves recent earthquake records reported by the Japan Meteorological Agency (JMA). Users can optionally filter records by minimum magnitude, epicenter search terms in English or Japanese, and page size.

### Use cases

- Displaying a real-time feed of recent earthquakes across Japan on a dashboard.
- Filtering seismic events in a specific prefecture using Japanese or English place names.
- Triggering notifications when an earthquake exceeds a specified magnitude threshold.
- Fetching direct links to raw JMA earthquake report details for deeper seismic analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jma-go-jp/list-earthquakes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum earthquakes to return (default 20, max 100). |
| `min_magnitude` | number | No | Optional minimum magnitude filter. |
| `query` | string | No | Optional case-insensitive epicenter filter (Japanese or English). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
    {
      "coordinates": "+34.2+135.2+0/",
      "detail_url": "https://www.jma.go.jp/bosai/quake/data/20261228173936_20261228173635_VXSE5k_1.json",
      "epicenter": "和歌山県北部",
      "epicenter_en": "Northern Wakayama Prefecture",
      "event_id": "20261228173635",
      "magnitude": 1.8,
      "max_intensity": "1",
      "origin_time": "2026-12-28T17:36:00+09:00",
      "report_datetime": "2026-12-28T17:39:00+09:00",
      "title": "震源・震度情報",
      "title_en": "Earthquake and Seismic Intensity Information"
    }
  ],
  "source_url": "https://www.jma.go.jp/bosai/quake/data/list.json",
  "total": 199
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of earthquake records returned in the current response. |
| `total` | The total number of earthquake records available matching the criteria. |
| `source_url` | The URL to the raw JMA JSON feed used to generate the response. |
| `items[].event_id` | A unique identifier string for the seismic event. |
| `items[].origin_time` | The ISO 8601 timestamp with timezone offset (+09:00) indicating when the earthquake occurred. |
| `items[].magnitude` | The estimated magnitude of the earthquake as a decimal number. |
| `items[].max_intensity` | The maximum observed JMA seismic intensity scale value, represented as a string. |
| `items[].epicenter_en` | The English name of the earthquake epicenter region. |
| `items[].coordinates` | The geographic coordinates and depth string of the epicenter in ISO 6709 format. |
| `items[].detail_url` | The direct URL to the full JMA JSON data file for the specific earthquake event. |

### Notes

- The `limit` parameter controls the number of returned events from 1 up to a maximum of 100 (defaults to 20).
- The `query` parameter accepts case-insensitive epicenter names in either English or Japanese characters.
- For weather and alert monitoring alongside seismic activity, see [jma-go-jp/get-warnings](get-warnings.md) and [jma-go-jp/get-forecast](get-forecast.md).
- Data comes from Japan Meteorological Agency and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jma-go-jp/list-earthquakes.json`](../../../catalog/models/jma-go-jp/list-earthquakes.json) · Store page: https://www.sandbase.ai/model/jma-go-jp/list-earthquakes
