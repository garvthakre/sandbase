# NASA FIRMS active fire detections Fires Area API: pricing, parameters and code examples

`firms-modaps-eosdis-nasa/fires-area` · data API · NASA FIRMS active fire detections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-firms-active-fire-detections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=firms-modaps-eosdis-nasa%2Ffires-area#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Current hotspots around one place (an air base, a city, a park) rather than a whole file.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Ffires-area#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Ffires-area#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "firms-modaps-eosdis-nasa/fires-area", "area": "46.0,29.0,50.0,32.0", "source": "VIIRS_SNPP_NRT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('firms-modaps-eosdis-nasa/fires-area', {'area': '46.0,29.0,50.0,32.0', 'source': 'VIIRS_SNPP_NRT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("firms-modaps-eosdis-nasa/fires-area", {
  "area": "46.0,29.0,50.0,32.0",
  "source": "VIIRS_SNPP_NRT"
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
	result, err := c.Run(ctx, "firms-modaps-eosdis-nasa/fires-area", sandbase.Params{
		"area": "46.0,29.0,50.0,32.0",
		"source": "VIIRS_SNPP_NRT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/firms-modaps-eosdis-nasa/fires-area` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area` | string | yes | `world` or `west,south,east,north` in decimal degrees (longitude -180..180, latitude -90..90, west < east, south < north). Pattern: ^(world\|-?\d{1,3}(\.\d+)?,-?\d{1,2}(\.\d+)?,-?\d{1,3}(\.\d+)?,-?\d{1,2}(\.\d+)?)$.  |
| `date` | string |  | Last day of the range, UTC. Keyed mode passes it to the API; keyless mode only accepts dates covered by the 7-day files. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `limit` | number |  | Maximum records returned; `truncated` says when more matched.  |
| `source` | string | yes | FIRMS source product name as used by /api/area. Keyless mode maps the NRT products to the file families; the `_SP` archives need `map_key`.  |
| `map_key` | string |  | FIRMS MAP_KEY (32 lowercase hex characters, free by email at /api/map_key/). Omit to use the keyless files. Pattern: ^[0-9a-f]{32}$.  |
| `day_range` | number |  | Days of data ending at `date` (or now). Each day counts as one transaction against the key's 5000 per 10 minutes. 1 is the current UTC date only, so it is empty until that day's first overpass is published; pass 2 to…  |

## Details

This API returns active fire detection hotspots within a designated geographical bounding box or globally over a 1- to 5-day window. It requires an `area` coordinate string and a satellite sensor `source` identifier. Optional parameters allow filtering by UTC date, day range, result limits, and MAP_KEY authentication for historical or standard processing archives.

### Use cases

- Monitoring near-real-time wildfire outbreaks within the boundaries of a national park or protected forest.
- Checking active thermal anomalies in proximity to industrial facilities or transportation corridors.
- Tracking agricultural burn activity across a specific municipal or agricultural district over the past 48 hours.
- Assessing active hotspot detections near an airport or air base during ongoing regional fire events.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/firms-modaps-eosdis-nasa/fires-area" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"area": "46.0,29.0,50.0,32.0", "source": "VIIRS_SNPP_NRT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area` | string | Yes | `world` or `west,south,east,north` in decimal degrees (longitude -180..180, latitude -90..90, west < east, south < north). Pattern: ^(world/-?\d{1,3}(\.\d+)?,-?\d{1,2}(\.\d+)?,-?\d{1,3}(\.\d+)?,-?\d{1,2}(\.\d+)?)$. |
| `date` | string | No | Last day of the range, UTC. Keyed mode passes it to the API; keyless mode only accepts dates covered by the 7-day files. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `day_range` | number | No | Days of data ending at `date` (or now). Each day counts as one transaction against the key's 5000 per 10 minutes. 1 is the current UTC date only, so it is empty until that day's first overpass is published; pass 2 to include yesterday. |
| `limit` | number | No | Maximum records returned; `truncated` says when more matched. |
| `map_key` | string | No | FIRMS MAP_KEY (32 lowercase hex characters, free by email at /api/map_key/). Omit to use the keyless files. Pattern: ^[0-9a-f]{32}$. |
| `source` | string | Yes | FIRMS source product name as used by /api/area. Keyless mode maps the NRT products to the file families; the `_SP` archives need `map_key`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": "46.0,29.0,50.0,32.0",
  "bbox": {
    "east": 50,
    "north": 32,
    "south": 29,
    "west": 46
  },
  "count": 0,
  "date": null,
  "day_range": 1,
  "matched": 0,
  "mode": "active_fire_file",
  "observed_at_ms": 1798476184291,
  "publication_id": "SUOMI_VIIRS_C2_Northern_and_Central_Africa_24h.csv@fe0401e40606fd90dd4cf24dff508a93539089a4aecf701e2a3c85851fe9bf40",
  "published_at": "2026-11-12T15:50:09Z",
  "records": [],
  "retrieved_at": "2026-12-28T16:43:04Z",
  "source": "VIIRS_SNPP_NRT",
  "source_url": "https://firms.modaps.eosdis.nasa.gov/data/active_fire/suomi-npp-viirs-c2/csv/SUOMI_VIIRS_C2_Northern_and_Central_Africa_24h.csv",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `area` | The requested bounding coordinates in decimal degrees formatted as west,south,east,north, or the string world. |
| `bbox.east` | Eastern boundary longitude of the bounding box in decimal degrees. |
| `bbox.north` | Northern boundary latitude of the bounding box in decimal degrees. |
| `count` | Number of fire detection records included in the current response. |
| `matched` | Total number of fire detections matching the area and date criteria before truncation. |
| `mode` | Execution method used to retrieve the data, indicating whether it was pulled from an active fire file or directly from the keyed API. |
| `published_at` | ISO 8601 UTC timestamp indicating when the underlying active fire source file was published. |
| `records` | Array containing individual fire detection record objects. |
| `source` | The satellite product identifier queried, such as VIIRS_SNPP_NRT. |
| `truncated` | Boolean flag indicating true if the matching records exceeded the requested limit. |

### Notes

- The `area` parameter requires coordinates formatted as `west,south,east,north` in decimal degrees, where west is strictly less than east and south is strictly less than north.
- A `day_range` of 1 queries only the current UTC day and will return empty results until the first satellite overpass of the day is processed and published.
- Standard processing archives (`_SP` sources) and dates older than the 7-day rolling window require a 32-character hexadecimal `map_key`.
- Check satellite update schedules and processing latency across platforms using [firms-modaps-eosdis-nasa/source-status](source-status.md).
- Data comes from NASA FIRMS active fire detections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/firms-modaps-eosdis-nasa/fires-area.json`](../../../catalog/models/firms-modaps-eosdis-nasa/fires-area.json) · Store page: https://www.sandbase.ai/model/firms-modaps-eosdis-nasa/fires-area
