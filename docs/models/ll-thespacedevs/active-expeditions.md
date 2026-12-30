# Launch Library 2 Active Expeditions API: pricing, parameters and code examples

`ll-thespacedevs/active-expeditions` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Factive-expeditions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who is aboard the ISS or Tiangong now, who commands it, and recent spacewalks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Factive-expeditions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Factive-expeditions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/active-expeditions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/active-expeditions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/active-expeditions", {});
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
	result, err := c.Run(ctx, "ll-thespacedevs/active-expeditions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/active-expeditions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `station` | string |  | Only this station, matched on its name: ISS, International Space Station, Tiangong or CSS.  |

## Details

Returns active space station expeditions, such as ISS and Tiangong missions, along with current crew members and associated spacewalks. Each record includes crew roles, agency affiliations, nationalities, and station details. Requests can optionally take a station name filter.

### Use cases

- Check who is currently commanding or living aboard the International Space Station or Tiangong.
- List recent and planned extravehicular activities (spacewalks) for an active station expedition.
- Display current space station crew rosters grouped by space agency and nationality.
- Monitor cumulative mission elapsed time and individual flight durations for station astronauts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/active-expeditions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `station` | string | No | Only this station, matched on its name: ISS, International Space Station, Tiangong or CSS. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "crew_aboard": 10,
  "expeditions": [
    {
      "api_url": "https://ll.thespacedevs.com/2.3.0/expeditions/168/",
      "crew": [
        {
          "agency": {
            "abbrev": "RFSA",
            "name": "Russian Federal Space Agency (ROSCOSMOS)"
          },
          "astronaut_id": 650,
          "in_space": true,
          "name": "Pyotr Dubrov",
          "nationalities": [
            "Russian"
          ],
          "role": "Commander",
          "spacewalks_count": null,
          "time_in_space": "P522DT3H38M25S"
        }
      ],
      "crew_count": 7,
      "end": null,
      "id": 168,
      "name": "Expedition 75",
      "spacewalks": [
        {
          "duration": "PT6H9M",
          "end": "2026-12-27T18:23:00Z",
          "id": 505,
          "location": "International Space Station",
          "name": "Expedition 75 EVA 8",
          "start": "2026-12-27T12:14:00Z"
        }
      ],
      "start": "2026-07-26T07:02:00Z",
      "station": {
        "founded": "1998-11-20",
        "id": 4,
        "name": "International Space Station",
        "orbit": "Low Earth Orbit",
        "owners": [
          "CSA"
        ],
        "status": "Active",
        "type": "Government"
      }
    }
  ],
  "observed_at_ms": 1798472959873,
  "query": {
    "station": null
  },
  "source_url": "https://ll.thespacedevs.com/2.3.0/expeditions/?mode=detailed&is_active=true&limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of active expeditions returned in the response. |
| `crew_aboard` | Total count of crew members currently assigned across the returned expeditions. |
| `expeditions[].name` | Designation of the active expedition, such as 'Expedition 75' or 'Shenzhou 24'. |
| `expeditions[].start` | ISO 8601 UTC timestamp marking when the expedition officially began. |
| `expeditions[].crew[].role` | Operational role assigned to the crew member, such as 'Commander' or 'Flight Engineer'. |
| `expeditions[].crew[].time_in_space` | Cumulative time the astronaut has spent in space, formatted as an ISO 8601 duration string. |
| `expeditions[].spacewalks[].duration` | Length of the spacewalk represented as an ISO 8601 duration string (such as PT6H9M). |
| `expeditions[].spacewalks[].start` | ISO 8601 UTC timestamp when the extravehicular activity began. |
| `expeditions[].station.name` | Full name of the host orbital facility, such as 'International Space Station' or 'Tiangong space station'. |

### Notes

- Pass the optional 'station' query parameter to limit results to specific facilities, accepting values such as 'ISS', 'International Space Station', 'Tiangong', or 'CSS'.
- Durations for both spacewalks and astronaut flight times are formatted as standard ISO 8601 duration strings (for example, 'PT6H20M' or 'P522DT3H38M25S').
- This endpoint only covers active station-bound expeditions; for a broader roster including free-flying orbital crews, use [ll-thespacedevs/people-in-space](people-in-space.md).
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/active-expeditions.json`](../../../catalog/models/ll-thespacedevs/active-expeditions.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/active-expeditions
