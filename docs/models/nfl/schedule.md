# NFL.com Schedule API: pricing, parameters and code examples

`nfl/schedule` · data API · NFL.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nfl-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nfl%2Fschedule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The user asks what games are on in a week, when a club plays, or the scores of a past week.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fschedule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nfl%2Fschedule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nfl/schedule"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nfl/schedule', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nfl/schedule", {});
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
	result, err := c.Run(ctx, "nfl/schedule", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nfl/schedule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `week` | number |  | Week number. Defaults to the current league week (required when `season` is not the current season).  |
| `season` | number |  | Season year (e.g. 2026). Defaults to the current league calendar season.  |
| `season_type` | string |  | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]\|[Rr][Ee][Gg]\|[Pp][Oo][Ss][Tt])$.  |

## Details

The NFL.com Schedule API returns all scheduled and completed games for a specified NFL week, including kickoff timestamps, venue details, broadcast networks, and final scores. It accepts optional parameters for the season year, season type, and week number, defaulting to the current league calendar period when parameters are omitted.

### Use cases

- Displaying weekly match schedules and kickoff times for upcoming NFL games.
- Checking which television channels or streaming services are broadcasting a specific game.
- Retrieving final scores and game status phases for past weekly matchups.
- Generating direct ticket purchase links and venue locations for fans attending games.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nfl/schedule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season` | number | No | Season year (e.g. 2026). Defaults to the current league calendar season. |
| `season_type` | string | No | Season type: PRE, REG or POST (case-insensitive). Defaults to the current calendar phase, REG for other seasons. Pattern: ^([Pp][Rr][Ee]/[Rr][Ee][Gg]/[Pp][Oo][Ss][Tt])$. |
| `week` | number | No | Week number. Defaults to the current league week (required when `season` is not the current season). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 16,
  "country": "US",
  "games": [
    {
      "away_score": 17,
      "away_team": {
        "abbreviation": "HOU",
        "full_name": "Houston Texans",
        "id": "10402120-b0bc-693d-098a-803014096eb0",
        "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/HOU",
        "web_url": "https://www.nfl.com/teams/houston-texans/"
      },
      "broadcast": {
        "away_channels": [
          "Prime Video"
        ],
        "home_channels": [
          "Prime Video"
        ],
        "streaming_networks": [
          "PRIME"
        ],
        "territory": "NATIONAL"
      },
      "category": "TNF",
      "date": "2026-12-25",
      "game_clock": "00:05",
      "gsis_id": "60402",
      "home_score": 13,
      "home_team": {
        "abbreviation": "PHI",
        "full_name": "Philadelphia Eagles",
        "id": "10403700-b939-3cbd-3d16-24d4d6742fa2",
        "logo_url": "https://static.www.nfl.com/t_q-best/league/api/clubs/logos/PHI",
        "web_url": "https://www.nfl.com/teams/philadelphia-eagles/"
      },
      "id": "ac7f6e6e-4feb-11f1-abca-2c54536568a9",
      "international": false,
      "neutral_site": false,
      "phase": "FINAL",
      "quarter": "END_OF_GAME",
      "season": 2026,
      "season_type": "REG",
      "slug": "texans-at-eagles-2026-reg-16",
      "source_url": "https://www.nfl.com/schedules/2026/reg16",
      "status": "SCHEDULED",
      "ticket_url": "https://www.ticketmaster.com/event/0200646D9613A6DA?wt.mc_id=NFL_LEAGUE_SCHED_PG_PHI_LINK8&utm_source=NFL.com&utm_medium=client&utm_campaign=NFL_LEAGUE&utm_c...",
      "time_utc": "2026-12-25T01:15:00Z",
      "venue": {
        "city": "Philadelphia",
        "country": "USA",
        "id": "00082769-1a91-621b-0c2d-27234c215dc0",
        "name": "Lincoln Financial Field"
      },
      "week": 16,
      "week_type": "REG"
    }
  ],
  "language": "en",
  "observed_at_ms": 1798475787239,
  "season": 2026,
  "season_type": "REG",
  "source_url": "https://www.nfl.com/schedules/2026/reg16",
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of games returned for the specified week. |
| `games[].time_utc` | The kickoff time of the game in ISO 8601 UTC format. |
| `games[].phase` | The current progression state of the game, such as FINAL or in-progress status. |
| `games[].home_team.full_name` | The full official name of the designated home team. |
| `games[].home_score` | The points scored by the home team. |
| `games[].away_team.abbreviation` | The standard three-letter club abbreviation for the away team. |
| `games[].away_score` | The points scored by the away team. |
| `games[].broadcast.streaming_networks[]` | Names of online streaming platforms carrying the live game broadcast. |
| `games[].venue.name` | The name of the stadium where the game is scheduled to be played. |
| `games[].ticket_url` | The direct URL for purchasing tickets to the game. |

### Notes

- The `season_type` parameter is case-insensitive and only accepts 'PRE', 'REG', or 'POST'.
- If querying a historical `season` other than the current league year, the `week` parameter is required.
- Combine game results with [nfl/standings](standings.md) to track conference and division race impacts after each week concludes.
- Data comes from NFL.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nfl/schedule.json`](../../../catalog/models/nfl/schedule.json) · Store page: https://www.sandbase.ai/model/nfl/schedule
