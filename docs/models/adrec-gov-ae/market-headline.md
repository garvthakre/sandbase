# ADREC Abu Dhabi real estate market data Market Headline API: pricing, parameters and code examples

`adrec-gov-ae/market-headline` · data API · ADREC Abu Dhabi real estate market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/adrec-abu-dhabi-real-estate-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adrec-gov-ae%2Fmarket-headline#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A quick market snapshot before drilling into search_sales, sales_statistics, rent_statistics or price_index.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fmarket-headline#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adrec-gov-ae%2Fmarket-headline#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adrec-gov-ae/market-headline"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adrec-gov-ae/market-headline', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adrec-gov-ae/market-headline", {});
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
	result, err := c.Run(ctx, "adrec-gov-ae/market-headline", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adrec-gov-ae/market-headline` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Language of every string value the API returns (district, property type, ...); numbers are unchanged.  |

## Details

This API returns high-level headline metrics for the Abu Dhabi real estate market, including year-to-date transaction aggregates, overall sales and rental volumes, and property price indices. It accepts an optional request body parameter to select the language of string fields in the response.

### Use cases

- Populate an executive dashboard with top-line Abu Dhabi property market totals and annual growth rates.
- Track year-over-year percentage shifts in residential apartment and villa sales prices.
- Monitor residential rental index performance across property types alongside active lease counts.
- Determine baseline transaction activity before requesting granular records via deeper search endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adrec-gov-ae/market-headline" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of every string value the API returns (district, property type, ...); numbers are unchanged. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "AED",
  "dashboard_url": "https://adrec.gov.ae/en/property_and_index/adrec-dashboard",
  "language": "en",
  "observed_at_ms": 1798441896618,
  "rent_price_index": {
    "apartment": {
      "index_value": 108.4405,
      "yoy_change": 7.0773
    },
    "villa": {
      "index_value": 104.9812,
      "yoy_change": 2.886
    }
  },
  "rented_residential_units": 233410,
  "rented_residential_units_yoy_change": 0.015,
  "sale_price_index": {
    "apartment": {
      "index_value": 164.219,
      "yoy_change": 23.3759
    },
    "villa": {
      "index_value": 180.5256,
      "yoy_change": 17.9039
    }
  },
  "source_urls": [
    "https://adrec.gov.ae/api/feature/MarketPerformance/AdrecStatistics"
  ],
  "transaction_value_aed": 221074175239.7,
  "transaction_value_yoy_change": 0.5381,
  "transaction_volume": 49729,
  "transaction_volume_yoy_change": 0.1761,
  "year_to_date": {
    "fdi_value_aed": 33848694859.11,
    "mortgage_value_aed": 60639204078.75,
    "sale_value_aed": 154214450995.59,
    "transaction_value_aed": 221818356646
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code for all financial amounts (AED). |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `transaction_value_aed` | Total market transaction value recorded in AED. |
| `transaction_value_yoy_change` | Year-over-year change in transaction value expressed as a decimal ratio. |
| `transaction_volume` | Total count of real estate transactions recorded. |
| `rented_residential_units` | Total count of currently rented residential units. |
| `sale_price_index.apartment.index_value` | Current sales price index value for residential apartments. |
| `sale_price_index.apartment.yoy_change` | Year-over-year percentage change in the apartment sales price index. |
| `year_to_date.fdi_value_aed` | Year-to-date foreign direct investment value in AED. |
| `year_to_date.mortgage_value_aed` | Year-to-date total mortgage transaction value in AED. |

### Notes

- Accepts an optional JSON body with a 'language' code (such as 'en') to control the language of text values; numeric indicators remain unaffected.
- Returns a single fixed snapshot object rather than a paginated collection.
- For granular transaction-level records or district breakdowns, use [adrec-gov-ae/search-sales](search-sales.md) or [adrec-gov-ae/sales-statistics](sales-statistics.md).
- Data comes from ADREC Abu Dhabi real estate market data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adrec-gov-ae/market-headline.json`](../../../catalog/models/adrec-gov-ae/market-headline.json) · Store page: https://www.sandbase.ai/model/adrec-gov-ae/market-headline
