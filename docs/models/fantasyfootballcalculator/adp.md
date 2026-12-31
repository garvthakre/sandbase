# Fantasy Football Calculator NFL ADP API: pricing, parameters and code examples

`fantasyfootballcalculator/adp` · data API · Fantasy Football Calculator NFL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fantasy-football-calculator-nfl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fantasyfootballcalculator%2Fadp#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Where players go in drafts for a scoring format and league size, this season or any season back to 2007.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fantasyfootballcalculator%2Fadp#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fantasyfootballcalculator%2Fadp#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fantasyfootballcalculator/adp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fantasyfootballcalculator/adp', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fantasyfootballcalculator/adp", {});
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
	result, err := c.Run(ctx, "fantasyfootballcalculator/adp", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fantasyfootballcalculator/adp` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Draft season. Omit for the current season. History starts in 2007 for standard, 2010 for ppr, 2014 for 2qb and rookie, 2015 for dynasty and 2018 for half-ppr; a season without data is not_found.  |
| `limit` | number |  | Return only the top N. Omit for the whole list (the site sends it in full).  |
| `teams` | number |  | League size; changes only adp_formatted (round.pick). Default 12.  |
| `format` | string |  | Draft format. Default ppr.  |
| `position` | string |  | Default ALL.  |

## Details

This API returns NFL average draft position (ADP) data aggregated from Fantasy Football Calculator mock drafts. It provides metrics like overall ADP, formatted round and pick numbers, draft ranges, and standard deviations for players across specified league sizes and scoring formats. The request accepts optional parameters for draft format, position filter, league team count, season year, and record limit.

### Use cases

- Determine current draft market consensus by scoring format (such as PPR or Half-PPR) prior to a fantasy draft.
- Evaluate draft variance and volatility for specific targets using player pick ranges and standard deviation values.
- Analyze multi-year historical draft trends across fantasy seasons dating back to 2007.
- Map overall player pick values to exact round and selection numbers tailored to specific league sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fantasyfootballcalculator/adp" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `format` | string | No | Draft format. Default ppr. |
| `limit` | number | No | Return only the top N. Omit for the whole list (the site sends it in full). |
| `position` | string | No | Default ALL. |
| `teams` | number | No | League size; changes only adp_formatted (round.pick). Default 12. |
| `year` | number | No | Draft season. Omit for the current season. History starts in 2007 for standard, 2010 for ppr, 2014 for 2qb and rookie, 2015 for dynasty and 2018 for half-ppr; a season without data is not_found. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 193,
  "end_date": "2026-09-15",
  "format": "ppr",
  "observed_at_ms": 1798475950921,
  "players": [
    {
      "adp": 1.5,
      "adp_formatted": "1.02",
      "bye_week": 6,
      "high": 1,
      "low": 3,
      "name": "Jahmyr Gibbs",
      "player_id": 5672,
      "position": "RB",
      "stdev": 0.7,
      "team": "DET",
      "times_drafted": 118
    }
  ],
  "position": "ALL",
  "season": 2026,
  "source_url": "https://fantasyfootballcalculator.com/api/v1/adp/ppr?teams=12&position=all",
  "start_date": "2026-09-08",
  "teams": 12,
  "total_count": 193,
  "total_drafts": 733
}
```

### Response fields

| Field | Meaning |
|---|---|
| `format` | The scoring or draft format evaluated, such as ppr, standard, or 2qb. |
| `total_drafts` | Total number of completed mock drafts included in the sample window. |
| `start_date` | The earliest date of drafts included in the aggregated sample, in YYYY-MM-DD format. |
| `end_date` | The latest date of drafts included in the aggregated sample, in YYYY-MM-DD format. |
| `players[].player_id` | Unique integer identifier for the player. |
| `players[].adp` | Average overall draft position across the sample of mock drafts. |
| `players[].adp_formatted` | Projected draft slot represented as round.pick based on the configured league team size. |
| `players[].high` | The earliest overall pick number where the player was selected across sampled drafts. |
| `players[].low` | The latest overall pick number where the player was selected across sampled drafts. |
| `players[].stdev` | Standard deviation of the player's draft position across all sampled selections. |

### Notes

- Historical availability varies by format: standard begins in 2007, ppr in 2010, 2qb and rookie in 2014, dynasty in 2015, and half-ppr in 2018; requesting an unsupported year returns a not_found response.
- Changing the teams parameter modifies only the calculated players[].adp_formatted value to match that league size.
- Omit the limit parameter to retrieve the entire player list returned by the source.
- For static expert or consensus ranks rather than mock draft ADP, see [fantasyfootballcalculator/rankings](rankings.md).
- Data comes from Fantasy Football Calculator NFL and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fantasyfootballcalculator/adp.json`](../../../catalog/models/fantasyfootballcalculator/adp.json) · Store page: https://www.sandbase.ai/model/fantasyfootballcalculator/adp
