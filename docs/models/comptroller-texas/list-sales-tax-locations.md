# Texas Comptroller Taxpayer Sales Tax Outlets API: pricing, parameters and code examples

`comptroller-texas/list-sales-tax-locations` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Flist-sales-tax-locations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_sales_tax_permits or get_sales_tax_permit_holder, to list every store, office or outlet a business holds a Texas sales tax permit for.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Flist-sales-tax-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Flist-sales-tax-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/list-sales-tax-locations", "taxpayer_id": "19121977292"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/list-sales-tax-locations', {'taxpayer_id': '19121977292'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/list-sales-tax-locations", {
  "taxpayer_id": "19121977292"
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
	result, err := c.Run(ctx, "comptroller-texas/list-sales-tax-locations", sandbase.Params{
		"taxpayer_id": "19121977292",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/list-sales-tax-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `filter` | string |  | Free-text filter over the location columns (the site's globalFilter).  |
| `status` | string |  | Status.  |
| `sort_by` | string |  | Sort column (the site's default is location_number).  |
| `page_size` | number |  | Page size.  |
| `sort_order` | string |  | Sort order.  |
| `taxpayer_id` | string | yes | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$\|^[0-9]-[0-9]{8}-[0-9]{2}$.  |

## Details

This API returns the permitted sales tax locations registered to a specific Texas taxpayer. Each result includes the outlet name, location number, physical address, and permit active/inactive date ranges. Requests require an 11-digit Texas taxpayer number and accept optional parameters for status filtering, text searching, and pagination.

### Use cases

- Audit all retail stores, distribution centers, or offices operated by a taxpayer in Texas.
- Verify whether a specific branch location holds an active sales tax permit.
- Track historical location opening and closure dates using permit effective ranges.
- Fetch complete outlet rosters after identifying a business with the permit holder search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/list-sales-tax-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"taxpayer_id": "19121977292"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | Free-text filter over the location columns (the site's globalFilter). |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `sort_by` | string | No | Sort column (the site's default is location_number). |
| `sort_order` | string | No | Sort order. |
| `status` | string | No | Status. |
| `taxpayer_id` | string | Yes | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$/^[0-9]-[0-9]{8}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": false,
  "locations": [
    {
      "city": "HOUSTON",
      "location_name": "TESLA MOTORS INC",
      "location_number": "00001",
      "permit_end_date": "2011-10-31",
      "permit_start_date": "2011-10-22",
      "state": "TX",
      "status": "INACTIVE",
      "street": "5085 WESTHEIMER RD STE 5250A",
      "taxpayer_id": "19121977292",
      "zip": "77056"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798442610290,
  "page": 1,
  "page_size": 25,
  "query": {},
  "returned": 15,
  "source_url": "https://comptroller.texas.gov/taxes/sales/taxpayer-search.php",
  "taxpayer_id": "19121977292",
  "total_count": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `locations[].location_number` | Zero-padded sequential identifier assigned to the outlet location under the taxpayer account. |
| `locations[].location_name` | Business or trade name listed for the specific outlet. |
| `locations[].status` | Current permit status for the location, such as ACTIVE or INACTIVE. |
| `locations[].permit_start_date` | Date the permit became effective at this location in YYYY-MM-DD format. |
| `locations[].permit_end_date` | Date the location permit closed or expired in YYYY-MM-DD format, or null if still active. |
| `locations[].street` | Physical street address of the outlet. |
| `locations[].city` | City where the outlet is physically located. |
| `total_count` | Total number of locations associated with the taxpayer that match the query. |
| `has_more` | Boolean flag indicating whether more pages of results exist beyond the current page. |

### Notes

- The taxpayer_id parameter accepts an 11-digit string, formatted either as numbers only (19121977292) or with standard dashes (1-91219772-92).
- Pagination is controlled using page and page_size, with page_size supporting up to 100 records per request.
- To look up a business's 11-digit identifier before querying locations, use [comptroller-texas/search-sales-tax-permits](search-sales-tax-permits.md) or [comptroller-texas/get-sales-tax-permit-holder](get-sales-tax-permit-holder.md).
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/list-sales-tax-locations.json`](../../../catalog/models/comptroller-texas/list-sales-tax-locations.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/list-sales-tax-locations
