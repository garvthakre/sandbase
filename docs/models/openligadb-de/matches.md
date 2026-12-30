# OpenLigaDB Matches API: pricing, parameters and code examples

`openligadb-de/matches` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Fmatches#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for a Spieltag's results with goal scorers (Torschützen) or for upcoming fixtures: pass matchday (current_matchday gives the current one).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fmatches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fmatches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/matches", "league": "bl1", "season": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/matches', {'league': 'bl1', 'season': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/matches", {
  "league": "bl1",
  "season": 2026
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
	result, err := c.Run(ctx, "openligadb-de/matches", sandbase.Params{
		"league": "bl1",
		"season": 2026,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openligadb-de/matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string |  | Part of the full club name as OpenLigaDB spells it, case-sensitive, such as Bayern, Schalke, Köln or Union Berlin; not purely digits. Pattern: ^[^/\\?#%]+$.  |
| `league` | string | yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl…  |
| `season` | number | yes | Season start year: 2026 is the 2026/27 season.  |
| `matchday` | number |  | Matchday (Spieltag) or cup round number, such as 10 for the 10. Spieltag or 3 for the DFB-Pokal Achtelfinale in 2026/27.  |

## Details

Returns football match fixtures and results for a specified league and season, filtered optionally by matchday or team. It provides kickoff times in UTC and local time, half-time and final scores, detailed goal information with scorer details, and venue attendance. Required inputs are the league shortcut and the starting year of the season.

### Use cases

- Displaying the full schedule and live scores for a specific Bundesliga matchday.
- Listing all season fixtures and results for a single club like Bayern or Köln.
- Extracting goal details, including minute scored and player IDs, for match timeline graphics.
- Auditing historical match attendance and stadium venues across league rounds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league": "bl1", "matchday": 10, "season": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league` | string | Yes | OpenLigaDB league shortcut, case-insensitive: bl1 (1. Bundesliga), bl2 (2. Bundesliga), bl3 (3. Liga), dfb (DFB-Pokal), ucl (Champions League), uel2026 (Europa League 2026/27), uecl2026 (Conference League 2026/27), pl (Premier League), ffb1 (Frauen-Bundesliga); leagues finds others. Pattern: ^[^/\\?#%]+$. |
| `matchday` | number | No | Matchday (Spieltag) or cup round number, such as 10 for the 10. Spieltag or 3 for the DFB-Pokal Achtelfinale in 2026/27. |
| `season` | number | Yes | Season start year: 2026 is the 2026/27 season. |
| `team` | string | No | Part of the full club name as OpenLigaDB spells it, case-sensitive, such as Bayern, Schalke, Köln or Union Berlin; not purely digits. Pattern: ^[^/\\?#%]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "league": "bl1",
  "matchday": 10,
  "matches": [
    {
      "attendance": 75024,
      "final_score": {
        "after": "After90Minutes",
        "team1": 1,
        "team2": 1
      },
      "finished": true,
      "goals": [
        {
          "added_time": false,
          "comment": null,
          "goal_id": 153601,
          "minute": 12,
          "own_goal": false,
          "penalty": false,
          "score_team1": 0,
          "score_team2": 1,
          "scorer_id": 28260,
          "scorer_name": "M. Moore",
          "scoring_team_id": 65,
          "shootout": false
        }
      ],
      "half_time_score": {
        "team1": 1,
        "team2": 1
      },
      "kickoff_local": "2026-11-20T20:30:00",
      "kickoff_utc": "2026-11-20T19:30:00Z",
      "last_update": "2026-11-21T18:21:38.077",
      "league_id": 4937,
      "league_name": "1. Fußball-Bundesliga 2026/2027",
      "league_shortcut": "bl1",
      "match_id": 83237,
      "matchday": {
        "group_id": 50642,
        "name": "10. Spieltag",
        "number": 10
      },
      "results": [
        {
          "kind": "HalfTime",
          "name": "Halbzeit",
          "team1": 1,
          "team2": 1
        }
      ],
      "season": 2026,
      "team1": {
        "name": "FC Bayern München",
        "short_name": "Bayern",
        "team_id": 40,
        "wikidata_id": "Q15789"
      },
      "team2": {
        "name": "1. FC Köln",
        "short_name": "Köln",
        "team_id": 65,
        "wikidata_id": "Q104770"
      },
      "time_zone": "W. Europe Standard Time",
      "venue": {
        "city": "München",
        "stadium": "Allianz Arena",
        "venue_id": 34
      }
    }
  ],
  "observed_at_ms": 1798478442416,
  "season": 2026,
  "source_url": "https://api.openligadb.de/getmatchdata/bl1/2026/10",
  "team": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].match_id` | Unique integer identifier for the match. |
| `matches[].kickoff_utc` | Kickoff timestamp in ISO 8601 format in UTC. |
| `matches[].finished` | Boolean flag indicating whether the match is complete. |
| `matches[].final_score.team1` | Final score for team 1 (home team) as an integer. |
| `matches[].final_score.team2` | Final score for team 2 (away team) as an integer. |
| `matches[].goals[].scorer_name` | Full name of the goal scorer. |
| `matches[].goals[].minute` | Minute of the match in which the goal was scored. |
| `matches[].team1.name` | Full official name of the home club as formatted in German. |
| `matches[].attendance` | Number of spectators present at the match, or null if unrecorded. |
| `matches[].venue.stadium` | Name of the stadium hosting the match. |

### Notes

- To target the active round without hardcoding a number, retrieve the matchday value first using [openligadb-de/current-matchday](current-matchday.md).
- Filtering by team requires a case-sensitive substring matching OpenLigaDB club spelling (for example, 'Bayern' or 'Union Berlin').
- Invalid leagues, seasons, matchdays, or teams trigger a not_found error, while a valid matchday without scheduled fixtures returns an empty list in 'matches'.
- Omitting both 'matchday' and 'team' returns the entire season schedule, which can encompass over 300 matches.
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/matches.json`](../../../catalog/models/openligadb-de/matches.json) · Store page: https://www.sandbase.ai/model/openligadb-de/matches
