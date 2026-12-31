# Launch Library 2 Live Countdown and Status API: pricing, parameters and code examples

`ll-thespacedevs/get-launch` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Fget-launch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Live countdown and Go/Hold status for one launch, such as Starship Flight 15, or its webcast and latest change.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fget-launch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fget-launch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/get-launch", "id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/get-launch', {'id': '912a8aee-8fc2-47b4-81a5-040fa0e0a36f'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/get-launch", {
  "id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f"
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
	result, err := c.Run(ctx, "ll-thespacedevs/get-launch", sandbase.Params{
		"id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/get-launch` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Launch UUID, from upcoming_launches. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$.  |
| `url` | string |  | An ll.thespacedevs.com/2.x/launches/<id>/ URL or a spacelaunchnow.me/launch/<slug> page.  |
| `slug` | string |  | Launch slug, such as starship-starlink-group-31-2-starship-flight-15. Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API returns comprehensive data for a single spaceflight identified by its UUID, text slug, or public launch URL. Returned fields include launch status, target launch time (NET), launch window timings, pad coordinates, rocket configuration, mission parameters, chronological status updates, and webcast links.

### Use cases

- Display a live countdown and Go/Hold status widget for an upcoming rocket launch.
- Embed official live stream links and broadcast schedules for a mission onto a tracking dashboard.
- Log real-time launch operations updates such as holds, scrubs, and stage separations.
- Retrieve launch pad geographic coordinates and location details to plot on a map.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/get-launch" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Launch UUID, from upcoming_launches. Pattern: ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$. |
| `slug` | string | No | Launch slug, such as starship-starlink-group-31-2-starship-flight-15. Pattern: ^[A-Za-z0-9-]+$. |
| `url` | string | No | An ll.thespacedevs.com/2.x/launches/<id>/ URL or a spacelaunchnow.me/launch/<slug> page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://ll.thespacedevs.com/2.3.0/launches/912a8aee-8fc2-47b4-81a5-040fa0e0a36f/",
  "failreason": null,
  "flightclub_url": null,
  "id": "912a8aee-8fc2-47b4-81a5-040fa0e0a36f",
  "image_url": "https://thespacedevs-prod.nyc3.digitaloceanspaces.com/media/images/vega-c_image_20220713154437.jpg",
  "info_urls": [
    {
      "source": null,
      "title": null,
      "url": "https://api.avio.it/assets/54e645f3-aa14-4f3c-926f-3342f8627a93/LAUNCH-KIT-eng_web.pdf"
    }
  ],
  "last_updated": "2026-12-28T16:46:13Z",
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
  "observed_at_ms": 1798476403792,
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
  "seconds_to_net": -25339,
  "slug": "vega-c-iride-1",
  "source_url": "https://ll.thespacedevs.com/2.3.0/launches/912a8aee-8fc2-47b4-81a5-040fa0e0a36f/?mode=detailed",
  "status": "Success",
  "status_description": "The launch vehicle successfully inserted its payload(s) into the target orbit(s).",
  "status_name": "Launch Successful",
  "updates": [
    {
      "comment": "Launch success.",
      "created_by": "Cosmic_Penguin",
      "created_on": "2026-12-28T16:46:00Z",
      "info_url": "https://www.esa.int/articles/about-us/directorates/earth-observation-programmes/iride/six-radar-satellites-join-italy-s-iride"
    }
  ],
  "weather_concerns": null,
  "webcast_live": false,
  "webcasts": [
    {
      "end_time": "2026-12-28T11:49:04Z",
      "live": false,
      "publisher": "Avio SpA",
      "source": "youtube.com",
      "start_time": "2026-12-28T09:22:26Z",
      "title": "Vega C | Flight VV31 | IRIDE Nimbus SAR | Avio",
      "url": "https://www.youtube.com/watch?v=bWJNVIyAQ1U"
    }
  ],
  "window_end": "2026-12-28T09:44:25Z",
  "window_start": "2026-12-28T09:44:25Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique launch identifier formatted as a UUID. |
| `status` | The high-level status of the launch, such as Success, Failure, or Go. |
| `net` | The No Earlier Than launch timestamp in ISO 8601 UTC format. |
| `seconds_to_net` | The number of seconds remaining until the target launch time, returning a negative integer if the time has passed. |
| `pad.location` | The geographical location and name of the launch site. |
| `rocket.full_name` | The full vehicle name including variant and configuration details. |
| `updates[].comment` | A chronological text log entry describing status changes, holds, slips, or flight milestones. |
| `webcast_live` | A boolean indicating whether an associated broadcast stream is currently live. |
| `webcasts[].url` | Direct URL to an external live stream or recorded video covering the launch. |

### Notes

- Provide either an id, slug, or url parameter; using id is recommended because slugs can change if a launch is renamed.
- Anonymous requests are rate-limited to 15 calls per hour per IP address.
- You can discover launch UUIDs by querying [ll-thespacedevs/upcoming-launches](upcoming-launches.md) or [ll-thespacedevs/previous-launches](previous-launches.md).
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/get-launch.json`](../../../catalog/models/ll-thespacedevs/get-launch.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/get-launch
