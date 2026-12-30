# BLS labor statistics Bls Cpi API: pricing, parameters and code examples

`bls/bls-cpi` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-cpi#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A direct inflation lookup by category; for other CPI items or percent changes use bls_series_search on survey cu and bls_series.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-cpi#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-cpi#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-cpi", "category": "all_items"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-cpi', {'category': 'all_items'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-cpi", {
  "category": "all_items"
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
	result, err := c.Run(ctx, "bls/bls-cpi", sandbase.Params{
		"category": "all_items",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-cpi` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string | yes | CPI-U expenditure category.  |
| `end_year` | number |  | End year.  |
| `area_code` | string |  | BLS CPI area code: 0000 U.S. city average, 0100 Northeast, 0200 Midwest, 0300 South, 0400 West, S49A Los Angeles, S12A New York, S23A Chicago, S37B Houston, S49B San Francisco. Pattern: ^[A-Za-z0-9]{4}$.  |
| `start_year` | number |  | Start year.  |
| `seasonally_adjusted` | boolean |  | Seasonally adjusted (CUSR) instead of unadjusted (CUUR). Only available for area_code 0000.  |

## Details

This API retrieves Consumer Price Index for All Urban Consumers (CPI-U) data for a specified expenditure category and geographic area. It returns monthly index observations alongside the resolved BLS series identifier and metadata. Requests accept parameters to specify the category, area code, seasonal adjustment, and an optional year range spanning up to 10 years.

### Use cases

- Track nationwide monthly inflation trends across standard consumer baskets such as food, energy, and shelter.
- Compare regional consumer price index levels between major metropolitan areas such as New York and Los Angeles.
- Calculate historical cost-of-living adjustments over a specific multi-year window.
- Retrieve baseline unadjusted or seasonally adjusted index values for economic reporting and financial models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-cpi" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "all_items"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area_code` | string | No | BLS CPI area code: 0000 U.S. city average, 0100 Northeast, 0200 Midwest, 0300 South, 0400 West, S49A Los Angeles, S12A New York, S23A Chicago, S37B Houston, S49B San Francisco. Pattern: ^[A-Za-z0-9]{4}$. |
| `category` | string | Yes | CPI-U expenditure category. |
| `end_year` | number | No | End year. |
| `seasonally_adjusted` | boolean | No | Seasonally adjusted (CUSR) instead of unadjusted (CUUR). Only available for area_code 0000. |
| `start_year` | number | No | Start year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "area_code": "0000",
  "category": "all_items",
  "count": 35,
  "exists": true,
  "first_date": "2024-01-01",
  "item_code": "SA0",
  "item_name": "All items",
  "last_date": "2026-11-01",
  "latest": {
    "date": "2026-11-01",
    "footnotes": [],
    "latest": true,
    "period": "M11",
    "period_name": "November",
    "raw_value": "336.040",
    "value": 336.04,
    "year": 2026
  },
  "messages": [],
  "observations": [
    {
      "date": "2024-01-01",
      "footnotes": [],
      "latest": false,
      "period": "M01",
      "period_name": "January",
      "raw_value": "308.417",
      "value": 308.417,
      "year": 2024
    }
  ],
  "observed_at_ms": 1798474740119,
  "seasonally_adjusted": false,
  "series_id": "CUUR0000SA0",
  "source_url": "https://data.bls.gov/timeseries/CUUR0000SA0",
  "units": "index (1982-84=100 unless the item footnotes say otherwise)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `series_id` | The resolved BLS series identifier combining the adjustment code, area code, and item code (for example, CUUR0000SA0). |
| `category` | The requested CPI-U expenditure category string, such as all_items, food, or shelter. |
| `area_code` | The four-character BLS geographic area code, default set to 0000 for the U.S. city average. |
| `seasonally_adjusted` | Boolean indicating whether the series uses seasonal adjustment (CUSR) or unadjusted values (CUUR). |
| `units` | The measurement unit definition for the index, typically based on 1982-84=100. |
| `latest.value` | The most recent numeric index value available in the requested observation window. |
| `observations[].date` | The reference date for the monthly index observation in YYYY-MM-DD format. |
| `observations[].period` | The BLS reporting period code, such as M01 through M12 for monthly readings. |
| `observations[].value` | The recorded numeric index value for the specified period. |

### Notes

- The optional query window supports a span of at most 10 years; if start_year and end_year are omitted, the API defaults to the latest 3 years.
- The seasonally_adjusted flag can only be set to true when area_code is set to 0000 (U.S. city average).
- To search for specific item codes or calculate percent changes across non-standard CPI series, use [bls/bls-series-search](bls-series-search.md) and [bls/bls-series](bls-series.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-cpi.json`](../../../catalog/models/bls/bls-cpi.json) · Store page: https://www.sandbase.ai/model/bls/bls-cpi
