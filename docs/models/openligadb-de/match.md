# OpenLigaDB Match API: pricing, parameters and code examples

`openligadb-de/match` · data API · OpenLigaDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openligadb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openligadb-de%2Fmatch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to refresh or detail one Bundesliga, 3.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fmatch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openligadb-de%2Fmatch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openligadb-de/match", "match_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openligadb-de/match', {'match_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openligadb-de/match", {
  "match_id": 10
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
	result, err := c.Run(ctx, "openligadb-de/match", sandbase.Params{
		"match_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openligadb-de/match` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `match_id` | number | yes | OpenLigaDB match id from matches, such as 83237.  |

## Details

This API retrieves detailed data for a single football match from OpenLigaDB using its unique match identifier. It returns league details, participating teams, kickoff times, scorelines across match periods, and goal event listings. An unknown identifier will result in a not_found error response.

### Use cases

- Displaying a detailed breakdown of a finished Bundesliga or DFB-Pokal match including all period scores.
- Monitoring live or recently completed fixtures by polling match status via a known match identifier.
- Auditing team lineups and historic match outcomes from past league seasons.
- Fetching goal events and shootout details to populate a match report or timeline view.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openligadb-de/match" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"match_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `match_id` | number | Yes | OpenLigaDB match id from matches, such as 83237. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Daten von OpenLigaDB (www.openligadb.de), lizenziert unter ODbL 1.0",
  "match": {
    "attendance": null,
    "final_score": null,
    "finished": true,
    "goals": [],
    "half_time_score": null,
    "kickoff_local": "2006-08-12T15:30:00",
    "kickoff_utc": "2006-08-12T13:30:00Z",
    "last_update": "2008-10-02T22:14:38.087",
    "league_id": 6,
    "league_name": "1. Fussball-Bundesliga 2006/2007",
    "league_shortcut": "bl1",
    "match_id": 10,
    "matchday": {
      "group_id": 10987,
      "name": "1. Spieltag",
      "number": 1
    },
    "results": [
      {
        "kind": "Unknown",
        "name": "Endergebnis",
        "team1": 3,
        "team2": 0
      }
    ],
    "season": 2006,
    "team1": {
      "name": "Bayer 04 Leverkusen",
      "short_name": "Leverkusen",
      "team_id": 6,
      "wikidata_id": "Q104761"
    },
    "team2": {
      "name": "Alemannia Aachen",
      "short_name": "Aachen",
      "team_id": 23,
      "wikidata_id": "Q153535"
    },
    "time_zone": "W. Europe Standard Time",
    "venue": null
  },
  "observed_at_ms": 1798475979034,
  "source_url": "https://api.openligadb.de/getmatchdata/10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `match.match_id` | The unique numerical identifier for the match in OpenLigaDB. |
| `match.finished` | A boolean indicating whether the match has ended (true) or is still pending/in progress (false). |
| `match.kickoff_utc` | The scheduled match kickoff timestamp in UTC formatted as an ISO 8601 string. |
| `match.league_name` | The full name of the competition and season, such as '1. Fussball-Bundesliga 2006/2007'. |
| `match.matchday.number` | The round or matchday sequence number within the season. |
| `match.team1.name` | The full name of the home team in German. |
| `match.team2.name` | The full name of the away team in German. |
| `match.results[].name` | The descriptive label for the scoreline entry, such as 'Endergebnis' for the final score. |
| `match.results[].team1` | The number of goals recorded for the home team in this specific result entry. |
| `observed_at_ms` | The epoch timestamp in milliseconds when this record was observed from the data source. |

### Notes

- You can retrieve valid identifiers to query using [openligadb-de/matches](matches.md).
- Fields such as `venue`, `attendance`, `half_time_score`, and `final_score` may be `null` if the data was not recorded by contributors.
- Because scores and events are maintained by community contributors, live in-progress matches may experience brief reporting delays.
- Data comes from OpenLigaDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openligadb-de/match.json`](../../../catalog/models/openligadb-de/match.json) · Store page: https://www.sandbase.ai/model/openligadb-de/match
