# Texas SmartBuy ESBD Award Details API: pricing, parameters and code examples

`txsmartbuy/get-award` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fget-award#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a buy-order award returned by search_awards.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-award#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-award#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/get-award", "po_number": "EF067992"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/get-award', {'po_number': 'EF067992'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/get-award", {
  "po_number": "EF067992"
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
	result, err := c.Run(ctx, "txsmartbuy/get-award", sandbase.Params{
		"po_number": "EF067992",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/get-award` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted award URL: https://www.txsmartbuy.gov/esbdawards/<po_number>.  |
| `po_number` | string |  | buy order number, e.g. 27P0001913. Either this or url.  |

## Details

This API retrieves detailed information for a single Texas Electronic State Business Daily (ESBD) award-without-solicitation notice. It accepts either a purchase order number or a full Texas SmartBuy award URL as the lookup identifier. The response contains award metadata including title, total amount, issuing agency, NIGP classification codes, dates, and awarded vendor contact details.

### Use cases

- Load complete contract details for an individual buy order found via the search awards endpoint.
- Verify the final awarded amount, vendor name, and vendor contact info for a specific purchase order.
- Extract NIGP commodity and service codes associated with state agency direct awards.
- Audit state agency purchasing records by pulling award dates, creator contacts, and modification timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/get-award" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"po_number": "EF067992"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `po_number` | string | No | buy order number, e.g. 27P0001913. Either this or url. |
| `url` | string | No | Pasted award URL: https://www.txsmartbuy.gov/esbdawards/<po_number>. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_number": "696",
  "amount": 26486.64,
  "amount_text": "26,486.64",
  "attachments": [],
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
  "notes": [],
  "observed_at_ms": 1798442926862,
  "po_number": "EF067992",
  "removed": false,
  "source_url": "https://www.txsmartbuy.gov/esbdawards/EF067992",
  "status": null,
  "time_zone": "America/Chicago",
  "title": "Diagnose and Repair of 2024 Ford",
  "vendor": {
    "email": "nelsonamayacollision@outlook.com",
    "name": "Amaya International LLC",
    "phone": "(936) 439-4545",
    "vendor_id": "1843901022"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `po_number` | The purchase order or buy order number identifying the award. |
| `agency_number` | The three-digit code identifying the issuing Texas state agency. |
| `amount` | Total monetary value of the award as a floating-point number in USD. |
| `award_date_iso` | The date the award was issued in ISO 8601 format (YYYY-MM-DD). |
| `description` | A brief textual summary of the goods or services procured under the order. |
| `nigp_codes[].code` | The 5-digit National Institute of Governmental Purchasing (NIGP) commodity code. |
| `nigp_codes[].description` | Official title or category description for the NIGP commodity code. |
| `vendor.name` | Legal business name of the awarded contractor or vendor. |
| `vendor.vendor_id` | Unique state vendor identification number for the awarded entity. |
| `source_url` | Direct URL to the public award notice page on txsmartbuy.gov. |

### Notes

- You must provide either `po_number` or `url` in the request body to fetch the record.
- Use [txsmartbuy/search-awards](search-awards.md) to query across historical awards and discover valid purchase order numbers.
- You can map the numerical agency identifier from `agency_number` to an agency name using [txsmartbuy/list-agencies](list-agencies.md).
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/get-award.json`](../../../catalog/models/txsmartbuy/get-award.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/get-award
