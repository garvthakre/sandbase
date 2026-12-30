# Zumper rent research Market API: pricing, parameters and code examples

`zumper/market` · data API · Zumper rent research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zumper-rent-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zumper%2Fmarket#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Median rent and trends for a city or neighborhood by name slug; use `trend` for the monthly series and `markets` to find slugs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmarket#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmarket#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zumper/market", "slug": "alameda-ca"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zumper/market', {'slug': 'alameda-ca'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zumper/market", {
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
	result, err := c.Run(ctx, "zumper/market", sandbase.Params{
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

Same call via the path form: `POST /v1/api/zumper/market` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Rent-research market: a city slug ('san-francisco-ca', 'toronto-on'), a neighborhood slug ('san-francisco-ca/soma'), or a pasted https://www.zumper.com/rent-research/... URL (a trailing '/1-beds' style segment sets…  |
| `bedrooms` | string |  | Bedroom slice: studio, 1, 2, 3 or 4+ (API keys STUDIO, 1_BED, 2_BED, 3_BED, 4+_BED).  |
| `property_type` | string |  | Property-type slice: apartments (AFR), condos (CFR), houses (HFR) or rooms (RFR).  |

## Details

This API returns rental market statistics for a city or neighborhood, including median and average rents, monthly and annual percentage changes, listing counts, price-tier distributions, and comparisons to national and nearby markets. Requests require a location market slug, with optional parameters to filter results by bedroom count or property type.

### Use cases

- Assess current median and average rents across various bedroom counts in a target city.
- Benchmark local rental market price changes against national figures.
- Analyze the distribution of rental units across price ranges for specific property types like condos or single-family houses.
- Compare city rent metrics with adjacent municipalities to evaluate regional affordability.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zumper/market" \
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
  "bedrooms_table": [
    {
      "average_rent": 3355.32,
      "average_sqft": 471.63,
      "avg_change_month_pct": -6.530106894531664,
      "avg_change_yoy_pct": 96.9,
      "bedrooms": "studio",
      "listing_count": 8,
      "median_change_month_pct": -11.11111111111111,
      "median_change_yoy_amount": 1651.27,
      "median_change_yoy_pct": 121.04,
      "median_rent": 3813,
      "rent_ranges": [
        {
          "label": "$0 - $1,500",
          "percent": 4.76
        }
      ]
    }
  ],
  "city": "Alameda",
  "country": "US",
  "currency": "USD",
  "key_takeaways": null,
  "last_updated": "2026-12-27",
  "methodology": "Medians are computed over Zumper listings from the trailing 30 days and updated daily; figures are the display-only values of the public rent-research page.",
  "modified_on": 1798334779,
  "national": {
    "average_rent": 2502.71,
    "listing_count": null,
    "median_change_month_pct": null,
    "median_change_yoy_amount": 52.41,
    "median_change_yoy_pct": 0,
    "median_rent": 1900,
    "median_vs_national_ratio": 1.4
  },
  "nearby": [
    {
      "average_rent": 3429.75,
      "city": "Berkeley",
      "median_change_month_pct": 1.578947368421053,
      "median_change_yoy_amount": 482.88,
      "median_change_yoy_pct": 6.98,
      "median_rent": 2835,
      "name": "Berkeley",
      "slug": "berkeley-ca",
      "source_url": "https://www.zumper.com/rent-research/berkeley-ca",
      "state": "CA"
    }
  ],
  "neighborhood": null,
  "neighborhoods": [],
  "observed_at_ms": 1798473683975,
  "property_type": null,
  "property_types_table": [
    {
      "average_rent": 4095.5,
      "average_sqft": 586.85,
      "avg_change_month_pct": 6.890688898489531,
      "avg_change_yoy_pct": 47.99,
      "listing_count": 45,
      "median_change_month_pct": 4.465648854961832,
      "median_change_yoy_amount": 1328,
      "median_change_yoy_pct": 6.05,
      "median_ppb": 1791.26,
      "median_rent": 2540,
      "p75_ppb": 2130.47,
      "property_type": "apartments",
      "rent_ranges": [
        {
          "label": "$0 - $1,500",
          "percent": 6.25
        }
      ]
    }
  ],
  "scope": "city",
  "slug": "alameda-ca",
  "source_url": "https://www.zumper.com/rent-research/alameda-ca",
  "state": "CA",
  "stats": {
    "average_rent": 3054.1,
    "average_sqft": 775.92,
    "avg_change_month_pct": 0.3548636853552474,
    "avg_change_yoy_pct": 6.82,
    "listing_count": 42,
    "median_change_month_pct": 3.674063295743907,
    "median_change_yoy_amount": 195,
    "median_change_yoy_pct": 6.4,
    "median_rent": 2660,
    "rent_ranges": [
      {
        "label": "$0 - $1,500",
        "percent": 4.65
      }
    ]
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stats.median_rent` | Median monthly rent in USD for the selected market slice based on listings from the trailing 30 days. |
| `stats.median_change_month_pct` | Month-over-month percentage change in median rent. |
| `stats.median_change_yoy_pct` | Year-over-year percentage change in median rent. |
| `stats.listing_count` | Total count of active listings included in the market sample. |
| `stats.rent_ranges[].percent` | Percentage of listings falling within the price range designated by the label. |
| `bedrooms_table[].bedrooms` | Bedroom count category, such as studio, 1, 2, 3, or 4+. |
| `property_types_table[].property_type` | Property classification, such as apartments, condos, or houses. |
| `national.median_vs_national_ratio` | Ratio of the local median rent relative to the overall national median rent. |
| `nearby[].slug` | Location slug for an adjacent city, usable as the slug parameter in follow-up requests. |

### Notes

- The slug parameter accepts city slugs (e.g., 'alameda-ca'), neighborhood slugs ('san-francisco-ca/soma'), or full rent-research URLs; valid slugs can be looked up via [zumper/markets](markets.md).
- Setting bedrooms or property_type filters the headline values in stats and narrows down the breakdown tables.
- Data represents a rolling 30-day snapshot updated daily; for historical monthly series data over time, use [zumper/trend](trend.md).
- Data comes from Zumper rent research and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zumper/market.json`](../../../catalog/models/zumper/market.json) · Store page: https://www.sandbase.ai/model/zumper/market
