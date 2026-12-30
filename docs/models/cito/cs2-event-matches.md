# Cito Cs2 Event Matches API: pricing, parameters and code examples

`cito/cs2-event-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-event-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List every match of one Counter-Strike 2 tournament, scheduled, live and finished, with stage, teams, series score and maps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-event-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-event-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-event-matches", "event": "cs2-event-8302"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-event-matches', {'event': 'cs2-event-8302'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-event-matches", {
  "event": "cs2-event-8302"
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
	result, err := c.Run(ctx, "cito/cs2-event-matches", sandbase.Params{
		"event": "cs2-event-8302",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-event-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `event` | string | yes | Event id or slug, such as cs2-event-8302 or pgl-major-singapore-2026.  |

## Details

This API retrieves all scheduled, live, and completed matches for a specific Counter-Strike 2 tournament. It requires a tournament identifier or slug passed via the event parameter. The response includes series scores, tournament stage information, stream links, map veto selections, and round-by-round map results.

### Use cases

- Populate tournament bracket and fixture views for Counter-Strike 2 events.
- Display per-map round breakdowns and half-time scores for completed tournament games.
- Track live broadcast links across platforms like Twitch and YouTube for active event matches.
- Analyze map pick-and-ban veto patterns used by teams across a single tournament.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-event-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event": "cs2-event-8302"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event` | string | Yes | Event id or slug, such as cs2-event-8302 or pgl-major-singapore-2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "hasNext": false,
  "limit": 100,
  "matches": [
    {
      "bestOf": 3,
      "endsAt": "2026-12-02T07:01:20.115Z",
      "event": {
        "tier": "S"
      },
      "eventId": "cs2-event-8302",
      "eventName": "PGL Major Singapore 2026",
      "eventSlug": "pgl-major-singapore-2026",
      "id": "cs2-match-2400756",
      "isForfeit": false,
      "maps": [
        {
          "durationRounds": 17,
          "id": "cs2-match-2400756-map-1",
          "mapName": "Cache",
          "mapNumber": 1,
          "pickTeamId": "cs2-team-8474",
          "roundsPlayed": 17,
          "status": "completed",
          "team1Halves": [
            10
          ],
          "team1Score": 13,
          "team2Halves": [
            2
          ],
          "team2Score": 4,
          "winnerTeamId": "cs2-team-11283"
        }
      ],
      "stageName": "Swiss round 1",
      "startsAt": "2026-12-02T04:00:00.000Z",
      "status": "completed",
      "streams": [
        {
          "language": null,
          "platform": "twitch",
          "url": "https://www.twitch.tv/pgl/clip/BoredTenderStingrayPeanutButterJellyTime-BI_ftPLiTBUTWTFt?range=7d"
        }
      ],
      "team1Id": "cs2-team-11283",
      "team1Name": "Falcons",
      "team1Score": 2,
      "team2Id": "cs2-team-8474",
      "team2Name": "100 Thieves",
      "team2Score": 1,
      "veto": [
        {
          "action": "ban",
          "mapName": "anubis",
          "order": 1,
          "played": false,
          "teamName": "100 Thieves"
        }
      ],
      "winnerTeamId": "cs2-team-11283"
    }
  ],
  "page": 1,
  "total": 41,
  "totalPages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique identifier for the match series, such as cs2-match-2400756. |
| `matches[].stageName` | Tournament phase or round name, such as Swiss round 1. |
| `matches[].bestOf` | Maximum number of maps scheduled for the series format, typically an odd integer like 3. |
| `matches[].status` | Current state of the match, such as completed. |
| `matches[].team1Score` | Total count of maps won by team 1 in the series. |
| `matches[].maps[].mapName` | Name of the Counter-Strike 2 map, such as Cache or Mirage. |
| `matches[].maps[].team1Halves` | Two-element array recording the rounds won by team 1 in the first and second halves of the map. |
| `matches[].veto[].action` | Map selection phase action taken by a team, formatted as ban or pick. |
| `matches[].streams[].url` | Direct URL to the match stream or clip on platforms like Twitch or YouTube. |
| `total` | Total number of matches matching the event query across all pages. |

### Notes

- The event parameter accepts either an internal identifier like cs2-event-8302 or an event slug like pgl-major-singapore-2026.
- Pagination is reflected in the response by page, totalPages, limit, and the boolean hasNext flag.
- Unplayed maps in a series return status map_not_played with null values for rounds, scores, and winner IDs.
- Use [cito/cs2-event](cs2-event.md) to look up tournament metadata, or [cito/cs2-match](cs2-match.md) for deeper match details.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-event-matches.json`](../../../catalog/models/cito/cs2-event-matches.json) · Store page: https://www.sandbase.ai/model/cito/cs2-event-matches
