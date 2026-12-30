# USGS Earthquake Catalog Event API: pricing, parameters and code examples

`earthquake-usgs/event` · data API · USGS Earthquake Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usgs-earthquake-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=earthquake-usgs%2Fevent#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up one known earthquake's authoritative parameters and impact estimates: how strong the shaking was, the PAGER alert and whether fatalities or economic losses drove it, how many people reported feeling it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=earthquake-usgs%2Fevent#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=earthquake-usgs%2Fevent#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "earthquake-usgs/event", "id": "us6000jllz"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('earthquake-usgs/event', {'id': 'us6000jllz'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("earthquake-usgs/event", {
  "id": "us6000jllz"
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
	result, err := c.Run(ctx, "earthquake-usgs/event", sandbase.Params{
		"id": "us6000jllz",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/earthquake-usgs/event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | ComCat event id such as us6000jllz or official20110311054624120_30 (case-insensitive). Pass id or url, not both. Pattern: ^[A-Za-z0-9_-]{2,64}$.  |
| `url` | string |  | USGS event page URL, https://earthquake.usgs.gov/earthquakes/eventpage/<id>[/...].  |

## Details

This API retrieves authoritative details and impact summaries for a specific earthquake from the USGS Comprehensive Earthquake Catalog (ComCat). It requires either a unique ComCat event ID or a USGS event page URL to resolve the event. The response returns normalized hypocenter data alongside curated summaries for ShakeMap, PAGER, and Did You Feel It? products.

### Use cases

- Assess post-disaster impact severity using PAGER fatality and economic loss alert levels.
- Retrieve maximum instrumental shaking intensity and version information from ShakeMap.
- Evaluate citizen-reported shaking intensity and submission counts via Did You Feel It? (DYFI).
- Look up definitive origin time, coordinates, depth, and magnitude for an earthquake found via search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/earthquake-usgs/event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "us6000jllz"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | ComCat event id such as us6000jllz or official20110311054624120_30 (case-insensitive). Pass id or url, not both. Pattern: ^[A-Za-z0-9_-]{2,64}$. |
| `url` | string | No | USGS event page URL, https://earthquake.usgs.gov/earthquakes/eventpage/<id>[/...]. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dyfi": {
    "max_cdi": 9.1,
    "responses": 3182,
    "source": "us",
    "updated": "2026-04-13T23:32:30.032Z"
  },
  "event": {
    "alert": "red",
    "azimuthal_gap_deg": 17,
    "cdi": 9.1,
    "code": "6000jllz",
    "depth_km": 10,
    "event_type": "earthquake",
    "felt": 3182,
    "id": "us6000jllz",
    "ids": [
      "us6000jllz"
    ],
    "latitude": 37.2256,
    "longitude": 37.0143,
    "magnitude": 7.8,
    "magnitude_type": "mww",
    "min_distance_deg": 0.165,
    "mmi": 9.537,
    "network": "us",
    "place": "Pazarcik earthquake, Kahramanmaras earthquake sequence",
    "product_types": [
      "dyfi"
    ],
    "rms_s": 0.66,
    "significance": 2910,
    "sources": [
      "us"
    ],
    "stations": 266,
    "status": "reviewed",
    "time": "2023-02-06T01:17:34.342Z",
    "title": "M 7.8 - Pazarcik earthquake, Kahramanmaras earthquake sequence",
    "tsunami": false,
    "updated": "2026-04-13T23:32:30.032Z",
    "url": "https://earthquake.usgs.gov/earthquakes/eventpage/us6000jllz"
  },
  "pager": {
    "alert_level": "red",
    "economic_alert": "red",
    "fatality_alert": "red",
    "max_mmi": 9,
    "review_status": "automatic",
    "source": "us",
    "summary_alert": "economic",
    "updated": "2023-04-14T18:13:56.124Z"
  },
  "shakemap": {
    "map_status": "automatic",
    "max_mmi": 9.537,
    "review_status": "automatic",
    "source": "us",
    "updated": "2025-09-03T17:52:20.993Z",
    "version": "19"
  },
  "source_url": "https://earthquake.usgs.gov/fdsnws/event/1/query?eventid=us6000jllz&format=geojson"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `event.id` | The preferred ComCat identifier for the earthquake event. |
| `event.magnitude` | The calculated magnitude of the earthquake as a float. |
| `event.depth_km` | The focal depth of the earthquake origin in kilometers. |
| `event.time` | The origin time of the earthquake in UTC ISO 8601 format. |
| `event.mmi` | The maximum estimated Instrumental Intensity from ShakeMap on the Modified Mercalli Intensity scale. |
| `pager.alert_level` | The overall PAGER impact alert level, such as green, yellow, orange, or red. |
| `pager.summary_alert` | The primary factor that determined the overall PAGER alert level, such as economic or fatality. |
| `dyfi.max_cdi` | The maximum reported Community Decimal Intensity calculated from citizen responses. |
| `dyfi.responses` | The total number of Did You Feel It? response questionnaires submitted for this event. |
| `shakemap.max_mmi` | The maximum estimated ground shaking intensity reported by the preferred ShakeMap. |

### Notes

- You must pass either `id` or `url`, but not both in the same request.
- Historical or alternative event IDs (such as legacy regional catalog IDs) automatically resolve to the preferred ComCat event ID.
- Product summary objects (`pager`, `shakemap`, `dyfi`) return `null` if the respective model or product has not been generated for the event.
- If you do not already have an event ID, locate one using [earthquake-usgs/search](search.md).
- Data comes from USGS Earthquake Catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/earthquake-usgs/event.json`](../../../catalog/models/earthquake-usgs/event.json) · Store page: https://www.sandbase.ai/model/earthquake-usgs/event
