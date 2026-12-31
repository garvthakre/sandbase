# OregonBuys Bid Details API: pricing, parameters and code examples

`oregonbuys/get-bid` · data API · OregonBuys · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oregonbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oregonbuys%2Fget-bid#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_bids or list_open_bids, to read a solicitation in full or to get its attachment download URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Fget-bid#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oregonbuys%2Fget-bid#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oregonbuys/get-bid", "bid_number": "S-Q10089-00018700"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oregonbuys/get-bid', {'bid_number': 'S-Q10089-00018700'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oregonbuys/get-bid", {
  "bid_number": "S-Q10089-00018700"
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
	result, err := c.Run(ctx, "oregonbuys/get-bid", sandbase.Params{
		"bid_number": "S-Q10089-00018700",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oregonbuys/get-bid` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted bidDetail.sda URL carrying `docId=`; used when `bid_number` is absent.  |
| `bid_number` | string |  | Bid solicitation number (the site's docId), e.g. `S-44000-00017920`. Pattern: ^[A-Za-z0-9]+-[A-Za-z0-9]+-[0-9]+$.  |

## Details

This API retrieves complete solicitation details from OregonBuys for a single procurement notice. It requires either a formatted solicitation `bid_number` or a direct OregonBuys URL containing the `docId` query parameter. Returned data includes procurement headers, agency contact details, itemized line entries, and direct document download links.

### Use cases

- Retrieve stateless download links for public bid packets, amendments, and specifications.
- Extract NIGP classification codes, quantities, and units of measure for individual line items.
- Verify solicitation deadlines, opening dates, and procurement methods after identifying a lead.
- Obtain purchaser contact information and physical delivery addresses for bid compliance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oregonbuys/get-bid" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bid_number": "S-Q10089-00018700"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bid_number` | string | No | Bid solicitation number (the site's docId), e.g. `S-44000-00017920`. Pattern: ^[A-Za-z0-9]+-[A-Za-z0-9]+-[0-9]+$. |
| `url` | string | No | A pasted bidDetail.sda URL carrying `docId=`; used when `bid_number` is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allow_electronic_quote": false,
  "alternate_id": null,
  "available_date_text": "12/24/2026 11:29:27 AM",
  "bid_number": "S-Q10089-00018700",
  "bid_opening_date_local": "2027-01-25T23:59:59",
  "bid_opening_date_text": "01/25/2027 11:59:59 PM",
  "bid_type": "OPEN",
  "bill_to_address": "Dan Bryant\n3949 S 6th St\nKlamath Falls, OR 97603\nUS\nEmail: daniel.bryant@klamathtribalhealth.org\nPhone: (775) 882-1487",
  "bulletin_description": null,
  "department": "Q1008901 - Finance",
  "description": "RFP-KTHFS-2027-001 - Chiloquin Fitness Center Gym Equipment Purchase and Installation",
  "discipline_type": "Supplies",
  "file_attachments": [
    {
      "download_url": "https://oregonbuys.gov/bso/external/bidDetail.sda?docId=S-Q10089-00018700&mode=download&downloadFileNbr=856135&external=true&parentUrl=close",
      "file_name": "RFP-KTHFS-2027-001--Chiloquin Fitness Ctr Gym Equipment RFP Packet",
      "file_number": "856135"
    }
  ],
  "fiscal_year": "27",
  "form_attachments": [],
  "info_contact": null,
  "informal_bid": false,
  "items": [
    {
      "description": "REQUEST FOR PROPOSAL Project: RFP-KTHFS-2027-001 - Chiloquin Fitness Center Gym Equipment Purchase and Installation The Klamath Tribes / Klamath Tribal Healt...",
      "item_number": 1,
      "nigp_code": "805-57",
      "nigp_description": "Gymnasium Apparatus and Equipment: Bicycle Trainers, Climbing Ropes, Exerciser Units, Game Standards, Horizontal, Parallel, and Stall Bars",
      "quantity": 1,
      "total_cost": null,
      "total_discount_amount": null,
      "unit_cost": null,
      "unit_of_measure": "EA - Each"
    }
  ],
  "location": "Q1001 - Finance",
  "notice_type": null,
  "observed_at_ms": 1798476916479,
  "organization": "Klamath Tribal Health and Family Services",
  "pre_bid_conference": "N/A",
  "print_format": null,
  "procurement_method": "Master Blanket Selection Process (BVA/RFQ)",
  "purchase_method": "Open Market",
  "purchaser": "Dan Bryant",
  "required_date": null,
  "ship_to_address": "Dan Bryant\n3949 S 6th St\nKlamath Falls, OR 97603\nUS\nEmail: daniel.bryant@klamathtribalhealth.org\nPhone: (775) 882-1487",
  "source_url": "https://oregonbuys.gov/bso/external/bidDetail.sda?docId=S-Q10089-00018700&external=true&parentUrl=close",
  "time_zone": "America/Los_Angeles"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bid_number` | The unique solicitation identifier, matching the site's docId format. |
| `bid_opening_date_local` | The bid submission and opening deadline expressed as an ISO 8601 local timestamp. |
| `organization` | The government agency, department, or tribal entity issuing the solicitation. |
| `purchaser` | The primary procurement officer or buyer assigned to manage the bid. |
| `file_attachments[].download_url` | Stateless direct link to download the public attachment file. |
| `file_attachments[].file_name` | The display filename of the uploaded attachment. |
| `items[].item_number` | The sequential line item number assigned within the solicitation. |
| `items[].nigp_code` | The National Institute of Governmental Purchasing commodity code for the item. |
| `items[].quantity` | The required count or volume requested for the specific line item. |
| `ship_to_address` | The multiline shipping destination and recipient contact details. |

### Notes

- Supply either `bid_number` (matching `^[A-Za-z0-9]+-[A-Za-z0-9]+-[0-9]+$`) or a full `url` containing `docId=`; if `bid_number` is provided, `url` is ignored.
- Invalid or missing solicitations return a `not_found` error, and supplier-restricted views (such as plan holder lists or submitted quotes) are not accessible.
- To look up valid solicitation identifiers, use [oregonbuys/search-bids](search-bids.md) or [oregonbuys/list-open-bids](list-open-bids.md).
- Data comes from OregonBuys and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oregonbuys/get-bid.json`](../../../catalog/models/oregonbuys/get-bid.json) · Store page: https://www.sandbase.ai/model/oregonbuys/get-bid
