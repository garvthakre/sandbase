# COMMBUYS Blanket Contract Details API: pricing, parameters and code examples

`commbuys/get-blanket` · data API · COMMBUYS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/commbuys.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=commbuys%2Fget-blanket#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_bids returns a `blanket_number`, or with a statewide contract number such as `C14597-vCurrent`, to read the awarded contract's summary and attachment URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fget-blanket#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=commbuys%2Fget-blanket#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "commbuys/get-blanket", "po_number": "C14597-vCurrent"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('commbuys/get-blanket', {'po_number': 'C14597-vCurrent'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("commbuys/get-blanket", {
  "po_number": "C14597-vCurrent"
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
	result, err := c.Run(ctx, "commbuys/get-blanket", sandbase.Params{
		"po_number": "C14597-vCurrent",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/commbuys/get-blanket` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted poSummary.sda URL carrying `docId=` (and optionally `releaseNbr=`); used when `po_number` is absent.  |
| `po_number` | string |  | buy order / master blanket number (the site's docId), e.g. `C14597-vCurrent` or `PO-21-1080-OSD03-SRC04-21090`. Pattern: ^[A-Za-z0-9]+(-[A-Za-z0-9]+)+$.  |
| `release_number` | string |  | Release number (`releaseNbr`); 0 is the master blanket. Defaults to the URL's value, else 0. Pattern: ^[0-9]{1,6}$.  |

## Details

The COMMBUYS Get Blanket API retrieves contract headers, validity dates, vendor profiles, line items, and attachment download links for a COMMBUYS master blanket or buy order. It accepts either a purchase order number with an optional release number or a direct COMMBUYS purchase order summary URL. Missing or blank fields from the source page are returned as null.

### Use cases

- Retrieve awarded contract terms and validity windows using a blanket number discovered via commbuys/search-bids.
- Download official state contract documents and agency attachments using the returned download URLs.
- Extract vendor contact information, vendor IDs, and profile URLs associated with awarded purchase orders.
- Review individual line items, unit costs, and units of measure for specific order releases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/commbuys/get-blanket" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"po_number": "C14597-vCurrent"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `po_number` | string | No | buy order / master blanket number (the site's docId), e.g. `C14597-vCurrent` or `PO-21-1080-OSD03-SRC04-21090`. Pattern: ^[A-Za-z0-9]+(-[A-Za-z0-9]+)+$. |
| `release_number` | string | No | Release number (`releaseNbr`); 0 is the master blanket. Defaults to the URL's value, else 0. Pattern: ^[0-9]{1,6}$. |
| `url` | string | No | A pasted poSummary.sda URL carrying `docId=` (and optionally `releaseNbr=`); used when `po_number` is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "actual_cost": "$0.00",
  "agency_attachments": [
    {
      "download_url": "https://www.commbuys.com/bso/external/purchaseorder/poSummary.sda?docId=C14597-vCurrent&releaseNbr=0&mode=download&downloadFileNbr=928359&external=true&paren...",
      "file_name": "0145970001",
      "file_number": "928359"
    }
  ],
  "alternate_id": null,
  "begin_date": "2003-07-01",
  "begin_date_text": "07/01/2003",
  "contact_instructions": "Eva Beurs, , Address: Dept.of Public Health State Laboratory Institue 305 South Street Jamaica Plain, MA 02130, Phone: (617) 983-6225, Email: eva.beurs@state...",
  "cooperative_purchasing_allowed": false,
  "days_aro": "0",
  "department": "1031CONVD - Default Data Conversion Department",
  "discount_percent": "0.00%",
  "end_date": "2112-06-30",
  "end_date_text": "06/30/2112",
  "entered_date_local": "2003-02-10T14:05:03",
  "entered_date_text": "02/10/2003 02:05:03 PM",
  "fiscal_year": "2003",
  "freight_terms": null,
  "heading": "Master Blanket Purchase Order C14597-vCurrent",
  "items": [
    {
      "description": null,
      "item_number": 1,
      "quantity": 1,
      "total_cost": "$0.00",
      "total_discount_amount": "$0.00",
      "unit_cost": "$0.00",
      "unit_of_measure": "EA - Each",
      "unspsc_code": null,
      "unspsc_codes": [],
      "unspsc_description": null
    }
  ],
  "location": "1031L - Default Data Conversion Location",
  "minor_status": null,
  "observed_at_ms": 1798476626340,
  "organization": "Department of Public Health",
  "payment_terms": null,
  "po_number": "C14597-vCurrent",
  "po_type": "Blanket",
  "print_format": null,
  "purchaser": "Charles Caron",
  "receipt_method": "Quantity",
  "release_number": "0",
  "release_type": "Standard Release",
  "retainage_percent": "0.00%",
  "shipping_method": null,
  "shipping_terms": null,
  "short_description": "400",
  "source_url": "https://www.commbuys.com/bso/external/purchaseorder/poSummary.sda?docId=C14597-vCurrent&releaseNbr=0&external=true&parentUrl=close",
  "special_instructions": null,
  "status": "3PS - Sent",
  "time_zone": "America/New_York",
  "type_code": "Non-Statewide Contract",
  "vendor": {
    "address": [
      "COMMBUYS Notifications"
    ],
    "name": "Conversion Vendor",
    "profile_url": "https://www.commbuys.com/bso/external/vendor/vendorProfileOrgInfo.sda?external=true&vendorId=99000000",
    "vendor_id": "99000000"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `po_number` | Purchase order or master blanket identifier string. |
| `status` | Current processing or approval status of the order, such as '3PS - Sent'. |
| `begin_date` | Contract start date formatted as YYYY-MM-DD. |
| `end_date` | Contract expiration date formatted as YYYY-MM-DD. |
| `cooperative_purchasing_allowed` | Boolean flag indicating whether cooperative purchasing is permitted under this contract. |
| `vendor.name` | Name of the awarded vendor organization. |
| `vendor.vendor_id` | Unique COMMBUYS numeric identifier for the vendor. |
| `agency_attachments[].download_url` | Direct URL for downloading an agency-uploaded contract attachment. |
| `items[].unit_of_measure` | Unit of measure designation for the line item, such as 'EA - Each'. |

### Notes

- To access the master blanket record, set `release_number` to '0' or leave it omitted to accept the default.
- If an invalid or unrecognized purchase order identifier is provided, the endpoint returns a `not_found` error.
- You can find blanket numbers for awarded contracts by querying [commbuys/search-bids](search-bids.md).
- Data comes from COMMBUYS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/commbuys/get-blanket.json`](../../../catalog/models/commbuys/get-blanket.json) · Store page: https://www.sandbase.ai/model/commbuys/get-blanket
