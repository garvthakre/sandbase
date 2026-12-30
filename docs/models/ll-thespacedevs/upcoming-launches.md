# Launch Library 2 Upcoming Launches API: pricing, parameters and code examples

`ll-thespacedevs/upcoming-launches` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Fupcoming-launches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding the next launches of a provider or rocket, or a launch's id before get_launch.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fupcoming-launches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fupcoming-launches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/upcoming-launches"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/upcoming-launches', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/upcoming-launches", {});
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
	result, err := c.Run(ctx, "ll-thespacedevs/upcoming-launches", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/upcoming-launches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Launches per page.  |
| `rocket` | string |  | Rocket name fragment, matched case-insensitively against the launcher's full name, such as Starship or Falcon 9.  |
| `search` | string |  | Free text matched against launch, mission, provider and rocket names, such as 'Flight 15' or 'Starlink'.  |
| `status` | array |  | Only launches in these statuses.  |
| `provider` | string |  | Launch service provider, such as SpaceX, Rocket Lab, ULA, Blue Origin. Other names must match the API's exact provider name.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |

## Details

This endpoint returns a list of upcoming orbital and notable suborbital space launches sorted in NET (no earlier than) order. It accepts optional filter parameters including launch provider, rocket model name, launch status, and free-text search keywords. Recently completed launches also remain in the list for a few hours after flight.

### Use cases

- Displaying a schedule of upcoming space launches on an operations dashboard.
- Monitoring scheduled launch dates for specific rocket configurations such as Falcon 9 or Starship.
- Tracking upcoming missions from specific launch service providers like SpaceX or Rocket Lab.
- Retrieving unique launch IDs to query detailed mission information in [ll-thespacedevs/get-launch](get-launch.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/upcoming-launches" \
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
| `provider` | string | No | Launch service provider, such as SpaceX, Rocket Lab, ULA, Blue Origin. Other names must match the API's exact provider name. |
| `rocket` | string | No | Rocket name fragment, matched case-insensitively against the launcher's full name, such as Starship or Falcon 9. |
| `search` | string | No | Free text matched against launch, mission, provider and rocket names, such as 'Flight 15' or 'Starlink'. |
| `status` | array<string> | No | Only launches in these statuses. |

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
      "seconds_to_net": -21897,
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
  "observed_at_ms": 1798472961870,
  "offset": 0,
  "query": {
    "provider": null,
    "rocket": null,
    "search": null,
    "status": []
  },
  "source_url": "https://ll.thespacedevs.com/2.3.0/launches/upcoming/?mode=normal&limit=10&offset=0",
  "total": 464
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of launch records returned in the current response page. |
| `total` | The total number of upcoming launches matching the query criteria. |
| `launches[].id` | The unique UUID identifier for the launch. |
| `launches[].name` | The descriptive title of the launch, usually combining the rocket name and mission payload. |
| `launches[].net` | The earliest estimated launch date and time in ISO 8601 UTC format. |
| `launches[].seconds_to_net` | The number of seconds remaining until the NET timestamp, which is negative for flights that have already lifted off. |
| `launches[].status_name` | The human-readable state of the launch, such as 'Go for Launch' or 'Payload Deployed'. |
| `launches[].launch_service_provider.name` | The formal name of the company or agency conducting the launch. |
| `launches[].rocket.full_name` | The complete name and variant designation of the launch vehicle. |
| `launches[].pad.name` | The specific launch pad or complex used for the mission. |

### Notes

- Use the 'continuation' parameter with the cursor value from an earlier response to paginate through subsequent records.
- Filter values for 'provider' and 'rocket' perform case-insensitive matching, while 'status' accepts an array of status strings.
- The underlying service limits anonymous calls to 15 requests per hour per IP address before returning rate-limit errors.
- For missions that have concluded and left this feed, query [ll-thespacedevs/previous-launches](previous-launches.md) to view historical flight records.
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/upcoming-launches.json`](../../../catalog/models/ll-thespacedevs/upcoming-launches.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/upcoming-launches
