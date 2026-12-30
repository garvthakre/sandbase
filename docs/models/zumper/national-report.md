# Zumper rent research National Report API: pricing, parameters and code examples

`zumper/national-report` · data API · Zumper rent research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zumper-rent-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zumper%2Fnational-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Cross-city ranking of US rents; `market` for one city, `metro_report` for a metro's city ranking.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fnational-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fnational-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zumper/national-report"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zumper/national-report', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zumper/national-report", {});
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
	result, err := c.Run(ctx, "zumper/national-report", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zumper/national-report` with the body above minus `model`.

## Details

This API returns the latest Zumper National Rent Report ranking the 100 largest United States metropolitan markets by median one-bedroom rent price. Each record includes one- and two-bedroom median prices along with month-over-month and year-over-year percentage changes. The endpoint requires no request parameters.

### Use cases

- Benchmarking median rental prices across the top 100 US metropolitan markets.
- Tracking month-over-month and year-over-year rental inflation across major US cities.
- Identifying shifts in relative market affordability and rental rankings over time.
- Extracting available metro slugs to fetch granular submarket rankings in other endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zumper/national-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "country": "US",
  "created_on": 1732658617,
  "currency": "USD",
  "last_updated": "2026-11-30",
  "metro_report_slugs": [
    "san-antonio-tx"
  ],
  "modified_on": 1796049682,
  "observed_at_ms": 1798473683995,
  "report_id": 2,
  "rows": [
    {
      "city": "New York, NY",
      "one_br_mom_pct": 0,
      "one_br_price": 4610,
      "one_br_yoy_pct": 6.5,
      "ranking": 1,
      "ranking_change": 0,
      "slug": null,
      "two_br_mom_pct": 0,
      "two_br_price": 5470,
      "two_br_yoy_pct": 7.7
    }
  ],
  "source_url": "https://www.zumper.com/rent-research/national-rent-report"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of metropolitan areas included in the report, typically 100. |
| `metro_report_slugs[]` | Metro slug identifiers that have detailed metro-level reports available. |
| `rows[].city` | City name and two-letter state abbreviation. |
| `rows[].ranking` | National rank ordered by one-bedroom median rent, where 1 is the most expensive. |
| `rows[].ranking_change` | Change in ranking position relative to the previous reporting period. |
| `rows[].one_br_price` | Median monthly rent for a one-bedroom unit in USD. |
| `rows[].one_br_mom_pct` | Month-over-month percentage change in median one-bedroom rent. |
| `rows[].one_br_yoy_pct` | Year-over-year percentage change in median one-bedroom rent. |
| `rows[].two_br_price` | Median monthly rent for a two-bedroom unit in USD. |

### Notes

- The request takes an empty JSON object as no parameters or filtering options are supported.
- Only United States data is included; Canadian national rent reports are not available through this endpoint.
- To retrieve city-level breakdowns within a specific metropolitan area, pass a slug from `metro_report_slugs` to [zumper/metro-report](metro-report.md).
- To inspect metrics for an individual city rather than the full ranking, use [zumper/market](market.md).
- Data comes from Zumper rent research and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zumper/national-report.json`](../../../catalog/models/zumper/national-report.json) · Store page: https://www.sandbase.ai/model/zumper/national-report
