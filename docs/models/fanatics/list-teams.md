# Fanatics US League Teams API: pricing, parameters and code examples

`fanatics/list-teams` · data API · Fanatics US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fanatics-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fanatics%2Flist-teams#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to turn a league into team ids for list_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Flist-teams#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Flist-teams#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fanatics/list-teams", "league_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fanatics/list-teams', {'league_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fanatics/list-teams", {
  "league_id": 10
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
	result, err := c.Run(ctx, "fanatics/list-teams", sandbase.Params{
		"league_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fanatics/list-teams` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `league_id` | number | yes | Fanatics league/org id (the o- segment), e.g. 23 = NBA.  |

## Details

The Fanatics US List Teams API returns the list of teams and organizations associated with a specified sports league on Fanatics US. It requires a numeric league ID, which corresponds to the organization identifier used across Fanatics catalog endpoints.

### Use cases

- Discover valid team IDs within a specific league to filter product queries.
- Map league organizations and sub-entities to their Fanatics store URLs.
- Build navigation trees for sports merchandise catalogs by league and team.
- Retrieve Fanatics resource identifier strings for construction of browse paths.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fanatics/list-teams" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"league_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `league_id` | number | Yes | Fanatics league/org id (the o- segment), e.g. 23 = NBA. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "country": "US",
  "league_id": 10,
  "observed_at_ms": 1798474446440,
  "teams": [
    {
      "name": "Rewards Club",
      "resource": "t-2684",
      "short_name": null,
      "team_id": 2684,
      "url": "https://www.fanatics.com/browse/o-10+t-2684"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of teams returned in the response array. |
| `country` | The two-letter country code representing the regional store, such as US. |
| `league_id` | The numeric identifier of the requested league or organization. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the team data was captured. |
| `teams[]` | The array of team and organization records belonging to the requested league. |
| `teams[].name` | The full display name of the team or organization. |
| `teams[].resource` | The URL path segment identifier for the team, prefixed with 't-'. |
| `teams[].short_name` | An abbreviated name for the team, or null if no short name is defined. |
| `teams[].team_id` | The unique numeric identifier for the team. |
| `teams[].url` | The full URL to the team's merchandise section on Fanatics. |

### Notes

- League IDs can be discovered from the Leagues facet in [fanatics/search-products](search-products.md).
- Extracted `team_id` values can be passed into [fanatics/list-products](list-products.md) to fetch gear for a specific team.
- The `league_id` parameter must be supplied as a number corresponding to the Fanatics 'o-' identifier (e.g., 23 for NBA, 25 for NFL).
- Data comes from Fanatics US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fanatics/list-teams.json`](../../../catalog/models/fanatics/list-teams.json) · Store page: https://www.sandbase.ai/model/fanatics/list-teams
