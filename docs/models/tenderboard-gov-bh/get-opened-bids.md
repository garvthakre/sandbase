# Bahrain Tender Board Opened Bid Details API: pricing, parameters and code examples

`tenderboard-gov-bh/get-opened-bids` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Fget-opened-bids#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_opened_bids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fget-opened-bids#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fget-opened-bids#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/get-opened-bids", "tender_id": "55/2025/BTB (T78717(20))"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/get-opened-bids', {'tender_id': '55/2025/BTB (T78717(20))'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/get-opened-bids", {
  "tender_id": "55/2025/BTB (T78717(20))"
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/get-opened-bids", sandbase.Params{
		"tender_id": "55/2025/BTB (T78717(20))",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/get-opened-bids` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `source` | string |  | Source.  |
| `bid_type` | string |  | Bid type.  |
| `envelope` | string |  | Envelope.  |
| `tender_id` | string | yes | Tender Board number as in the opening results row, e.g. '55/2025/BTB (T78717(20))', or a pasted /OpenedTenderDetails/?id=... URL (its query parameters are used).  |

## Details

This API retrieves the opened bid details for a specific tender published by the Bahrain Tender Board. It returns high-level metadata such as the issuing authority, category, and opening date, alongside a list of submitted bids containing bidder names, price amounts, currencies, and bid statuses. You must provide a valid tender ID or a full opened tender detail URL.

### Use cases

- Track public bid amounts submitted by competing contractors for specific public tenders.
- Check the preliminary acceptance or suspension status of individual vendor proposals.
- Extract structured pricing options and currencies for procurement market intelligence.
- Audit the total number of received bids against the listed opened submissions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/get-opened-bids" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tender_id": "55/2025/BTB (T78717(20))"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bid_type` | string | No | Bid type. |
| `envelope` | string | No | Envelope. |
| `source` | string | No | Source. |
| `tender_id` | string | Yes | Tender Board number as in the opening results row, e.g. '55/2025/BTB (T78717(20))', or a pasted /OpenedTenderDetails/?id=... URL (its query parameters are used). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bids": [
    {
      "bid_values": [
        {
          "amount": 133602.26,
          "currency": "BHD",
          "option": null,
          "text": "BHD 133,602.260"
        }
      ],
      "bidder_name": "CONTRACT RESOURCES OIL FIELD SERVICES LLC",
      "rank": 1,
      "remarks": [],
      "status": "Accepted"
    }
  ],
  "bids_submitted": 5,
  "category": "Services",
  "date_opened": "2025-02-17",
  "date_opened_text": "Monday, 17 February 2025",
  "description": "The scope of work shall comprise all activities associated with the mechanical cleaning of tubes internally by pigging and subsequent intelligent pigging for...",
  "details": [
    {
      "label": "Issued by",
      "value": "Bapco Refining"
    }
  ],
  "invitation_method": "Public (LOCAL GCC)",
  "issued_by": "Bapco Refining",
  "observed_at_ms": 1798441871773,
  "pa_ref": "T78717(20)",
  "procedure": "RFP",
  "subject": "Internal Cleaning and Intelligent Pigging Service for 6VDU Heater in Shutdown 2025",
  "tender_id": "55/2025/BTB (T78717(20))",
  "tender_type": "External",
  "url": "https://www.tenderboard.gov.bh/OpenedTenderDetails/?id=55%2F2025%2FBTB+%28T78717%2820%29%29&source=New&envelope=TQ%2FPB%2FPQ&type=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tender_id` | The official Tender Board identification string, including year and reference code. |
| `date_opened` | The date when bids were publicly unsealed, formatted as YYYY-MM-DD. |
| `bids_submitted` | The total integer count of tender bids received. |
| `bids[].bidder_name` | The legal name of the company or consortium that submitted the bid. |
| `bids[].status` | The opening evaluation status assigned to the bid, such as 'Accepted', 'Accepted with Condition', or 'Suspended'. |
| `bids[].bid_values[].amount` | The numeric bid value submitted by the bidder. |
| `bids[].bid_values[].currency` | The three-letter currency code for the bid amount, such as BHD. |
| `issued_by` | The purchasing authority or entity that issued the tender. |

### Notes

- Use the `tender_id` returned from [tenderboard-gov-bh/search-opened-bids](search-opened-bids.md) or pass a full detail URL into the `tender_id` parameter.
- These values reflect public bid openings at submission time and do not represent final contract award decisions, which are published in [tenderboard-gov-bh/list-award-reports](list-award-reports.md).
- Tenders originating from older legacy archives (source 'Old') return a not found response because the source portal does not serve structured data for them.
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/get-opened-bids.json`](../../../catalog/models/tenderboard-gov-bh/get-opened-bids.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/get-opened-bids
