# COMMBUYS Bid Details API: pricing, parameters and code examples

`commbuys/get-bid` · data API · COMMBUYS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/commbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=commbuys%2Fget-bid#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_bids or list_open_bids, to read a solicitation in full or to get its attachment download URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fget-bid#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fget-bid#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "commbuys/get-bid", "bid_number": "BD-27-1030-0H100-0H002-136500"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('commbuys/get-bid', {'bid_number': 'BD-27-1030-0H100-0H002-136500'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("commbuys/get-bid", {
  "bid_number": "BD-27-1030-0H100-0H002-136500"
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
	result, err := c.Run(ctx, "commbuys/get-bid", sandbase.Params{
		"bid_number": "BD-27-1030-0H100-0H002-136500",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/commbuys/get-bid` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted bidDetail.sda URL carrying `docId=`; used when `bid_number` is absent.  |
| `bid_number` | string |  | Bid solicitation number (the site's docId), e.g. `BD-27-1060-ITD00-ITD00-133949`. Pattern: ^[A-Za-z0-9]+(-[A-Za-z0-9]+)+$.  |

## Details

This API fetches the complete details of a single COMMBUYS bid solicitation using either a bid number or a full bid detail page URL. It returns metadata including purchasing organization, opening dates, line items with UNSPSC classifications, and direct download links for public attachments. Blank or unpopulated values are returned as null rather than empty strings or zeros.

### Use cases

- Extract item-level procurement specs and UNSPSC categories after identifying candidate solicitations.
- Retrieve stateless download URLs for public RFP files and contractor notices.
- Verify pre-bid conference requirements, eligibility criteria, and submission deadlines for a given bid.
- Parse billing and shipping department contacts for public sector procurement outreach.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/commbuys/get-bid" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bid_number": "BD-27-1030-0H100-0H002-136500"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bid_number` | string | No | Bid solicitation number (the site's docId), e.g. `BD-27-1060-ITD00-ITD00-133949`. Pattern: ^[A-Za-z0-9]+(-[A-Za-z0-9]+)+$. |
| `url` | string | No | A pasted bidDetail.sda URL carrying `docId=`; used when `bid_number` is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allow_electronic_quote": false,
  "alternate_id": null,
  "bid_number": "BD-27-1030-0H100-0H002-136500",
  "bid_opening_date_local": "2027-02-02T14:00:00",
  "bid_opening_date_text": "02/02/2027 02:00:00 PM",
  "bid_type": "OPEN",
  "bill_to_address": "Construction Unit\n10 Park Plaza\nBoston, MA 02116\nUS\nEmail: Noname@state.ma.us\nPhone: (999) 999-9999",
  "bulletin_description": "Do Not Use COMMBUYS to Bid on this Project",
  "department": "0H100 - HIGHWAY",
  "description": "616323 AMHERST-SUNDERLAND FAP No. NHP(NHS)-004S(044)X Pavement Preservation on SR116 (MM 24.06-28.",
  "file_attachments": [
    {
      "download_url": "https://www.commbuys.com/bso/external/bidDetail.sda?docId=BD-27-1030-0H100-0H002-136500&mode=download&downloadFileNbr=2300878&external=true&parentUrl=close",
      "file_name": "616323 Notice to Contractors",
      "file_number": "2300878"
    }
  ],
  "fiscal_year": "27",
  "form_attachments": [],
  "info_contact": "eric.m.cardone@dot.state.ma.us",
  "informal_bid": false,
  "invitation_only": false,
  "items": [
    {
      "description": "AMHERST-SUNDERLAND FAP No. NHP(NHS)-004S(044)X Pavement Preservation on SR116 (MM 24.06-28.70) (616323)",
      "item_number": 1,
      "quantity": 1,
      "total_cost": "$4,856,000.00",
      "total_discount_amount": "$0.00",
      "unit_cost": "$4,856,000.00",
      "unit_of_measure": "EA - Each",
      "unspsc_code": "72-14-11-03-0000",
      "unspsc_codes": [
        "72-14-11"
      ],
      "unspsc_description": "Highway and road paving service"
    }
  ],
  "location": "0H002 - Construction Statewide Contracts",
  "observed_at_ms": 1798476621935,
  "organization": "Department of Transportation",
  "pre_bid_conference": "Notice to Contractors",
  "print_format": null,
  "purchase_method": "Open Market",
  "purchaser": "Alex Deng",
  "required_date": null,
  "required_quote_attachments": [],
  "sbpp_eligible": true,
  "ship_to_address": "Construction Unit\n10 Park Plaza\nBoston, MA 02116\nUS\nEmail: Noname@state.ma.us\nPhone: (999) 999-9999",
  "source_url": "https://www.commbuys.com/bso/external/bidDetail.sda?docId=BD-27-1030-0H100-0H002-136500&external=true&parentUrl=close",
  "time_zone": "America/New_York",
  "type_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `bid_number` | The unique solicitation identifier (docId), structured as hyphen-separated alphanumeric codes. |
| `bid_opening_date_local` | The bid opening deadline formatted as an ISO 8601 timestamp without timezone offset. |
| `bulletin_description` | Important public alerts or procedural notes regarding bid submission instructions. |
| `file_attachments[].download_url` | Direct URL to download the public bid attachment file without requiring an active session. |
| `file_attachments[].file_name` | The display name of the uploaded document or attachment. |
| `items[].unspsc_code` | The primary commodity segment code assigned to the line item, such as 72-14-11-03-0000. |
| `items[].unit_cost` | The estimated or stated cost per unit as a formatted currency string, including currency symbols and commas. |
| `items[].quantity` | The requested item count as an integer. |
| `sbpp_eligible` | Boolean indicating whether the solicitation is designated for the Small Business Purchasing Program. |
| `ship_to_address` | The delivery destination, contact department, email, and phone number formatted as a newline-separated string. |

### Notes

- Supply either `bid_number` (e.g., `BD-27-1030-0H100-0H002-136500`) or a complete `url` parameter containing `docId=`; provide one or the other.
- Unknown bid numbers return a `not_found` response, and supplier-restricted pages like quotes and bid holder lists are not accessible through this endpoint.
- To find bid IDs for this endpoint, search or browse active solicitations with [commbuys/search-bids](search-bids.md) and [commbuys/list-open-bids](list-open-bids.md).
- Data comes from COMMBUYS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/commbuys/get-bid.json`](../../../catalog/models/commbuys/get-bid.json) · Store page: https://www.sandbase.ai/model/commbuys/get-bid
