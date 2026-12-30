# Cito Cs2 Search API: pricing, parameters and code examples

`cito/cs2-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fcs2-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find the Cito id or slug of a Counter-Strike 2 team, player, tournament or match by name, to pass to the other cs2 capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fcs2-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/cs2-search", "q": "vitality"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/cs2-search', {'q': 'vitality'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/cs2-search", {
  "q": "vitality"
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
	result, err := c.Run(ctx, "cito/cs2-search", sandbase.Params{
		"q": "vitality",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/cs2-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Team, player, event or match name, such as vitality, zywoo or pgl major.  |

## Details

This API searches Counter-Strike 2 entities based on a text query string. It returns matching teams, players, events, and matches grouped by category, including their identifiers, names, and slugs.

### Use cases

- Find a team's ID and slug to query its map performance statistics.
- Look up match identifiers for recent or completed series involving a specific squad.
- Retrieve tournament IDs and slugs using partial event names.
- Obtain player identifiers to request individual performance statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/cs2-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "vitality"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Team, player, event or match name, such as vitality, zywoo or pgl major. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [],
  "matches": [
    {
      "bestOf": 3,
      "endsAt": "2026-12-11T11:24:51.254Z",
      "eventId": "cs2-event-8302",
      "eventName": "PGL Major Singapore 2026",
      "eventSlug": "pgl-major-singapore-2026",
      "id": "cs2-match-2400791",
      "isForfeit": false,
      "stageName": "Quarter-final",
      "startsAt": "2026-12-11T09:00:00.000Z",
      "status": "completed",
      "team1Id": "cs2-team-9565",
      "team1Name": "Vitality",
      "team1Score": 0,
      "team2Id": "cs2-team-10621",
      "team2Name": "1win",
      "team2Score": 2,
      "winnerTeamId": "cs2-team-10621"
    }
  ],
  "players": [],
  "teams": [
    {
      "countryName": "Europe",
      "id": "cs2-team-9565",
      "name": "Vitality",
      "region": "Europe",
      "slug": "vitality",
      "vrsRanking": 3,
      "worldRanking": 4
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matches[].id` | Unique string identifier for the match. |
| `matches[].eventId` | Unique string identifier for the tournament or event containing the match. |
| `matches[].startsAt` | Scheduled match start timestamp in ISO 8601 UTC format. |
| `matches[].bestOf` | Maximum number of regulation maps in the series. |
| `matches[].winnerTeamId` | Identifier of the team that won the match. |
| `teams[].id` | Unique string identifier for the team. |
| `teams[].slug` | URL-safe slug representing the team. |
| `teams[].worldRanking` | Global competitive ranking position of the team as an integer. |
| `teams[].vrsRanking` | Valve Regional Standings ranking position of the team, or null if unranked. |

### Notes

- Requires a single search string query parameter `q` matching team, player, event, or match names.
- If no records match for a category, the corresponding array (`events`, `matches`, `players`, or `teams`) returns empty.
- Use the returned `matches[].id` values to fetch detailed game records via [cito/cs2-match](cs2-match.md).
- Team identifiers from `teams[].id` can be passed directly to [cito/cs2-team-map-stats](cs2-team-map-stats.md).
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/cs2-search.json`](../../../catalog/models/cito/cs2-search.json) · Store page: https://www.sandbase.ai/model/cito/cs2-search
