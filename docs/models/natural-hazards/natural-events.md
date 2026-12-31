# Natural Hazards Events API: pricing, parameters and code examples

`natural-hazards/natural-events` · data API · Natural Hazards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/natural-hazards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=natural-hazards%2Fnatural-events#inspect)

**Price:** $0.048 per run in this example (actual price may vary) · **Modes:** sync

List active and concluded natural hazard events including wildfires, storms, volcanoes, and sea ice. Filter by category, open or closed status, and historical lookback windows up to 365 days.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.048 |
| limit=50 | 0.048 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.048 * Math.ceil(Math.min(50.0, Math.max(1.0, (params.limit ?? 50) * 1.0)) / 50.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=natural-hazards%2Fnatural-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=natural-hazards%2Fnatural-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "natural-hazards/natural-events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('natural-hazards/natural-events', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("natural-hazards/natural-events", {});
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
	result, err := c.Run(ctx, "natural-hazards/natural-events", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/natural-hazards/natural-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `days` | integer |  | How many days to look back, 1 to 365; 30 when left out.  |
| `limit` | integer |  | Rows to return, 1 to 50 (default 50). Billed per block of 50 rows. default `50`; range 1–50 |
| `status` | string |  | open for ongoing events (default) or closed for events that ended.  |
| `category` | string |  | Event category from event_categories; wildfires, volcanoes, severeStorms, seaLakeIce and floods usually have events.  |

## Details

This endpoint returns records of natural hazard events around the globe with coordinates, timestamps, and magnitude measurements. Optional query parameters allow filtering by event category, open or closed status, and day lookback window. Each record includes links to external sources and tracking identifiers.

### Use cases

- Plotting active wildfires and tropical storms on geographic map interfaces.
- Tracking iceberg locations and sea ice extent in polar waters.
- Auditing regional natural hazard occurrences across the preceding 365 days.
- Informing environmental research tools with recent flood and volcanic activity records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/natural-hazards/natural-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Event category from event_categories; wildfires, volcanoes, severeStorms, seaLakeIce and floods usually have events. |
| `days` | integer | No | How many days to look back, 1 to 365; 30 when left out. |
| `status` | string | No | open for ongoing events (default) or closed for events that ended. |
| `limit` | integer | No | Rows to return, 1 to 50 (default 50). Billed per block of 50 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "natural_events",
  "count": 33,
  "platform": "natural_hazards",
  "results": [
    {
      "attribution": "Natural event index from NASA EONET (https://eonet.gsfc.nasa.gov); original source links provided per event; not an official NASA product.",
      "categories": [
        "severeStorms"
      ],
      "category_labels": [
        "Severe Storms"
      ],
      "collected_at": "2026-12-27T14:53:48+00:00",
      "event_id": "EONET_27376",
      "is_closed": false,
      "latest_event_at": "2026-12-25T06:00:00+00:00",
      "latitude": -15.3,
      "license": "CC0-1.0",
      "longitude": -148.9,
      "magnitude_unit": "kts",
      "magnitude_value": 35,
      "platform": "natural_hazards",
      "rank": 1,
      "source": "nasa_eonet",
      "source_links": [
        {
          "id": "JTWC",
          "url": "https://www.metoc.navy.mil/jtwc/products/sh0827.tcw"
        }
      ],
      "title": "Tropical Cyclone 08P",
      "url": "https://eonet.gsfc.nasa.gov/api/v3/events/EONET_27376"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].event_id` | Unique identifier assigned to the event. |
| `results[].title` | Descriptive name of the natural event. |
| `results[].categories[]` | Category identifier associated with the hazard type. |
| `results[].category_labels[]` | Human-readable label for the event category. |
| `results[].latitude` | Latitude coordinate where the event was recorded. |
| `results[].longitude` | Longitude coordinate where the event was recorded. |
| `results[].magnitude_value` | Numeric magnitude or size recorded for the event. |
| `results[].magnitude_unit` | Unit of measurement applied to the magnitude value. |
| `results[].is_closed` | Flag indicating whether the event has ended. |
| `results[].source_links[].url` | Web address for original source documentation of the event. |

### Notes

- The limit parameter accepts integers from 1 to 50, with a maximum of 50 results per call and no pagination.
- The days parameter defaults to 30 and accepts values between 1 and 365.
- The status parameter defaults to open for active hazards and can be set to closed for ended events.

### Pricing

$0.048 per block of 50 rows: the default 50 rows cost $0.048, up to 50 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/natural-hazards/natural-events.json`](../../../catalog/models/natural-hazards/natural-events.json) · Store page: https://www.sandbase.ai/model/natural-hazards/natural-events
