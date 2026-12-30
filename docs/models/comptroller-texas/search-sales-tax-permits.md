# Texas Comptroller Search Sales Tax Permits API: pricing, parameters and code examples

`comptroller-texas/search-sales-tax-permits` · data API · Texas Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comptroller-texas%2Fsearch-sales-tax-permits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find sole proprietors, out-of-state sellers and other permit holders that are not in the franchise tax register, or confirm a business holds an active Texas sales tax permit.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-sales-tax-permits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comptroller-texas%2Fsearch-sales-tax-permits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comptroller-texas/search-sales-tax-permits", "search_type": "legal_name"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comptroller-texas/search-sales-tax-permits', {'search_type': 'legal_name'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comptroller-texas/search-sales-tax-permits", {
  "search_type": "legal_name"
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
	result, err := c.Run(ctx, "comptroller-texas/search-sales-tax-permits", sandbase.Params{
		"search_type": "legal_name",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comptroller-texas/search-sales-tax-permits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fein` | string |  | 9-digit federal employer identification number, with or without the dash. Pattern: ^[0-9]{9}$\|^[0-9]{2}-[0-9]{7}$.  |
| `page` | number |  | 1-based page; the next page number is also returned as the continuation cursor.  |
| `status` | string |  | Permit status filter; omit for both.  |
| `sort_by` | string |  | Sort column (the site's default is taxpayer_id).  |
| `last_name` | string |  | Last name.  |
| `page_size` | number |  | Rows per page, at most 100 (the site's cap).  |
| `first_name` | string |  | First name.  |
| `sort_order` | string |  | Sort order.  |
| `middle_name` | string |  | Middle name.  |
| `search_type` | string | yes | `legal_name` needs business_name; `name` needs first_name and last_name (middle_name optional); `fein` needs fein; `taxpayer_id` needs taxpayer_id.  |
| `taxpayer_id` | string |  | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$\|^[0-9]-[0-9]{8}-[0-9]{2}$.  |
| `business_name` | string |  | Legal business name fragment (search_type legal_name).  |

## Details

This API searches Texas sales and use tax permit records by legal business name, individual owner name, federal employer identification number (FEIN), or state taxpayer number. It returns matching permit holders along with their permit status, address details, federal tax IDs, and Texas taxpayer IDs. Requests require setting a `search_type` and supplying the matching identifier or name query.

### Use cases

- Verify whether a vendor or contractor maintains an active Texas sales tax permit.
- Identify sole proprietors or out-of-state sellers operating in Texas that do not appear in the state franchise tax registry.
- Look up an entity's 11-digit Texas taxpayer number using its federal employer identification number (FEIN).
- Retrieve an initial taxpayer ID to query related business outlets or franchise accounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comptroller-texas/search-sales-tax-permits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_name": "Tesla", "search_type": "legal_name"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_name` | string | No | Legal business name fragment (search_type legal_name). |
| `fein` | string | No | 9-digit federal employer identification number, with or without the dash. Pattern: ^[0-9]{9}$/^[0-9]{2}-[0-9]{7}$. |
| `first_name` | string | No | First name. |
| `last_name` | string | No | Last name. |
| `middle_name` | string | No | Middle name. |
| `page` | number | No | 1-based page; the next page number is also returned as the continuation cursor. |
| `page_size` | number | No | Rows per page, at most 100 (the site's cap). |
| `search_type` | string | Yes | `legal_name` needs business_name; `name` needs first_name and last_name (middle_name optional); `fein` needs fein; `taxpayer_id` needs taxpayer_id. |
| `sort_by` | string | No | Sort column (the site's default is taxpayer_id). |
| `sort_order` | string | No | Sort order. |
| `status` | string | No | Permit status filter; omit for both. |
| `taxpayer_id` | string | No | Texas 11-digit taxpayer number, with or without the 1-8-2 dashes. Pattern: ^[0-9]{11}$/^[0-9]-[0-9]{8}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798442613948,
  "page": 1,
  "page_size": 25,
  "permit_holders": [
    {
      "business_name": "TESLA, LP",
      "city": "EL PASO",
      "fei_number": "260894778",
      "first_name": null,
      "foreign_country": null,
      "foreign_postal_code": null,
      "foreign_province": null,
      "individual_name": null,
      "last_name": null,
      "middle_name": null,
      "name_prefix": null,
      "name_suffix": null,
      "state": "TX",
      "status": "INACTIVE",
      "street": "7740 BIG BEND DR",
      "taxpayer_id": "12608947789",
      "zip": "79904",
      "zip4": "3538"
    }
  ],
  "query": {
    "business_name": "Tesla",
    "search_type": "legal_name"
  },
  "returned": 25,
  "source_url": "https://comptroller.texas.gov/taxes/sales/taxpayer-search.php",
  "total_count": 36
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of permit holder records matching the search query across all pages. |
| `has_more` | Boolean indicator showing if additional pages of results are available. |
| `next_page` | Next page number to pass in the request for cursor-based pagination. |
| `permit_holders[].business_name` | Registered legal entity name of the sales tax permit holder. |
| `permit_holders[].fei_number` | Nine-digit federal employer identification number (FEIN) without hyphens. |
| `permit_holders[].status` | Current status of the sales tax permit, such as ACTIVE or INACTIVE. |
| `permit_holders[].street` | Mailing street address registered for the permit holder. |
| `permit_holders[].taxpayer_id` | Eleven-digit Texas state taxpayer identification number. |
| `permit_holders[].zip` | Five-digit ZIP code for the registered address. |

### Notes

- The `search_type` parameter determines required inputs: `legal_name` requires `business_name`, `name` requires `first_name` and `last_name`, `fein` requires a 9-digit `fein`, and `taxpayer_id` requires an 11-digit `taxpayer_id`.
- Pagination is 1-based and configured using `page` and `page_size`, with a maximum limit of 100 rows per page.
- Results can be filtered directly by permit state using the `status` parameter set to ACTIVE or INACTIVE.
- The returned `taxpayer_id` can be used to look up specific outlets via [comptroller-texas/list-sales-tax-locations](list-sales-tax-locations.md) or tax standing via [comptroller-texas/get-franchise-account](get-franchise-account.md).
- Data comes from Texas Comptroller and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comptroller-texas/search-sales-tax-permits.json`](../../../catalog/models/comptroller-texas/search-sales-tax-permits.json) · Store page: https://www.sandbase.ai/model/comptroller-texas/search-sales-tax-permits
