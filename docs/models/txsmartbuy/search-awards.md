# Texas SmartBuy ESBD Search Awards API: pricing, parameters and code examples

`txsmartbuy/search-awards` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fsearch-awards#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding Texas agency buy-order awards and vendors; follow with get_award for notes and attachments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-awards#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fsearch-awards#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/search-awards"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/search-awards', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/search-awards", {});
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
	result, err := c.Run(ctx, "txsmartbuy/search-awards", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/search-awards` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call.  |
| `keyword` | string |  | Free-text keyword. Bare keyword searches over the whole ESBD can take a minute upstream; combine with status, agency_number or dates when possible.  |
| `nigp_code` | string |  | NIGP class (3 digits) or class-item (5 digits) code, e.g. 925 or 92500 (see list_nigp_codes). Pattern: ^[0-9]{3}([0-9]{2})?$.  |
| `po_number` | string |  | Exact buy order number, e.g. 27P0001913.  |
| `award_type` | string |  | Site award-type code as returned in award_type_code (e.g. 5 Other). Pattern: ^[0-9]{1,2}$.  |
| `awarded_to` | string |  | Award-date upper bound, YYYY-MM-DD. Requires awarded_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `awarded_from` | string |  | Award-date lower bound, YYYY-MM-DD. Requires awarded_to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `agency_number` | string |  | Texas agency / SmartBuy member number, e.g. 529 (see list_agencies; the suffix of agency_name). Pattern: ^[A-Za-z0-9]+$.  |

## Details

This endpoint searches Texas Electronic State Business Daily (ESBD) award notices for buy orders posted without an associated formal solicitation. It accepts optional filters including agency number, purchase order number, NIGP code, award type, keyword, and award date ranges. Results return metadata on the contract, agency, award amount, and receiving vendor.

### Use cases

- Track recent emergency and non-solicited purchase orders issued by specific Texas state agencies.
- Monitor contract awards and direct purchasing activity within designated NIGP commodity codes.
- Identify vendors winning buy-order contracts along with their contact information and award amounts.
- Locate purchase order records by PO number to retrieve detailed attachments using [txsmartbuy/get-award](get-award.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/search-awards" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_number` | string | No | Texas agency / SmartBuy member number, e.g. 529 (see list_agencies; the suffix of agency_name). Pattern: ^[A-Za-z0-9]+$. |
| `award_type` | string | No | Site award-type code as returned in award_type_code (e.g. 5 Other). Pattern: ^[0-9]{1,2}$. |
| `awarded_from` | string | No | Award-date lower bound, YYYY-MM-DD. Requires awarded_to. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `awarded_to` | string | No | Award-date upper bound, YYYY-MM-DD. Requires awarded_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `keyword` | string | No | Free-text keyword. Bare keyword searches over the whole ESBD can take a minute upstream; combine with status, agency_number or dates when possible. |
| `nigp_code` | string | No | NIGP class (3 digits) or class-item (5 digits) code, e.g. 925 or 92500 (see list_nigp_codes). Pattern: ^[0-9]{3}([0-9]{2})?$. |
| `page` | number | No | 1-based page; 24 rows per page (fixed by the site). Use next_page from the previous call. |
| `po_number` | string | No | Exact buy order number, e.g. 27P0001913. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "items": [
    {
      "agency_number": "696",
      "amount": 26486.64,
      "amount_text": "26,486.64",
      "award_date": "12/23/2026",
      "award_date_iso": "2026-12-23",
      "award_type": "Other",
      "award_type_code": "5",
      "created_by": "Tx Dept Crim. Justice/inst Div - 696 : Merary.Obregon-Cervantes@tdcj.texas.gov",
      "currency": "USD",
      "description": "Diagnose and repair of 2024 Ford.",
      "internal_id": "554954",
      "last_modified": "12/24/2026 6:01 am",
      "nigp_codes": [
        {
          "code": "92819",
          "description": "Body And Frame Work (Including Undercoating)"
        }
      ],
      "po_number": "EF067992",
      "removed": false,
      "source_url": "https://www.txsmartbuy.gov/esbdawards/EF067992",
      "status": null,
      "title": "Diagnose and Repair of 2024 Ford",
      "vendor": {
        "email": "nelsonamayacollision@outlook.com",
        "name": "Amaya International LLC",
        "phone": "(936) 439-4545",
        "vendor_id": "1843901022"
      }
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798441747576,
  "page": 1,
  "page_size": 24,
  "query": {
    "agency_number": null,
    "award_type": null,
    "awarded_from": null,
    "awarded_to": null,
    "keyword": null,
    "nigp_code": null,
    "po_number": null
  },
  "source_url": "https://www.txsmartbuy.gov/esbdawards",
  "time_zone": "America/Chicago",
  "total": 29082
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of award items returned in the current response page. |
| `total` | The total number of awards matching the search criteria across all pages. |
| `items[].po_number` | The purchase order identifier assigned to the buy-order award. |
| `items[].agency_number` | The numerical identifier of the issuing Texas state agency or SmartBuy member. |
| `items[].amount` | The monetary value of the award as a numeric float in USD. |
| `items[].award_date_iso` | The date the purchase order was awarded in YYYY-MM-DD format. |
| `items[].award_type` | The category of the award, such as Emergency, DIR Contract, or Other. |
| `items[].nigp_codes[].code` | The 3-digit class or 5-digit class-item National Institute of Governmental Purchasing commodity code. |
| `items[].vendor.name` | The legal business name of the awarded vendor. |
| `items[].vendor.vendor_id` | The unique state vendor identification number. |

### Notes

- Results are fixed at 24 items per page; advance through pages using the 1-based `page` parameter or the value supplied in `next_page`.
- Date filters require both `awarded_from` and `awarded_to` to be set together in YYYY-MM-DD format.
- You can look up valid agency codes via [txsmartbuy/list-agencies](list-agencies.md) and commodity codes via [txsmartbuy/list-nigp-codes](list-nigp-codes.md).
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/search-awards.json`](../../../catalog/models/txsmartbuy/search-awards.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/search-awards
