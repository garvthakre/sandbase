# Cito Dota2 Tournaments API: pricing, parameters and code examples

`cito/dota2-tournaments` · data API · Cito · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cito.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cito%2Fdota2-tournaments#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

List Dota 2 tournaments with their slugs, prize pool and dates, for dota2/tournament-matches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-tournaments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cito%2Fdota2-tournaments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cito/dota2-tournaments"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cito/dota2-tournaments', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cito/dota2-tournaments", {});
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
	result, err := c.Run(ctx, "cito/dota2-tournaments", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cito/dota2-tournaments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return, 1 to 100.  |

## Details

This API returns a list of professional Dota 2 tournaments along with their unique identifiers, scheduled dates, prize pools, and event statuses. It accepts an optional request body containing a limit parameter to control the number of returned rows.

### Use cases

- Retrieve tournament slugs to query match listings in cito/dota2-tournament-matches.
- Display upcoming Dota 2 competitive events on an esports tournament calendar.
- Track and compare prize pool amounts across major competitive Dota 2 circuits.
- Build a directory of historical and scheduled Dota 2 tournaments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cito/dota2-tournaments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return, 1 to 100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "tournaments": [
    {
      "currency": null,
      "endsAt": null,
      "id": "62975",
      "name": "DOTA2 Immortal Cup Season 2",
      "prizePool": null,
      "slug": "dota2-immortal-cup-season-2",
      "startsAt": null,
      "status": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tournaments[]` | List of Dota 2 tournament records. |
| `tournaments[].id` | Unique numeric identifier for the tournament, represented as a string. |
| `tournaments[].name` | Official display name of the tournament. |
| `tournaments[].slug` | URL-friendly slug used to identify the tournament in related endpoints. |
| `tournaments[].status` | Current progress status of the event, such as 'upcoming', or null if unspecified. |
| `tournaments[].prizePool` | Total prize pool amount as a numeric string, or null if unannounced. |
| `tournaments[].currency` | Three-letter currency code for the prize pool (e.g., 'USD'), or null. |
| `tournaments[].startsAt` | Scheduled tournament start time as an ISO 8601 UTC timestamp, or null. |
| `tournaments[].endsAt` | Scheduled tournament end time as an ISO 8601 UTC timestamp, or null. |

### Notes

- The `limit` parameter accepts an integer from 1 to 100 to constrain the number of returned tournament records.
- Date and prize pool fields return `null` when tournament organizers have not finalized scheduling or prize distribution.
- Tournament `slug` values can be passed directly to [cito/dota2-tournament-matches](dota2-tournament-matches.md) to retrieve specific tournament fixtures.
- Data comes from Cito and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cito/dota2-tournaments.json`](../../../catalog/models/cito/dota2-tournaments.json) · Store page: https://www.sandbase.ai/model/cito/dota2-tournaments
