# GO Tracker Lines API: pricing, parameters and code examples

`gotracker-ca/lines` · data API · GO Tracker · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/go-tracker.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gotracker-ca%2Flines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up station and line codes for the other functions, list the stations on a line, or map a trip number to its line.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Flines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gotracker-ca%2Flines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gotracker-ca/lines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gotracker-ca/lines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gotracker-ca/lines", {});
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
	result, err := c.Run(ctx, "gotracker-ca/lines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gotracker-ca/lines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `line` | string |  | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville.  |

## Details

This API returns GO Transit rail lines along with their stations in sequential order and scheduled trip patterns. It accepts an optional line code or line name to filter for a single corridor, or returns all active lines when passed an empty request.

### Use cases

- Retrieve station codes and location IDs required for querying station departures or alerts.
- Map scheduled trip numbers to their corresponding GO Transit train lines.
- Plot the ordered sequence of stations and their geographic coordinates for a line on a map.
- Check whether connecting bus services operate at specific rail stations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gotracker-ca/lines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `line` | string | No | Line code or name: BR Barrie, GT Kitchener, LE Lakeshore East, LW Lakeshore West, MI Milton, RH Richmond Hill, ST Stouffville. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "lines": [
    {
      "code": "BR",
      "name": "Barrie",
      "stations": [
        {
          "code": "UN",
          "has_bus": false,
          "latitude": 43.6456261,
          "location_id": 1,
          "longitude": -79.3783951,
          "name": "Union Station"
        }
      ],
      "trips": [
        {
          "name": "Union Station 16:54 - Aurora GO 17:44",
          "trip_number": "6325"
        }
      ]
    }
  ],
  "observed_at_ms": 1798473490072,
  "source_url": "https://www.gotracker.ca/gotracker/mobile/proxy/web/Info/TripPatterns/Train"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of rail lines returned in the response. |
| `lines[].code` | Two-letter abbreviation code for the rail line, such as BR or GT. |
| `lines[].name` | Full name of the rail line corridor. |
| `lines[].stations[].code` | Two-letter station identifier code. |
| `lines[].stations[].location_id` | Numeric location identifier assigned to the station. |
| `lines[].stations[].latitude` | Station geographic latitude in decimal degrees. |
| `lines[].stations[].longitude` | Station geographic longitude in decimal degrees. |
| `lines[].stations[].has_bus` | Boolean indicator showing if bus routes connect at this station. |
| `lines[].trips[].trip_number` | Identifier string for a specific scheduled train trip. |
| `observed_at_ms` | Unix timestamp in milliseconds when the line information was retrieved. |

### Notes

- Omit the line parameter or pass an empty object to fetch all rail lines, or supply a line code such as BR, GT, LE, LW, MI, RH, or ST.
- Stations in the stations array are listed in travel order along the rail line.
- Station codes obtained from this endpoint can be used to query [gotracker-ca/station-departures](station-departures.md), while trip numbers can be looked up in [gotracker-ca/trip-detail](trip-detail.md).
- Data comes from GO Tracker and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gotracker-ca/lines.json`](../../../catalog/models/gotracker-ca/lines.json) · Store page: https://www.sandbase.ai/model/gotracker-ca/lines
