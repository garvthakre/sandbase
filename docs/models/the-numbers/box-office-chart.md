# The Numbers Box Office Chart API: pricing, parameters and code examples

`the-numbers/box-office-chart` · data API · The Numbers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/the-numbers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=the-numbers%2Fbox-office-chart#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Questions about what topped the box office on a date or weekend.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fbox-office-chart#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=the-numbers%2Fbox-office-chart#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "the-numbers/box-office-chart"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('the-numbers/box-office-chart', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("the-numbers/box-office-chart", {});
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
	result, err := c.Run(ctx, "the-numbers/box-office-chart", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/the-numbers/box-office-chart` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | YYYY-MM-DD; default the latest chart. Dates without a chart are not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `chart` | string |  | Default weekend.  |

## Details

This API returns domestic (US and Canada) box office chart rankings and performance metrics for a specific day, weekend, or week. It accepts an optional chart frequency and date parameter, returning the latest weekend chart by default.

### Use cases

- Identify the top-grossing films at the domestic box office for the most recent weekend.
- Retrieve historical box office rankings, grosses, and theater counts for a specific release date.
- Track week-over-week percentage drops and per-theater averages for films currently in release.
- Navigate sequentially through historical box office performance using previous and next chart dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/the-numbers/box-office-chart" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chart` | string | No | Default weekend. |
| `date` | string | No | YYYY-MM-DD; default the latest chart. Dates without a chart are not_found. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart": "weekend",
  "count": 29,
  "date": "2026-12-25",
  "entries": [
    {
      "change_pct": -68,
      "days_in_release": 10,
      "estimate": true,
      "gross": 118000000,
      "new": false,
      "previews": false,
      "previous_rank": 1,
      "rank": 1,
      "slug": "Avengers-Doomsday-(2026)",
      "theater_average": 29353,
      "theaters": 4020,
      "title": "Avengers: Doomsday",
      "total_gross": 637183377,
      "url": "https://www.the-numbers.com/movie/Avengers-Doomsday-(2026)"
    }
  ],
  "next_date": null,
  "observed_at_ms": 1798475611347,
  "previous_date": "2026-12-18",
  "source_url": "https://www.the-numbers.com/weekend-box-office-chart",
  "title": "Weekend Domestic Box Office December 25, 2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `chart` | The frequency or type of chart returned, such as weekend or daily. |
| `date` | The start date of the box office chart in YYYY-MM-DD format. |
| `entries[].rank` | The position of the movie on the chart based on gross revenue, starting at 1. |
| `entries[].gross` | Domestic box office revenue earned during the chart period in US dollars. |
| `entries[].change_pct` | Percentage change in gross revenue compared to the prior period, or null for new releases. |
| `entries[].theaters` | Number of North American theaters screening the movie during the period. |
| `entries[].theater_average` | Average box office gross generated per theater in US dollars. |
| `entries[].total_gross` | Cumulative domestic box office earnings to date in US dollars. |
| `entries[].days_in_release` | Total number of days the film has been in theatrical release. |
| `previous_date` | Start date of the preceding chart period in YYYY-MM-DD format, or null if unavailable. |

### Notes

- Dates must be provided in YYYY-MM-DD format; weekend and weekly requests snap automatically to that week's Friday.
- Requests for dates without recorded box office charts will return a not_found error.
- You can pass the movie identifier from entries[].slug to [the-numbers/get-movie](get-movie.md) to view overall lifetime totals and production budgets.
- Data comes from The Numbers and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/the-numbers/box-office-chart.json`](../../../catalog/models/the-numbers/box-office-chart.json) · Store page: https://www.sandbase.ai/model/the-numbers/box-office-chart
