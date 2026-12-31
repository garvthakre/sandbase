# Bahrain Tender Board Tender Details API: pricing, parameters and code examples

`tenderboard-gov-bh/get-tender` · data API · Bahrain Tender Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bahrain-tender-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderboard-gov-bh%2Fget-tender#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a Tender Board number from search_tenders or search_opened_bids (or a pasted /TenderDetails/?id= URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fget-tender#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderboard-gov-bh%2Fget-tender#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderboard-gov-bh/get-tender", "tender_id": "55/2025/BTB (T78717(20))"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderboard-gov-bh/get-tender', {'tender_id': '55/2025/BTB (T78717(20))'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderboard-gov-bh/get-tender", {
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
	result, err := c.Run(ctx, "tenderboard-gov-bh/get-tender", sandbase.Params{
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

Same call via the path form: `POST /v1/api/tenderboard-gov-bh/get-tender` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tender_id` | string | yes | Tender Board number as the site prints it, e.g. '55/2025/BTB (T78717(20))', or a pasted https://www.tenderboard.gov.bh/TenderDetails/?id=... URL.  |

## Details

This API retrieves detailed information for a single Bahrain Tender Board procurement record using its tender board number or full details URL. It returns procurement specifications including issuing authority, bond amounts, schedule deadlines, bid validity, and all raw detail fields. It supports lookups for both active and archived tenders.

### Use cases

- Load complete bidding requirements and bond values after finding a tender via search.
- Monitor closing dates and document purchase deadlines to prevent missed submission windows.
- Extract technical project descriptions and bilingual scope notes for automated tender matching.
- Parse key procurement parameters such as SME exclusivity, contract duration, and alternate bid allowances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderboard-gov-bh/get-tender" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tender_id": "55/2025/BTB (T78717(20))"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tender_id` | string | Yes | Tender Board number as the site prints it, e.g. '55/2025/BTB (T78717(20))', or a pasted https://www.tenderboard.gov.bh/TenderDetails/?id=... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_notes": "Tender Title : Internal Cleaning and Intelligent Pigging Service for 6VDU Heater in Shutdown 2025 خدمات التنظيف الداخلي والتنظيف الذكي لسخان وحدة التقطير الف...",
  "alternate_bid_allowed": true,
  "bid_validity": "180 days",
  "closing_date": "2025-02-16",
  "closing_date_text": "Sunday, 16 February 2025",
  "contract_duration": "1 Year",
  "description": "The scope of work shall comprise all activities associated with the mechanical cleaning of tubes internally by pigging and subsequent intelligent pigging for...",
  "details": [
    {
      "label": "Issued by",
      "value": "Bapco Refining"
    }
  ],
  "initial_bond": "BD 1000",
  "invitation_method": "Public (LOCAL GCC)",
  "issued_by": "Bapco Refining",
  "observed_at_ms": 1798441872346,
  "opening_date": "2025-02-17",
  "opening_date_text": "Monday, 17 February 2025",
  "pa_ref": "T78717(20)",
  "publish_date": "2025-01-23",
  "publish_date_text": "Thursday, 23 January 2025",
  "purchase_before": "2025-02-08",
  "purchase_before_text": "Saturday, 08 February 2025",
  "sme_exclusive": null,
  "subject": "Internal Cleaning and Intelligent Pigging Service for 6VDU Heater in Shutdown 2025",
  "tender_fees": "BD 50",
  "tender_id": "55/2025/BTB (T78717(20))",
  "tender_type": "External",
  "url": "https://www.tenderboard.gov.bh/TenderDetails/?id=55%2F2025%2FBTB+%28T78717%2820%29%29"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tender_id` | The official Tender Board reference identifier, typically formatted with the year, BTB code, and internal reference number. |
| `subject` | The primary title or summary headline of the tender. |
| `pa_ref` | The purchasing authority's internal reference number for the procurement. |
| `issued_by` | Name of the government body, ministry, or state-owned enterprise issuing the tender. |
| `initial_bond` | The required bid guarantee amount, expressed in Bahraini Dinars (BD). |
| `closing_date` | The bid submission deadline in YYYY-MM-DD format. |
| `opening_date` | The date when submitted bids will be officially unsealed in YYYY-MM-DD format. |
| `alternate_bid_allowed` | Boolean flag indicating whether bidders are permitted to submit secondary alternative proposals. |
| `details[]` | List of all raw key-value parameter pairs extracted directly from the tender specification page. |
| `details[].label` | The field name or header label of a specification item. |

### Notes

- The `tender_id` input accepts either the exact string printed on the site (e.g., `55/2025/BTB (T78717(20))`) or a direct `https://www.tenderboard.gov.bh/TenderDetails/?id=...` URL.
- If an invalid or non-existent identifier is provided, the endpoint returns a not-found error even though the underlying portal returns an HTTP 200 page.
- Use [tenderboard-gov-bh/search-tenders](search-tenders.md) to discover valid tender identifiers across active and closed listings.
- To view competing vendor proposals and submitted pricing once bids have been unsealed, look up the tender via [tenderboard-gov-bh/get-opened-bids](get-opened-bids.md).
- Data comes from Bahrain Tender Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderboard-gov-bh/get-tender.json`](../../../catalog/models/tenderboard-gov-bh/get-tender.json) · Store page: https://www.sandbase.ai/model/tenderboard-gov-bh/get-tender
