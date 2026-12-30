# Los Angeles Certificates of Occupancy Contractor Activity API: pricing, parameters and code examples

`data-lacity/contractor-activity` · data API · Los Angeles Certificates of Occupancy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-certificates-of-occupancy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-lacity%2Fcontractor-activity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who builds the most in Los Angeles for a permit type, ZIP or period; contractor market share for new construction, additions or pools.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fcontractor-activity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-lacity%2Fcontractor-activity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-lacity/contractor-activity", "issued_since": "2025-01-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-lacity/contractor-activity', {'issued_since': '2025-01-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-lacity/contractor-activity", {
  "issued_since": "2025-01-01"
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
	result, err := c.Run(ctx, "data-lacity/contractor-activity", sandbase.Params{
		"issued_since": "2025-01-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-lacity/contractor-activity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Only sites in this five-digit ZIP code. Pattern: ^[0-9]{5}$.  |
| `sort` | string |  | permits_desc: most certificates first, then valuation; valuation_desc: largest total valuation first.  |
| `limit` | number |  | Contractors per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$.  |
| `permit_type` | string |  | Only permits whose type, sub-type or occupancy group matches these words: Bldg-New, pool, apartment, commercial.  |
| `issued_since` | string | yes | First certificate issue date counted, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `issued_until` | string |  | Last certificate issue date counted, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API aggregates and ranks licensed contractors named on City of Los Angeles certificates of occupancy within a specified date window, excluding owner-builder permits. It accepts filters for issuance dates, permit types, and ZIP codes, returning summary counts and valuations for each business. Results are ordered either by total completed permits or aggregate project valuation.

### Use cases

- Identify top-performing residential and commercial builders across the City of Los Angeles by total completed permits.
- Evaluate local contractor market share by project valuation within a specific five-digit ZIP code.
- Track general building activity for specialized project categories such as new construction, apartments, or pools.
- Find active contractors within a date range before retrieving their individual project histories using license numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-lacity/contractor-activity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issued_since": "2025-01-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]{1,7}$. |
| `issued_since` | string | Yes | First certificate issue date counted, inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `issued_until` | string | No | Last certificate issue date counted, inclusive (YYYY-MM-DD); open-ended when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Contractors per page. |
| `permit_type` | string | No | Only permits whose type, sub-type or occupancy group matches these words: Bldg-New, pool, apartment, commercial. |
| `sort` | string | No | permits_desc: most certificates first, then valuation; valuation_desc: largest total valuation first. |
| `zip` | string | No | Only sites in this five-digit ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "3f9m-afei",
    "name": "Building and Safety Certificate of Occupancy",
    "portal": "data.lacity.org",
    "updated_at": "2026-12-28T14:08:35Z",
    "url": "https://data.lacity.org/d/3f9m-afei"
  },
  "issued_since": "2025-01-01",
  "issued_until": null,
  "jurisdiction": {
    "county": "Los Angeles County",
    "name": "City of Los Angeles",
    "state": "CA"
  },
  "license": {
    "attribution": "Los Angeles Department of Building and Safety (LADBS): Building and Safety Certificate of Occupancy (https://data.lacity.org/d/3f9m-afei)",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473265619,
  "records": [
    {
      "first_issued_date": "2025-03-10",
      "housing_units": 169,
      "last_issued_date": "2026-08-12",
      "license": {
        "attribution": "Los Angeles Department of Building and Safety (LADBS): Building and Safety Certificate of Occupancy (https://data.lacity.org/d/3f9m-afei)",
        "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
        "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
      },
      "license_number": "1086392",
      "license_type": "B",
      "name": "HILLCREST CONSTRUCTION GROUP LLC",
      "permits": 87,
      "source_url": "https://data.lacity.org/resource/3f9m-afei.json?%24where=contractors_business_name+IS+NOT+NULL+AND+contractors_business_name+%21%3D+%27OWNER-BUILDER%27+AND+c...",
      "total_valuation_usd": 36300737.3
    }
  ],
  "source_url": "https://data.lacity.org/resource/3f9m-afei.json?%24where=contractors_business_name+IS+NOT+NULL+AND+contractors_business_name+%21%3D+%27OWNER-BUILDER%27+AND+c..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor records returned in the current response page. |
| `next_cursor` | A numeric cursor string to pass into the cursor parameter of the next request to fetch the subsequent page of results. |
| `records[].name` | The legal business name of the contractor associated with the certificates of occupancy. |
| `records[].license_number` | The contractor's state license board (CSLB) registration number as a string. |
| `records[].license_type` | The CSLB license classification code for the contractor, such as B for General Building Contractor. |
| `records[].permits` | The total number of permits completed with an issued certificate of occupancy during the queried period. |
| `records[].total_valuation_usd` | The cumulative declared valuation across all completed permits for the contractor, represented in US dollars. |
| `records[].housing_units` | The total count of residential dwelling units associated with the completed permits. |
| `records[].first_issued_date` | The earliest certificate of occupancy issue date for this contractor within the window, formatted as YYYY-MM-DD. |
| `records[].last_issued_date` | The most recent certificate of occupancy issue date for this contractor within the window, formatted as YYYY-MM-DD. |

### Notes

- Date parameters (issued_since and issued_until) must use the YYYY-MM-DD format, and the optional zip parameter requires a five-digit numeric string.
- Pagination uses the next_cursor value as the cursor parameter on subsequent requests alongside identical filter options.
- If no named contractor activity is found matching your filter parameters, the response returns HTTP 200 with an empty records array and a count of 0.
- To inspect individual permits and project details for a specific contractor, pass records[].license_number into [data-lacity/search-certificates](search-certificates.md).
- Data comes from Los Angeles Certificates of Occupancy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-lacity/contractor-activity.json`](../../../catalog/models/data-lacity/contractor-activity.json) · Store page: https://www.sandbase.ai/model/data-lacity/contractor-activity
