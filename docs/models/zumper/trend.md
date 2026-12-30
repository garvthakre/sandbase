# Zumper rent research Trend API: pricing, parameters and code examples

`zumper/trend` · data API · Zumper rent research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zumper-rent-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zumper%2Ftrend#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rent trend history / chart data for a market; `market` for the current statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Ftrend#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Ftrend#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zumper/trend", "slug": "alameda-ca"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zumper/trend', {'slug': 'alameda-ca'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zumper/trend", {
  "slug": "alameda-ca"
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
	result, err := c.Run(ctx, "zumper/trend", sandbase.Params{
		"slug": "alameda-ca",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zumper/trend` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Rent-research market: a city slug ('san-francisco-ca', 'toronto-on'), a neighborhood slug ('san-francisco-ca/soma'), or a pasted https://www.zumper.com/rent-research/... URL (a trailing '/1-beds' style segment sets…  |
| `bedrooms` | string |  | Bedroom slice: studio, 1, 2, 3 or 4+ (API keys STUDIO, 1_BED, 2_BED, 3_BED, 4+_BED).  |
| `property_type` | string |  | Property-type slice: apartments (AFR), condos (CFR), houses (HFR) or rooms (RFR).  |

## Details

This API returns approximately 25 months of historical monthly median rent values for a specified city or neighborhood. Requests require a market identifier or URL path, and can optionally be filtered by bedroom count and property type. It is designed for rendering rent trajectory charts and evaluating multi-year rental trends.

### Use cases

- Plotting monthly historical rent charts on localized real estate market dashboards.
- Tracking two-year price trajectories for specific property types such as apartments or single-family houses.
- Comparing historical rent inflation between adjacent cities or individual neighborhoods.
- Analyzing how bedroom-specific median rents have changed relative to the broader market median over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zumper/trend" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "alameda-ca"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bedrooms` | string | No | Bedroom slice: studio, 1, 2, 3 or 4+ (API keys STUDIO, 1_BED, 2_BED, 3_BED, 4+_BED). |
| `property_type` | string | No | Property-type slice: apartments (AFR), condos (CFR), houses (HFR) or rooms (RFR). |
| `slug` | string | Yes | Rent-research market: a city slug ('san-francisco-ca', 'toronto-on'), a neighborhood slug ('san-francisco-ca/soma'), or a pasted https://www.zumper.com/rent-research/... URL (a trailing '/1-beds' style segment sets `bedrooms`). Resolve names with `markets`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bedrooms": null,
  "city": "Alameda",
  "country": "US",
  "currency": "USD",
  "current_median_rent": 2660,
  "first_month": "2024-12",
  "last_month": "2026-12",
  "last_updated": "2026-12-27",
  "methodology": "Medians are computed over Zumper listings from the trailing 30 days and updated daily; figures are the display-only values of the public rent-research page.",
  "modified_on": 1798334779,
  "neighborhood": null,
  "observed_at_ms": 1798473685391,
  "points": 25,
  "property_type": null,
  "scope": "city",
  "series": [
    {
      "median_rent": 2595,
      "month": "2024-12"
    }
  ],
  "slug": "alameda-ca",
  "source_url": "https://www.zumper.com/rent-research/alameda-ca",
  "state": "CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The market identifier for the city or neighborhood used to query the data. |
| `currency` | The three-letter ISO currency code used for the rent figures, such as USD. |
| `current_median_rent` | The most recent monthly median rent value for the market in local currency units. |
| `points` | The total number of monthly data points included in the returned series. |
| `first_month` | The earliest month in the series, formatted as YYYY-MM. |
| `last_month` | The latest month in the series, formatted as YYYY-MM. |
| `series[].month` | The observation month, formatted as YYYY-MM. |
| `series[].median_rent` | The median rent price for that month in local currency units. |

### Notes

- Market slugs can represent a city (such as `alameda-ca`) or a neighborhood (`san-francisco-ca/soma`), and valid slugs can be resolved with [zumper/markets](markets.md).
- A full Zumper rent research URL can be passed into `slug`; any trailing path like `/1-beds` will automatically configure the bedroom filter.
- Optional filters accept `studio`, `1`, `2`, `3`, or `4+` for `bedrooms`, and `apartments`, `condos`, `houses`, or `rooms` for `property_type`.
- To retrieve current summary statistics and bedroom breakdowns instead of a monthly historical chart, use [zumper/market](market.md).
- Data comes from Zumper rent research and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zumper/trend.json`](../../../catalog/models/zumper/trend.json) · Store page: https://www.sandbase.ai/model/zumper/trend
