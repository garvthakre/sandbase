# Cito Lol Search API: pricing, parameters and code examples

`cito/lol-search` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Flol-search#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find the Cito id or slug of a League of Legends esports player, team or tournament by name, for the other lol capabilities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Flol-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/lol-search", "q": "t1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/lol-search', {'q': 't1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/lol-search", {
  "q": "t1"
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
	result, err := c.Run(ctx, "cito/lol-search", sandbase.Params{
		"q": "t1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/lol-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Name to search for, such as t1 or faker.  |

## Details

The Cito Lol Search API finds League of Legends esports entities, including players, teams, and tournaments, using a text query. It takes a search string in the request body and returns a list of matching records with their unique identifiers, entity types, and metadata. These identifiers are required inputs for downstream League of Legends match and statistics endpoints.

### Use cases

- Look up a professional player's UUID by their in-game handle before fetching their individual performance history.
- Resolve esports organization names or abbreviations to team identifiers for roster tracking.
- Retrieve basic competitor profiles, including their real name, lane role, and reported prize earnings.
- Find tournament identifiers needed to fetch event schedules and past match results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/lol-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "t1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Name to search for, such as t1 or faker. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "results": [
    {
      "id": "e2c3a9d4-8b59-43b4-8877-930ccc08263e",
      "metadata": {
        "realName": "JESÚS AARON GONZÁLEZ AVENDAÑO",
        "role": "Bottom",
        "totalEarnings": "383392.09"
      },
      "name": "CUEST1ON",
      "region": null,
      "type": "player"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[]` | List of matching League of Legends esports entities. |
| `results[].id` | Unique UUID assigned to the entity, used as a reference in related League of Legends endpoints. |
| `results[].name` | In-game handle, team name, or tournament title matching the query. |
| `results[].type` | Entity classification type, such as player. |
| `results[].region` | Two-letter country or regional code (such as US), or null if unassigned. |
| `results[].metadata` | Object containing profile and performance attributes specific to the entity. |
| `results[].metadata.realName` | Full personal name of the player. |
| `results[].metadata.role` | Competitive role or lane assignment for the player, such as Bottom or Jungle. |
| `results[].metadata.totalEarnings` | Total tournament prize money earned, formatted as a decimal string. |

### Notes

- The search query `q` performs substring and handle matching, returning results that partially match the input text.
- Entity UUIDs from the `results[].id` field can be supplied to [cito/lol-player-stats](lol-player-stats.md) and [cito/lol-team-stats](lol-team-stats.md).
- Fields such as `region` can be `null` if geographical data is unrecorded for the entity.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/lol-search.json`](../../../catalog/models/cito/lol-search.json) · Store page: https://www.sandbase.ai/model/cito/lol-search
