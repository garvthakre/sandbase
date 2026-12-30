# OP.GG Search Summoners API: pricing, parameters and code examples

`op-gg/search-summoners` · data API · OP.GG · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/op-gg.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=op-gg%2Fsearch-summoners#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you have a player name but not the exact `gameName#tagLine`; take `riot_id` and `region` into get_summoner_profile and list_summoner_matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fsearch-summoners#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=op-gg%2Fsearch-summoners#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "op-gg/search-summoners", "query": "Doublelift", "region": "na"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('op-gg/search-summoners', {'query': 'Doublelift', 'region': 'na'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("op-gg/search-summoners", {
  "query": "Doublelift",
  "region": "na"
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
	result, err := c.Run(ctx, "op-gg/search-summoners", sandbase.Params{
		"query": "Doublelift",
		"region": "na",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/op-gg/search-summoners` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Game name or its prefix, e.g. `Doublelift`.  |
| `region` | string | yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$.  |

## Details

This API searches for League of Legends summoners by username or prefix within a specified region. It returns a list of up to ten matching accounts with their full Riot IDs, profile icon URLs, rank summaries, and OP.GG profile links. To execute a search, provide a player name query and a region code.

### Use cases

- Powering search bar autocomplete for League of Legends player lookups.
- Resolving a partial player name into an exact Riot ID containing the name and tagline.
- Distinguishing between accounts with identical game names using rank summaries and profile icons.
- Obtaining direct links to player profile pages on OP.GG.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/op-gg/search-summoners" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Doublelift", "region": "na"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Game name or its prefix, e.g. `Doublelift`. |
| `region` | string | Yes | Game region as op.gg writes it (lower-case path form), case-insensitive: na, euw, eune, kr, jp, br, las, lan, ru, tr, oce, sea, tw, vn, me. Pattern: ^[A-Za-z]{2,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "champion_matches": [],
  "count": 4,
  "observed_at_ms": 1798476016331,
  "query": "Doublelift",
  "region": "na",
  "summoners": [
    {
      "game_name": "Doublelift",
      "profile_image_url": "https://opgg-static.akamaized.net/meta/images/profile_icons/profileIcon5177.jpg",
      "ranked_summary": "Challenger - 2,139LP",
      "riot_id": "Doublelift#NA01",
      "tag_line": "NA01",
      "team_info": null,
      "url": "https://op.gg/lol/summoners/na/Doublelift-NA01"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of summoner profiles returned in the search results. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the search was performed. |
| `summoners[].game_name` | The player's in-game name without the tagline. |
| `summoners[].tag_line` | The player's Riot ID tagline, such as a regional or custom identifier. |
| `summoners[].riot_id` | The full Riot ID formatted as game name and tagline separated by a hash symbol. |
| `summoners[].profile_image_url` | URL to the image asset for the account's active summoner icon. |
| `summoners[].ranked_summary` | Text describing the player's current tier and LP, or account level if unranked. |
| `summoners[].url` | The complete web URL for the player's profile page on OP.GG. |

### Notes

- The `region` parameter accepts case-insensitive regional codes such as `na`, `euw`, `kr`, and `br`.
- If no matching accounts are found for the query, the `summoners` list is returned empty.
- Pass the returned `riot_id` and `region` to [op-gg/get-summoner-profile](get-summoner-profile.md) or [op-gg/list-summoner-matches](list-summoner-matches.md) to retrieve detailed stats.
- Data comes from OP.GG and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/op-gg/search-summoners.json`](../../../catalog/models/op-gg/search-summoners.json) · Store page: https://www.sandbase.ai/model/op-gg/search-summoners
