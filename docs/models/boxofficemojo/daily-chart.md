# Box Office Mojo Daily Chart API: pricing, parameters and code examples

`boxofficemojo/daily-chart` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fdaily-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass date as YYYY-MM-DD, or nothing for the most recent day Box Office Mojo reports.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fdaily-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fdaily-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/daily-chart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/daily-chart', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/daily-chart", {});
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
	result, err := c.Run(ctx, "boxofficemojo/daily-chart", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/daily-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns domestic daily box office chart rankings and performance metrics for a specified calendar date. It provides daily gross revenues, theater counts, per-theater averages, and cumulative earnings for all reported films. Supplying a target date is optional; omitting it returns data for the most recently reported day.

### Use cases

- Display the current day's top-grossing domestic theatrical releases on a media dashboard.
- Track day-over-day and week-over-week revenue changes for newly released movies.
- Monitor distributor market share and screen allocation across active domestic theaters.
- Collect historical daily box office figures for statistical models of box office decay rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/daily-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-27",
  "entries": [
    {
      "average": 8805,
      "change_last_week_percent": -57.1,
      "change_previous_day_percent": -19.5,
      "distributor": "Walt Disney Studios Motion Pictures",
      "estimated": true,
      "gross": 35400000,
      "in_release": 10,
      "is_new": false,
      "previous_rank": 1,
      "rank": 1,
      "release_id": "rl2479981313",
      "theater_change": null,
      "theaters": 4020,
      "title": "Avengers: Doomsday",
      "to_date": 637183377
    }
  ],
  "heading": "Sunday Dec 27, 2026",
  "observed_at_ms": 1798475559580,
  "url": "https://www.boxofficemojo.com/date/2026-12-27/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date` | The chart date in YYYY-MM-DD format. |
| `entries[].rank` | The film's domestic box office ranking for the given date, starting at 1. |
| `entries[].title` | The theatrical release title of the film. |
| `entries[].gross` | The total domestic gross revenue earned on this date, in US dollars. |
| `entries[].theaters` | The number of domestic theaters showing the film on this date. |
| `entries[].average` | The average domestic gross revenue per theater on this date, in US dollars. |
| `entries[].to_date` | The cumulative domestic gross revenue earned by the film through this date, in US dollars. |
| `entries[].change_previous_day_percent` | The percentage change in gross earnings compared to the previous day. |
| `entries[].in_release` | The total number of days the film has been in theatrical release. |
| `entries[].release_id` | The unique Box Office Mojo identifier for the specific theatrical release. |

### Notes

- The optional `date` parameter must be formatted as YYYY-MM-DD.
- If no `date` is provided, the endpoint returns the most recent day available.
- Days with no reported box office figures return an empty `entries` array along with a warning.
- To retrieve broader three-day box office summaries instead of daily figures, query [boxofficemojo/weekend-chart](weekend-chart.md).
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/daily-chart.json`](../../../catalog/models/boxofficemojo/daily-chart.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/daily-chart
