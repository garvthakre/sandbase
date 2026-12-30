# Cito Valorant Team Matches API: pricing, parameters and code examples

`cito/valorant-team-matches` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fvalorant-team-matches#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List one Valorant team's recent and scheduled matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-team-matches#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fvalorant-team-matches#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/valorant-team-matches", "team": "sentinels"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/valorant-team-matches', {'team': 'sentinels'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/valorant-team-matches", {
  "team": "sentinels"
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
	result, err := c.Run(ctx, "cito/valorant-team-matches", sandbase.Params{
		"team": "sentinels",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/valorant-team-matches` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `team` | string | yes | Team id or slug, such as sentinels, from valorant/teams.  |
| `limit` | number |  | Rows to return, 1 to 100.  |
| `offset` | number |  | Rows to skip, for the next page.  |

## Details

Match rows.

### When to use

List one Valorant team's recent and scheduled matches. 2 Firecrawl credits per call.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/valorant-team-matches" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"team": "sentinels", "limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `team` | string | Yes | Team id or slug, such as sentinels, from valorant/teams. |
| `limit` | number | No | Rows to return, 1 to 100. |
| `offset` | number | No | Rows to skip, for the next page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "limit": 10,
  "matches": [
    {
      "best_of": "Bo3",
      "event_id": "val-event-3178",
      "event_name": "VCT 2027: Americas Kickoff",
      "id": "val-match-801942",
      "match_date": "2027-01-15T00:00:00.000Z",
      "patch": null,
      "score": {
        "team1": null,
        "team2": null
      },
      "slug": "shopify-rebellion-black-vs-sentinels-vct-2027-americas-kickoff-ur1",
      "stage_name": "Main Event–Upper Round 1",
      "starts_at": "2027-01-15T23:00:00.000Z",
      "status": "Upcoming",
      "teams": {
        "team1_id": "val-team-9353",
        "team1_name": "Shopify Rebellion Black",
        "team1_slug": "shopify-rebellion-black",
        "team1_tag": "SRB",
        "team2_id": "val-team-2",
        "team2_name": "Sentinels",
        "team2_slug": "sentinels",
        "team2_tag": "SEN"
      },
      "veto": [],
      "veto_text": null,
      "winner_side": null
    }
  ],
  "offset": 0
}
```

### Notes

- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/valorant-team-matches.json`](../../../catalog/models/cito/valorant-team-matches.json) · Store page: https://www.sandbase.ai/model/cito/valorant-team-matches
