# Box Office Mojo Weekend Chart API: pricing, parameters and code examples

`boxofficemojo/weekend-chart` · data API · Box Office Mojo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/box-office-mojo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boxofficemojo%2Fweekend-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass year and week (Box Office Mojo's week number, the same key as period_id: 2025 week 45 is November 7-9, 2025), or neither for the latest weekend.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fweekend-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boxofficemojo%2Fweekend-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boxofficemojo/weekend-chart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boxofficemojo/weekend-chart', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boxofficemojo/weekend-chart", {});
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
	result, err := c.Run(ctx, "boxofficemojo/weekend-chart", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boxofficemojo/weekend-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area` | string |  | Two-letter market code (JP, GB, DE...); omit for domestic. Pattern: ^[A-Za-z]{2}$.  |
| `week` | number |  | Week.  |
| `year` | number |  | Year.  |
| `period` | string |  | Period.  |

## Details

This API retrieves weekend (Friday through Sunday) or weekly (Friday through Thursday) box office performance charts for theatrical film releases. Users can specify a target year, week number, reporting period, and country market code, or omit all parameters to fetch the most recent domestic weekend chart.

### Use cases

- Track weekly box office earnings, theater counts, and ranking changes for domestic theatrical releases.
- Monitor international box office performance in specific regions like Japan, the United Kingdom, or Germany using two-letter market codes.
- Identify top-performing new film entries and calculate per-screen revenue averages across major distributors.
- Retrieve cumulative gross earnings and release longevity for titles currently playing in theaters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boxofficemojo/weekend-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area` | string | No | Two-letter market code (JP, GB, DE...); omit for domestic. Pattern: ^[A-Za-z]{2}$. |
| `period` | string | No | Period. |
| `week` | number | No | Week. |
| `year` | number | No | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area": null,
  "chart_id": "2026W52",
  "dates": "December 25-27, 2026",
  "entries": [
    {
      "average": 29319,
      "change_last_week_percent": -67.7,
      "change_previous_day_percent": null,
      "distributor": "Walt Disney Studios Motion Pictures",
      "estimated": true,
      "gross": 117864364,
      "in_release": 2,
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
  "heading": "2026 Weekend 52",
  "observed_at_ms": 1798475565711,
  "period": "weekend",
  "url": "https://www.boxofficemojo.com/weekend/2026W52/",
  "week": 52,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chart_id` | The unique identifier for the box office chart period, formatted as the year followed by the letter 'W' and the week number (for example, '2026W52'). |
| `entries[].rank` | The film's performance rank for the specified period based on gross box office earnings. |
| `entries[].title` | The title of the film release. |
| `entries[].gross` | The total revenue earned by the film during the specified weekend or weekly period, expressed in USD. |
| `entries[].theaters` | The total number of theater screens showing the film during the reporting period. |
| `entries[].average` | The average box office gross generated per theater screen during the reporting period, in USD. |
| `entries[].change_last_week_percent` | The percentage change in gross revenue compared to the previous week, represented as a positive or negative float, or null for new releases. |
| `entries[].to_date` | The cumulative box office gross accumulated by the film across its entire theatrical run up to the reported period, in USD. |
| `entries[].is_new` | A boolean flag indicating whether the film is a new release entering the chart for the first time. |
| `entries[].release_id` | The unique string identifier for the film release, useful for querying detailed metadata. |

### Notes

- When `year` and `week` are omitted, the API defaults to the latest reported weekend chart.
- The `area` parameter accepts a two-letter ISO country code (such as 'GB' or 'JP'); omitting it returns domestic (US and Canada) market data.
- Set `period` to 'weekly' for the full seven-day cycle (Friday to Thursday) instead of the default three-day 'weekend' cycle.
- For day-level revenue performance instead of weekly aggregates, use the [boxofficemojo/daily-chart](daily-chart.md) API.
- Data comes from Box Office Mojo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boxofficemojo/weekend-chart.json`](../../../catalog/models/boxofficemojo/weekend-chart.json) · Store page: https://www.sandbase.ai/model/boxofficemojo/weekend-chart
