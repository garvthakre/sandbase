# FantasyPros NFL rankings and projections Player API: pricing, parameters and code examples

`fantasypros/player` · data API · FantasyPros NFL rankings and projections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasypros-nfl-rankings-and-projections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasypros%2Fplayer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a player_id from rankings, projections, search_players or injury_report and want the full outlook, news and history for one player.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fplayer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasypros%2Fplayer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasypros/player", "player_id": 22968}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasypros/player', {'player_id': 22968})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasypros/player", {
  "player_id": 22968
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
	result, err := c.Run(ctx, "fantasypros/player", sandbase.Params{
		"player_id": 22968,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasypros/player` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `scoring` | string |  | Scoring format used to pick the outlook and table values; default PPR.  |
| `player_id` | number | yes | FantasyPros player id, for example 22968 (Jahmyr Gibbs).  |
| `max_updates` | number |  | How many recent expert updates to return (the site gives about ten). Default 5.  |

## Details

This endpoint returns comprehensive profile data for a single NFL player, including core identity details, team depth charts, weekly matchup projections, historical game logs, and recent expert analysis. It requires a FantasyPros player identifier and accepts optional parameters to customize the scoring format and the number of recent news items returned.

### Use cases

- Displaying a complete player card featuring weekly fantasy projections, roster percentages, and bye weeks.
- Evaluating historical performance trends by rendering structured game log tables across past and current seasons.
- Checking team depth charts to see where a player ranks relative to other roster options at their position.
- Surfacing relevant prop betting and prediction market lines alongside model projections for upcoming games.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasypros/player" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": 22968}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_updates` | number | No | How many recent expert updates to return (the site gives about ten). Default 5. |
| `player_id` | number | Yes | FantasyPros player id, for example 22968 (Jahmyr Gibbs). |
| `scoring` | string | No | Scoring format used to pick the outlook and table values; default PPR. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "depth_chart": {
    "players": [
      {
        "depth": 0,
        "name": "Jared Goff",
        "player_id": 15501,
        "pos_rank": 9,
        "position": "QB",
        "profile_url": "https://www.fantasypros.com/nfl/players/jared-goff.php"
      }
    ],
    "team": {
      "city": "Detroit",
      "id": "DET",
      "name": "Lions"
    }
  },
  "details": [
    {
      "id": "position_team",
      "value": "RB - DET"
    }
  ],
  "game_logs": {
    "columns": [
      {
        "field": "week",
        "group": "date",
        "label": "WK"
      }
    ],
    "rows": [
      {
        "finish": "# 3",
        "fpts": "33.6",
        "opponent": "NO",
        "rec_avg": "6.0",
        "rec_rec": "5",
        "rec_tar": "5",
        "rec_tds": "0",
        "rec_yds": "30",
        "rush_att": "29",
        "rush_avg": "5.4",
        "rush_tds": "2",
        "rush_yds": "156",
        "snap_pct": 74,
        "week": "1"
      }
    ],
    "season": 2026,
    "seasons_available": [
      2026
    ]
  },
  "headshot_url": "https://images.fantasypros.com/images/players/nfl/22968/headshot/250x250.png",
  "latest_news": {
    "content": "There is no defense that can stop Gibbs. The Vikings learned that the hard way, letting Gibbs rack up 152 total yards and two scores. Gibbs has finished in t...",
    "expert_id": 2716,
    "expert_name": "Ellis Johnson",
    "expert_url": "https://www.fantasypros.com/experts/ellis-johnson.php",
    "published": "2026-12-23 03:04:06",
    "published_ts": 1797995046,
    "site": "FantasyPros",
    "title": null,
    "update_type": "note"
  },
  "matchup": {
    "label": "Week 16 Outlook",
    "opponent": {
      "city": "New York",
      "id": "NYG",
      "name": "Giants"
    },
    "scheduled_start": "Mon 8:15PM ET",
    "team": {
      "city": "Detroit",
      "id": "DET",
      "name": "Lions"
    }
  },
  "name": "Jahmyr Gibbs",
  "observed_at_ms": 1798478276484,
  "outlook": [
    {
      "id": "weekly_rank",
      "label": "Wk 16 ECR",
      "value": "RB1"
    }
  ],
  "player_id": 22968,
  "polymarket_predictions": [
    {
      "event_slug": "nfl-nyg-det-2026-12-28",
      "fp_projection": 109.8,
      "line": 109.5,
      "market_label": "Rushing Yards",
      "over_cents": 46,
      "stat": "rushyds",
      "stat_unit": "Yds",
      "under_cents": 55,
      "url": "https://polymarket-app.onelink.me/S8ac?af_xp=referral&pid=Fantasy%20Pros&c=Fantasy%20Pros&deep_link_value=tab%2Fnfl%2Fnfl%252Cfantasy-season&deep_link_sub1=B..."
    }
  ],
  "position": "RB",
  "primary_position": "RB",
  "profile_url": "https://www.fantasypros.com/nfl/players/jahmyr-gibbs.php",
  "scoring": "PPR",
  "season": 2026,
  "season_mode": "inseason",
  "season_stats": {
    "columns": [
      {
        "field": "season",
        "group": "season",
        "label": "YR"
      }
    ],
    "rows": [
      {
        "finish": "# 1",
        "fpts": "383.1",
        "games": "13",
        "rec_avg": "9.7",
        "rec_rec": "58",
        "rec_tar": "72",
        "rec_tds": "2",
        "rec_yds": "561",
        "rush_att": "286",
        "rush_avg": "5.1",
        "rush_tds": "19",
        "rush_yds": "1470",
        "season": "'26",
        "team": "DET"
      }
    ]
  },
  "short_name": "J. Gibbs",
  "source_url": "https://partners.fantasypros.com/api/v1/sport-player.php?sport=NFL&player=22968&scoring=PPR",
  "sport": "NFL",
  "status": null,
  "team": "DET",
  "updates": [
    {
      "content": "<p>Fantasy Football Week 16 Sleepers &amp; Duds: Start/Sit Advice Gunnar Helm is the top Week 16 fantasy football sleeper, named by four of the 12 experts we...",
      "expert_id": null,
      "expert_name": "",
      "expert_url": null,
      "published": "2026-12-25 14:22:27",
      "published_ts": 1798208547,
      "site": null,
      "title": "Fantasy Football Week 16 Start/Sit Advice: 16 Sleepers & Duds",
      "update_type": "article"
    }
  ],
  "updates_total": 11,
  "week": 16
}
```

### Response fields

| Field | Meaning |
|---|---|
| `player_id` | Unique integer identifier assigned to the player by FantasyPros. |
| `details[].value` | Hero metadata strings displaying key attributes such as position/team affiliation, bye week, and rostered percentage. |
| `outlook[].value` | Projected weekly metrics, including the expert consensus rank (ECR), projected fantasy point total, or numeric matchup rating. |
| `game_logs.rows[].fpts` | Fantasy points scored by the player in a given game, formatted as a decimal string. |
| `season_stats.rows[].rush_yds` | Total rushing yards accumulated by the player across an entire NFL season. |
| `depth_chart.players[].pos_rank` | Overall positional ranking for a teammate listed on the player's team depth chart. |
| `polymarket_predictions[].line` | The statistical betting line set for a specific market outcome, such as rushing or receiving yard totals. |
| `latest_news.content` | Text summary containing the most recent expert analysis or update regarding the player. |
| `updates[].published_ts` | Unix epoch timestamp in seconds indicating when the specific article or note was published. |

### Notes

- To obtain the required `player_id`, query lookup endpoints such as [fantasypros/search-players](search-players.md) or [fantasypros/rankings](rankings.md).
- The `scoring` parameter defaults to `PPR` but accepts other formats like standard scoring to adjust outlook metrics and historical fantasy point calculations.
- The `max_updates` parameter controls how many articles and notes appear in the `updates` array, while `updates_total` reflects the overall number of available updates.
- Data comes from FantasyPros NFL rankings and projections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasypros/player.json`](../../../catalog/models/fantasypros/player.json) · Store page: https://www.sandbase.ai/model/fantasypros/player
