# US GSA CALC+ Labor Ceiling Rates API Search Ceiling Rates API: pricing, parameters and code examples

`gsa/search-ceiling-rates` · data API · US GSA CALC+ Labor Ceiling Rates API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-gsa-calc-labor-ceiling-rates-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gsa%2Fsearch-ceiling-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search GSA MAS awarded labor category hourly ceiling rates, vendor details, and contracts by keyword, education level, experience, and worksite.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gsa%2Fsearch-ceiling-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gsa%2Fsearch-ceiling-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gsa/search-ceiling-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gsa/search-ceiling-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gsa/search-ceiling-rates", {});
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
	result, err := c.Run(ctx, "gsa/search-ceiling-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gsa/search-ceiling-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | One-based page number (default 1).  |
| `limit` | number |  | Maximum items to return from the page (default 20, max 100).  |
| `keyword` | string |  | Labor category keyword search (e.g. software engineer, project manager).  |
| `worksite` | string |  | Worksite filter: customer, contractor, or both.  |
| `education` | string |  | Education level filter: HS (High School), AA (Associates), BA (Bachelors), MA (Masters), PHD (Ph.D.).  |
| `continuation` | string |  | Opaque page cursor returned by a previous call.  |
| `max_experience` | number |  | Maximum years of experience (mapped to experience_range).  |
| `min_experience` | number |  | Minimum years of experience (mapped to experience_range).  |

## Details

This API searches GSA CALC+ awarded federal labor category hourly ceiling rates from GSA Multiple Award Schedule (MAS) contracts. Users can query rates using criteria such as labor category keywords, required education level, years of experience, and worksite location. It returns detailed records of matching labor categories, current and future ceiling prices, vendor names, and contract details.

### Use cases

- Benchmark federal hourly billing rates against GSA MAS schedule pricing when preparing government contract bids.
- Verify whether proposed labor rates align with historical ceiling prices for specific education and experience levels.
- Compare price differentials between work performed at contractor sites versus government customer facilities.
- Assess prevailing wage ceilings and market rates across specific Special Item Numbers (SINs) or procurement categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gsa/search-ceiling-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor returned by a previous call. |
| `education` | string | No | Education level filter: HS (High School), AA (Associates), BA (Bachelors), MA (Masters), PHD (Ph.D.). |
| `keyword` | string | No | Labor category keyword search (e.g. software engineer, project manager). |
| `limit` | number | No | Maximum items to return from the page (default 20, max 100). |
| `max_experience` | number | No | Maximum years of experience (mapped to experience_range). |
| `min_experience` | number | No | Minimum years of experience (mapped to experience_range). |
| `page` | number | No | One-based page number (default 1). |
| `worksite` | string | No | Worksite filter: customer, contractor, or both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2",
  "items": [
    {
      "business_size": "S",
      "category": "Office Management; Human Capital; Miscellaneous",
      "contract_end": "2029-10-13",
      "contract_number": "GS02F0022W",
      "contract_start": "2009-10-14",
      "current_price": 20.1,
      "education_level": "High School",
      "id": 1784019177,
      "labor_category": "Customer Support",
      "min_years_experience": 1,
      "next_year_price": 20.1,
      "schedule": "MAS",
      "second_year_price": 20.1,
      "security_clearance": false,
      "sin": "561320",
      "subcategory": "Human Resources; Office Services; Complementary SINs",
      "vendor_name": "MANAGEMENT RECRUITERS OF FORT WORTH-SW, L.P.",
      "worksite": "Customer_Facility"
    }
  ],
  "limit": 20,
  "page": 1,
  "source_url": "https://api.gsa.gov/acquisition/calc/v3/api/ceilingrates/?page=1&page_size=20",
  "total_count": 10000,
  "total_relation": "gte"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string token used to request the next page of results. |
| `total_count` | The total number of labor rate records matching the search criteria. |
| `items[].labor_category` | The title or description of the labor role as awarded on the contract. |
| `items[].current_price` | The current hourly ceiling rate in US dollars. |
| `items[].next_year_price` | The scheduled hourly ceiling rate in US dollars for the following contract year. |
| `items[].education_level` | The minimum education requirement associated with the labor category. |
| `items[].min_years_experience` | The minimum required years of professional experience as an integer. |
| `items[].vendor_name` | The legal name of the awarded contractor offering the rate. |
| `items[].contract_number` | The GSA schedule contract identifier under which the labor rate was awarded. |
| `items[].worksite` | The designated job location type, such as Customer_Facility or Contractor_Facility. |

### Notes

- Pagination is supported through the 'page' parameter or by passing the opaque cursor returned in 'continuation' into subsequent requests.
- The 'limit' parameter sets the page size between 1 and 100 items, with a default of 20.
- The 'education' parameter accepts specific short codes: 'HS' (High School), 'AA' (Associates), 'BA' (Bachelors), 'MA' (Masters), and 'PHD' (Ph.D.).
- Data comes from US GSA CALC+ Labor Ceiling Rates API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gsa/search-ceiling-rates.json`](../../../catalog/models/gsa/search-ceiling-rates.json) · Store page: https://www.sandbase.ai/model/gsa/search-ceiling-rates
