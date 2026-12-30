# Launch Library 2 People In Space API: pricing, parameters and code examples

`ll-thespacedevs/people-in-space` · data API · Launch Library 2 · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/launch-library-2.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ll-thespacedevs%2Fpeople-in-space#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How many and which people are in space now, or an astronaut's agency and experience.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fpeople-in-space#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ll-thespacedevs%2Fpeople-in-space#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ll-thespacedevs/people-in-space"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ll-thespacedevs/people-in-space', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ll-thespacedevs/people-in-space", {});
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
	result, err := c.Run(ctx, "ll-thespacedevs/people-in-space", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ll-thespacedevs/people-in-space` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `include_non_human` | boolean |  | Also list non-human 'astronauts' the API marks in space, such as Starman.  |

## Details

This API returns real-time data on individuals currently in space, including their names, space agencies, flight history, and mission durations. Requests accept an optional parameter to include or exclude non-human tracking entities such as mannequins. It provides detailed astronaut profiles alongside ISO-formatted durations for cumulative time spent in space and on spacewalks.

### Use cases

- Displaying a live tally and directory of active astronauts currently in orbit.
- Analyzing cumulative flight experience and spacewalk counts across different international space agencies.
- Retrieving biographical links, portraits, and flight dates for astronauts currently on mission.
- Filtering human-only space travelers versus non-human tracked payloads.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ll-thespacedevs/people-in-space" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_non_human` | boolean | No | Also list non-human 'astronauts' the API marks in space, such as Starman. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_in_space_count": 12,
  "count": 10,
  "non_human_excluded": 2,
  "observed_at_ms": 1798472961190,
  "people": [
    {
      "age": 38,
      "agency": {
        "abbrev": "NASA",
        "name": "National Aeronautics and Space Administration"
      },
      "api_url": "https://ll.thespacedevs.com/2.3.0/astronauts/582/",
      "bio": "Jessica Andrea Watkins is an American geologist, former international rugby player, and a NASA astronaut of the class of 2017.",
      "country_codes": [
        "US"
      ],
      "date_of_birth": "1988-05-14",
      "eva_time": "P0D",
      "first_flight": "2022-04-27T07:52:55Z",
      "flights_count": 2,
      "id": 582,
      "image_url": "https://thespacedevs-prod.nyc3.digitaloceanspaces.com/media/images/jessica2520watkins_image_20200110161821.jpeg",
      "in_space": true,
      "landings_count": 1,
      "last_flight": "2026-10-01T15:10:06Z",
      "name": "Jessica Watkins",
      "nationalities": [
        "American"
      ],
      "spacewalks_count": 0,
      "status": "Active",
      "time_in_space": "P258DT12H32M37S",
      "type": "Government",
      "wiki_url": "https://en.wikipedia.org/wiki/Jessica_Watkins"
    }
  ],
  "source_url": "https://ll.thespacedevs.com/2.3.0/astronauts/?mode=normal&in_space=true&limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of astronauts returned in the people array after applying exclusion filters. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds indicating when the in-space status was recorded. |
| `people[].name` | The full name of the astronaut currently in space. |
| `people[].agency.name` | The full organization name of the astronaut's sponsoring space agency. |
| `people[].last_flight` | The ISO 8601 UTC timestamp marking the launch date and time of the astronaut's current spaceflight. |
| `people[].time_in_space` | The cumulative duration the astronaut has spent in space across all flights, formatted as an ISO 8601 duration string. |
| `people[].eva_time` | The cumulative duration of extravehicular activity (spacewalks) performed by the astronaut, formatted as an ISO 8601 duration string. |
| `people[].flights_count` | The total number of spaceflight missions the astronaut has embarked on, including the current flight. |
| `people[].country_codes[]` | Two-letter ISO country codes representing the astronaut's nationality. |

### Notes

- Set include_non_human to true in the request body to retrieve non-human entities like test mannequins alongside human crew.
- Durations for time_in_space and eva_time use the ISO 8601 duration standard (e.g., P258DT12H32M37S for 258 days, 12 hours, 32 minutes, and 37 seconds).
- To view crew assignments arranged by space station and orbital expedition roles, use [ll-thespacedevs/active-expeditions](active-expeditions.md).
- Data comes from Launch Library 2 and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ll-thespacedevs/people-in-space.json`](../../../catalog/models/ll-thespacedevs/people-in-space.json) · Store page: https://www.sandbase.ai/model/ll-thespacedevs/people-in-space
