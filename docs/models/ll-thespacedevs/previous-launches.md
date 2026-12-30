# Launch Library 2 Previous Launches API: pricing, parameters and code examples

`ll-thespacedevs/previous-launches` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Fprevious-launches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Launch history and outcomes: the last flights of a rocket or provider, failures in a period, or a past launch's id before get_launch for its updates and webcasts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fprevious-launches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fprevious-launches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/previous-launches"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/previous-launches', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/previous-launches", {});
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
	result, err := c.Run(ctx, "ll-thespacedevs/previous-launches", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/previous-launches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Launches per page.  |
| `net_to` | string |  | Latest NET, inclusive: a UTC date (a bare date covers the whole day) or timestamp.  |
| `rocket` | string |  | Rocket name fragment, matched case-insensitively against the launcher's full name, such as Starship or Falcon 9.  |
| `search` | string |  | Free text matched against launch, mission, provider and rocket names, such as 'Flight 15' or 'Starlink'.  |
| `status` | array |  | Only launches with these outcomes or statuses, such as success, failure or partial_failure.  |
| `net_from` | string |  | Earliest NET, inclusive: a UTC date (2025-01-01) or timestamp (2025-01-01T00:00:00Z).  |
| `provider` | string |  | Launch service provider, such as SpaceX, Rocket Lab, ULA, Blue Origin. Other names must match the API's exact provider name.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

Returns historical rocket launches sorted by most recent first, with detailed records covering vehicle configurations, launch sites, mission objectives, and flight outcomes. Queries can be filtered by launch service provider, rocket name, date range, free-text search, and status. It requires no mandatory parameters, returning the latest past launches by default.

### Use cases

- Audit recent flight outcomes and failure reasons for a specific launch provider.
- Retrieve the operational launch history of a specific rocket model over a defined date range.
- Search for past mission records using free-text terms such as payload or mission names.
- Find past launch identifiers to fetch detailed updates and webcasts using [ll-thespacedevs/get-launch](get-launch.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/previous-launches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `limit` | number | No | Launches per page. |
| `net_from` | string | No | Earliest NET, inclusive: a UTC date (2025-01-01) or timestamp (2025-01-01T00:00:00Z). |
| `net_to` | string | No | Latest NET, inclusive: a UTC date (a bare date covers the whole day) or timestamp. |
| `provider` | string | No | Launch service provider, such as SpaceX, Rocket Lab, ULA, Blue Origin. Other names must match the API's exact provider name. |
| `rocket` | string | No | Rocket name fragment, matched case-insensitively against the launcher's full name, such as Starship or Falcon 9. |
| `search` | string | No | Free text matched against launch, mission, provider and rocket names, such as 'Flight 15' or 'Starlink'. |
| `status` | array<string> | No | Only launches with these outcomes or statuses, such as success, failure or partial_failure. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "launches": [
    {
      "api_url": "https://ll.thespacedevs.com/2.3.0/launches/912a8aee-8fc2-47b4-81a5-040fa0e0a36f/",
      "failreason": null,
      "id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f",
      "image_url": "https://thespacedevs-prod.nyc3.digitaloceanspaces.com/media/images/vega-c_image_20220713154437.jpg",
      "last_updated": "2026-12-28T11:56:07Z",
      "launch_service_provider": {
        "abbrev": "Avio",
        "id": 159,
        "name": "Avio S.p.A",
        "type": "Commercial"
      },
      "mission": {
        "description": "First dedicated launch for the European Space Agency's IRIDE Earth observation constellation, with six Nimbus SAR satellites onboard.",
        "name": "IRIDE 1",
        "orbit": "Low Earth Orbit",
        "orbit_abbrev": "LEO",
        "type": "Earth Science"
      },
      "name": "Vega-C | IRIDE 1",
      "net": "2026-12-28T09:44:25Z",
      "net_precision": "Second",
      "pad": {
        "country_code": "GF",
        "id": 34,
        "latitude": 5.236,
        "location": "Guiana Space Centre, French Guiana",
        "longitude": -52.775,
        "map_url": "https://www.google.com/maps?q=5.236,-52.775",
        "name": "Ariane Launch Area 1 (ELV)",
        "timezone": "America/Cayenne"
      },
      "probability": null,
      "programs": [],
      "rocket": {
        "configuration_id": 127,
        "full_name": "Vega-C",
        "name": "Vega-C",
        "variant": null
      },
      "seconds_to_net": -21896,
      "slug": "vega-c-iride-1",
      "status": "Deployed",
      "status_description": "Deployment of the payload(s) has been confirmed.",
      "status_name": "Payload Deployed",
      "weather_concerns": null,
      "webcast_live": false,
      "window_end": "2026-12-28T09:44:25Z",
      "window_start": "2026-12-28T09:44:25Z"
    }
  ],
  "observed_at_ms": 1798472960071,
  "offset": 0,
  "query": {
    "net_from": null,
    "net_to": null,
    "provider": null,
    "rocket": null,
    "search": null,
    "status": []
  },
  "source_url": "https://ll.thespacedevs.com/2.3.0/launches/previous/?mode=normal&limit=10&offset=0",
  "total": 7722
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of launch records returned in the current response page. |
| `total` | The total number of past launches matching the query criteria. |
| `launches[].id` | Unique UUID string identifying the specific launch record. |
| `launches[].name` | The combined standard name of the rocket and mission. |
| `launches[].status` | The categorical outcome or operational status of the launch, such as Success or Deployed. |
| `launches[].failreason` | A text description explaining why the launch failed, or null if the mission was successful or unspecified. |
| `launches[].net` | The 'No Earlier Than' launch time represented as an ISO 8601 UTC timestamp. |
| `launches[].seconds_to_net` | The number of seconds relative to the NET time, which is negative for past launches. |
| `launches[].launch_service_provider.name` | The full commercial or institutional name of the organization conducting the launch. |
| `launches[].pad.location` | The geographical name and country of the launch facility. |

### Notes

- Date filters `net_from` and `net_to` accept UTC dates (YYYY-MM-DD) or full ISO 8601 timestamps (YYYY-MM-DDTHH:MM:SSZ).
- Pagination is handled using the `limit` parameter and the `continuation` cursor string from prior responses.
- The API is rate-limited to 15 requests per hour per IP address, shared across related endpoints like [ll-thespacedevs/upcoming-launches](upcoming-launches.md).
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/previous-launches.json`](../../../catalog/models/ll-thespacedevs/previous-launches.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/previous-launches
