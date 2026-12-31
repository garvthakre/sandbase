# USGS Earthquake Catalog Event Search API: pricing, parameters and code examples

`earthquake-usgs/search` · data API · USGS Earthquake Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usgs-earthquake-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=earthquake-usgs%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find earthquakes (or other seismic events) in a time window, region or magnitude range: recent significant quakes, a historical sequence, quakes near a site.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=earthquake-usgs%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=earthquake-usgs%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "earthquake-usgs/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('earthquake-usgs/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("earthquake-usgs/search", {});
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
	result, err := c.Run(ctx, "earthquake-usgs/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/earthquake-usgs/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Events per page.  |
| `cursor` | string |  | next_cursor from the previous page of the same search. Pattern: ^[0-9]{1,5}$.  |
| `end_time` | string |  | Latest origin time (inclusive), UTC, same formats. A bare date means 00:00:00 of that day. Defaults to now. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]{1,3})?)?)?Z?$.  |
| `latitude` | number |  | Circle center latitude; requires longitude and max_radius_km.  |
| `order_by` | string |  | Newest first (time), oldest first, largest first (magnitude) or smallest first.  |
| `longitude` | number |  | Circle center longitude.  |
| `event_type` | string |  | ComCat event type, e.g. earthquake, explosion, quarry blast. Defaults to every type. Pattern: ^[a-z][a-z ]{0,39}$.  |
| `start_time` | string |  | Earliest origin time, UTC: YYYY-MM-DD or YYYY-MM-DDTHH:MM[:SS[.fff]][Z]. Defaults to 30 days ago. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]{1,3})?)?)?Z?$.  |
| `alert_level` | string |  | Only events with this PAGER alert level.  |
| `max_depth_km` | number |  | Max depth km.  |
| `max_latitude` | number |  | Rectangle north edge.  |
| `min_depth_km` | number |  | Min depth km.  |
| `min_latitude` | number |  | Rectangle south edge. Rectangle edges may be given in any subset; do not combine with the circle.  |
| `max_longitude` | number |  | Rectangle east edge.  |
| `max_magnitude` | number |  | Max magnitude.  |
| `max_radius_km` | number |  | Circle radius in kilometres.  |
| `min_longitude` | number |  | Rectangle west edge; values beyond +/-180 let a rectangle cross the antimeridian.  |
| `min_magnitude` | number |  | Min magnitude.  |

## Details

Returns a list of seismic events from the USGS ComCat database matching geographic, temporal, and magnitude criteria. All search parameters are optional, defaulting to events from the past 30 days up to the current time. Output includes normalized location coordinates, magnitude, depth, PAGER alert level, and reporting status.

### Use cases

- Query earthquakes above a specific magnitude threshold that occurred within a defined bounding box or circular radius.
- Retrieve historical seismic event sequences over a custom UTC time window.
- Monitor recent high-significance earthquakes filtered by PAGER alert level.
- Collect events of specific categories, such as quarry blasts or explosions, for regional activity monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/earthquake-usgs/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `alert_level` | string | No | Only events with this PAGER alert level. |
| `cursor` | string | No | next_cursor from the previous page of the same search. Pattern: ^[0-9]{1,5}$. |
| `end_time` | string | No | Latest origin time (inclusive), UTC, same formats. A bare date means 00:00:00 of that day. Defaults to now. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]{1,3})?)?)?Z?$. |
| `event_type` | string | No | ComCat event type, e.g. earthquake, explosion, quarry blast. Defaults to every type. Pattern: ^[a-z][a-z ]{0,39}$. |
| `latitude` | number | No | Circle center latitude; requires longitude and max_radius_km. |
| `limit` | number | No | Events per page. |
| `longitude` | number | No | Circle center longitude. |
| `max_depth_km` | number | No | Max depth km. |
| `max_latitude` | number | No | Rectangle north edge. |
| `max_longitude` | number | No | Rectangle east edge. |
| `max_magnitude` | number | No | Max magnitude. |
| `max_radius_km` | number | No | Circle radius in kilometres. |
| `min_depth_km` | number | No | Min depth km. |
| `min_latitude` | number | No | Rectangle south edge. Rectangle edges may be given in any subset; do not combine with the circle. |
| `min_longitude` | number | No | Rectangle west edge; values beyond +/-180 let a rectangle cross the antimeridian. |
| `min_magnitude` | number | No | Min magnitude. |
| `order_by` | string | No | Newest first (time), oldest first, largest first (magnitude) or smallest first. |
| `start_time` | string | No | Earliest origin time, UTC: YYYY-MM-DD or YYYY-MM-DDTHH:MM[:SS[.fff]][Z]. Defaults to 30 days ago. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}(T[0-9]{2}:[0-9]{2}(:[0-9]{2}(\.[0-9]{1,3})?)?)?Z?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "events": [
    {
      "alert": null,
      "azimuthal_gap_deg": 29,
      "cdi": null,
      "code": "41381511",
      "depth_km": 3.23,
      "event_type": "earthquake",
      "felt": null,
      "id": "ci41381511",
      "ids": [
        "ci41381511"
      ],
      "latitude": 33.168,
      "longitude": -116.38883,
      "magnitude": 0.96,
      "magnitude_type": "ml",
      "min_distance_deg": 0.09949,
      "mmi": null,
      "network": "ci",
      "place": "10 km S of Borrego Springs, CA",
      "product_types": [
        "nearby-cities"
      ],
      "rms_s": 0.2,
      "significance": 14,
      "sources": [
        "ci"
      ],
      "stations": 47,
      "status": "automatic",
      "time": "2026-12-28T16:34:47.990Z",
      "title": "M 1.0 - 10 km S of Borrego Springs, CA",
      "tsunami": false,
      "updated": "2026-12-28T16:38:15.574Z",
      "url": "https://earthquake.usgs.gov/earthquakes/eventpage/ci41381511"
    }
  ],
  "next_cursor": "51",
  "source_url": "https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&orderby=time&limit=51&offset=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of events returned in the current response page. |
| `next_cursor` | Pagination cursor string to pass into the cursor parameter of the next request. |
| `events[].id` | Unique USGS identifier for the seismic event. |
| `events[].time` | Origin time of the event formatted as an ISO-8601 UTC timestamp. |
| `events[].latitude` | Geographic latitude of the epicenter in decimal degrees. |
| `events[].longitude` | Geographic longitude of the epicenter in decimal degrees. |
| `events[].depth_km` | Depth of the event epicenter below the surface in kilometers. |
| `events[].magnitude` | Preferred magnitude calculated for the event. |
| `events[].place` | Textual description of the geographic location relative to nearby populated places. |
| `events[].tsunami` | Boolean flag indicating whether a tsunami warning or advisory was issued. |

### Notes

- Time filters `start_time` and `end_time` accept ISO-8601 UTC strings (`YYYY-MM-DD` or `YYYY-MM-DDTHH:MM[:SS[.fff]][Z]`), defaulting to the last 30 days up to the current time.
- Spatial searches can be performed using either a bounding rectangle (`min_latitude`, `max_latitude`, `min_longitude`, `max_longitude`) or a point and radius (`latitude`, `longitude`, `max_radius_km`), but the two methods must not be combined.
- Results are paginated using the `next_cursor` value supplied in the response as the `cursor` parameter in the subsequent request.
- For full ShakeMap, PAGER summaries, and Did You Feel It (DYFI) intensity details for a specific quake, use [earthquake-usgs/event](event.md).
- Data comes from USGS Earthquake Catalog and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/earthquake-usgs/search.json`](../../../catalog/models/earthquake-usgs/search.json) · Store page: https://www.sandbase.ai/model/earthquake-usgs/search
