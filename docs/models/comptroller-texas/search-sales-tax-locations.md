# Texas Comptroller Search Sales Tax Locations API: pricing, parameters and code examples

`comptroller-texas/search-sales-tax-locations` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Fsearch-sales-tax-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find which businesses hold sales tax permits in a ZIP code, or locate a store by its trade name when the legal name is unknown; chain taxpayer_id into get_sales_tax_permit_holder or get_franchise_account.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-sales-tax-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-sales-tax-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/search-sales-tax-locations", "location_name": "Tesla"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/search-sales-tax-locations', {'location_name': 'Tesla'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/search-sales-tax-locations", {
  "location_name": "Tesla"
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
	result, err := c.Run(ctx, "comptroller-texas/search-sales-tax-locations", sandbase.Params{
		"location_name": "Tesla",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/search-sales-tax-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `status` | string |  | Status.  |
| `sort_by` | string |  | Sort column (the site's default is location_name).  |
| `zip_code` | string |  | Pattern: ^[0-9]{5}$.  |
| `page_size` | number |  | Page size.  |
| `sort_order` | string |  | Sort order.  |
| `location_name` | string |  | Location name.  |

## Details

This API searches Texas sales tax permitted business locations using a 5-digit ZIP code or an outlet trade name. It returns a paginated list of matching physical locations along with address details, permit validity dates, permit status, and the associated taxpayer ID.

### Use cases

- List all permitted sales tax locations operating within a specific 5-digit Texas ZIP code.
- Identify the legal taxpayer ID of a business when only its store or trade name is known.
- Filter for currently active or inactive sales tax permits across retail outlets.
- Retrieve taxpayer IDs to pass into [comptroller-texas/get-sales-tax-permit-holder](get-sales-tax-permit-holder.md) or [comptroller-texas/get-franchise-account](get-franchise-account.md) for full entity profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/search-sales-tax-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_name": "Tesla"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location_name` | string | No | Location name. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `sort_by` | string | No | Sort column (the site's default is location_name). |
| `sort_order` | string | No | Sort order. |
| `status` | string | No | Status. |
| `zip_code` | string | No | Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "locations": [
    {
      "city": "ARLINGTON",
      "location_name": "TESLA",
      "location_number": "00001",
      "permit_end_date": null,
      "permit_start_date": "2017-02-01",
      "state": "TX",
      "status": "INACTIVE",
      "street": "1200 BALLPARK WAY",
      "taxpayer_id": "32052717215",
      "zip": "76011"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798442611518,
  "page": 1,
  "page_size": 25,
  "query": {
    "location_name": "Tesla"
  },
  "returned": 25,
  "source_url": "https://comptroller.texas.gov/taxes/sales/taxpayer-search.php",
  "total_count": 82
}
```

### Response fields

| Field | Meaning |
|---|---|
| `locations[].location_name` | The registered trade or outlet name of the business location. |
| `locations[].location_number` | The five-digit identifier assigned to this specific outlet by the state. |
| `locations[].taxpayer_id` | The 11-digit Texas taxpayer identifier for the permit holder. |
| `locations[].status` | The current permit status for the location, such as ACTIVE or INACTIVE. |
| `locations[].street` | The street address where the permitted location operates. |
| `locations[].permit_start_date` | The date the sales tax permit became effective, formatted as YYYY-MM-DD. |
| `locations[].permit_end_date` | The date the sales tax permit ended in YYYY-MM-DD format, or null if still open. |
| `total_count` | The total number of permitted locations matching the search query. |
| `has_more` | Boolean flag indicating whether more pages of results are available. |

### Notes

- Queries accept either a `location_name` string or a 5-digit `zip_code` matching the regex `^[0-9]{5}$`.
- Results are paginated with `page` and `page_size` (up to 100 entries per page), default-sorted by location name.
- Use the returned `taxpayer_id` with [comptroller-texas/get-sales-tax-permit-holder](get-sales-tax-permit-holder.md) to retrieve owner information and mailing addresses.
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/search-sales-tax-locations.json`](../../../catalog/models/comptroller-texas/search-sales-tax-locations.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/search-sales-tax-locations
