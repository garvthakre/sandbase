# Zumper rent research Metro Report API: pricing, parameters and code examples

`zumper/metro-report` · data API · Zumper rent research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zumper-rent-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zumper%2Fmetro-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Metro-level rankings of cities by one-bedroom rent; `market` for a single city's statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmetro-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zumper%2Fmetro-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zumper/metro-report", "metro_slug": "san-francisco-ca"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zumper/metro-report', {'metro_slug': 'san-francisco-ca'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zumper/metro-report", {
  "metro_slug": "san-francisco-ca"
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
	result, err := c.Run(ctx, "zumper/metro-report", sandbase.Params{
		"metro_slug": "san-francisco-ca",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zumper/metro-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `metro_slug` | string | yes | Metro slug such as 'san-francisco-ca', 'new-york-ny', 'los-angeles-ca'; one of the 32 in `national_report.metro_report_slugs`.  |

## Details

This API returns Zumper's monthly metro rent report for one of 32 supported US metropolitan areas. It provides rankings of the three most and least expensive cities by one-bedroom rent, the fastest growing cities month-over-month and year-over-year, narrative summaries, and chart image URLs. Requests require a single `metro_slug` string parameter.

### Use cases

- Comparing the most and least expensive rental cities within a specific metropolitan area.
- Identifying neighboring cities with the highest month-over-month or year-over-year rent growth.
- Displaying pre-generated chart graphics and summary text in regional real estate market reports.
- Tracking whether overall rent levels in a metropolitan area are increasing or declining.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zumper/metro-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"metro_slug": "san-francisco-ca"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `metro_slug` | string | Yes | Metro slug such as 'san-francisco-ca', 'new-york-ny', 'los-angeles-ca'; one of the 32 in `national_report.metro_report_slugs`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "created_on": 1740100204,
  "currency": "USD",
  "fastest_growing_mom": [
    {
      "city": {
        "name": "Hayward",
        "slug": "hayward-ca",
        "state": null
      },
      "rank": 1,
      "sentence": "had the largest monthly growth rate, up 6.1%.",
      "tied": []
    }
  ],
  "fastest_growing_yoy": [
    {
      "city": {
        "name": "San Francisco",
        "slug": "san-francisco-ca",
        "state": null
      },
      "rank": 1,
      "sentence": "continued to have the fastest growing rent, up 26% since this time last year.",
      "tied": []
    }
  ],
  "has_metro_declined": false,
  "images": [
    "https://img.zumpercdn.com/s3_images/Cities_Ranked_by_1_Bedroom_Rent_-_2026-12-02T092412.093.png"
  ],
  "intro": "The Zumper San Francisco Bay Area Metro Report analyzed active listings last month across metro cities to show the most and least expensive cities and cities...",
  "last_updated": "2026-12-07",
  "least_expensive": [
    {
      "city": {
        "name": "Vallejo",
        "slug": "vallejo-ca",
        "state": null
      },
      "rank": 1,
      "sentence": "was the most affordable city with one-bedrooms priced at $1,570.",
      "tied": []
    }
  ],
  "metro_name": "San Francisco Bay Area",
  "metro_slug": "san-francisco-ca",
  "modified_on": 1796653950,
  "most_expensive": [
    {
      "city": {
        "name": "San Francisco",
        "slug": "san-francisco-ca",
        "state": null
      },
      "rank": 1,
      "sentence": "ranked as the most expensive city with one-bedrooms priced at $4,410.",
      "tied": []
    }
  ],
  "observed_at_ms": 1798476844377,
  "report_id": 256,
  "source_url": "https://www.zumper.com/rent-research/san-francisco-ca#rent-report"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `metro_name` | Name of the metropolitan area covered by the report. |
| `last_updated` | Date when the report was published or revised, formatted as YYYY-MM-DD. |
| `has_metro_declined` | Boolean indicating whether median rents across the metro area decreased overall. |
| `images[]` | HTTPS URLs pointing to PNG charts representing city rankings, price tables, and rent evolution. |
| `most_expensive[].city.name` | Name of a top-ranked city with the highest one-bedroom median rent. |
| `most_expensive[].rank` | Numeric rank of the city, starting at 1 for the most expensive. |
| `least_expensive[].sentence` | Summary statement stating the city's rank and median one-bedroom rent amount. |
| `least_expensive[].tied[].name` | Name of any additional city sharing the same rank and median rent. |
| `fastest_growing_mom[].sentence` | Summary statement describing the city's month-over-month rent percentage change. |
| `fastest_growing_yoy[].sentence` | Summary statement describing the city's year-over-year rent percentage change. |

### Notes

- The `metro_slug` must match one of the 32 supported metro slugs, which can be looked up using [zumper/national-report](national-report.md).
- Each ranking category (`most_expensive`, `least_expensive`, `fastest_growing_mom`, `fastest_growing_yoy`) contains up to three ranked entries based on one-bedroom listings.
- To fetch comprehensive rental statistics for a standalone city rather than comparative metro rankings, use [zumper/market](market.md).
- Data comes from Zumper rent research and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zumper/metro-report.json`](../../../catalog/models/zumper/metro-report.json) · Store page: https://www.sandbase.ai/model/zumper/metro-report
