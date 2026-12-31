# Alberta Purchasing Connection Posting Details API: pricing, parameters and code examples

`purchasing-alberta-ca/get-posting` · data API · Alberta Purchasing Connection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-purchasing-connection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=purchasing-alberta-ca%2Fget-posting#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_postings, or when a user pastes a https://purchasing.alberta.ca/posting/AB-YYYY-NNNNN link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fget-posting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fget-posting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "purchasing-alberta-ca/get-posting", "reference_number": "AB-2026-06670"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('purchasing-alberta-ca/get-posting', {'reference_number': 'AB-2026-06670'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("purchasing-alberta-ca/get-posting", {
  "reference_number": "AB-2026-06670"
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
	result, err := c.Run(ctx, "purchasing-alberta-ca/get-posting", sandbase.Params{
		"reference_number": "AB-2026-06670",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/purchasing-alberta-ca/get-posting` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A posting page URL: https://purchasing.alberta.ca/posting/AB-2026-06670  |
| `reference_number` | string |  | Posting reference number, e.g. AB-2026-06670 (leading zeros optional). Exactly one of reference_number or url. Pattern: ^[Aa][Bb]-[0-9]{4}-[0-9]{1,5}$.  |

## Details

This API retrieves the full public procurement record for a single opportunity from the Alberta Purchasing Connection using either its posting reference number or its web URL. Returned records contain procurement details including project descriptions, deadlines, trade agreement classifications, buyer contact information, document metadata, registered plan holders, and contract award data.

### Use cases

- Fetch detailed procurement requirements and dates after identifying an opportunity via [purchasing-alberta-ca/search-postings](search-postings.md).
- Parse structured procurement metadata directly from a user-submitted Alberta Purchasing Connection web link.
- Track status changes, cancellation notices, and amendment history for an active solicitation.
- Identify awarded vendors, award amounts, or participating plan holders for market intelligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/purchasing-alberta-ca/get-posting" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reference_number": "AB-2026-06670"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reference_number` | string | No | Posting reference number, e.g. AB-2026-06670 (leading zeros optional). Exactly one of reference_number or url. Pattern: ^[Aa][Bb]-[0-9]{4}-[0-9]{1,5}$. |
| `url` | string | No | A posting page URL: https://purchasing.alberta.ca/posting/AB-2026-06670 |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "actual_trade_agreement": null,
  "actual_value": null,
  "additional_requirements": null,
  "amended_on_utc": null,
  "amendment_description": null,
  "amendment_number": 0,
  "awarded_on_utc": null,
  "awards": [],
  "bidder_list_posted": false,
  "bidders": [],
  "bidders_list_comment": null,
  "cancel_date": null,
  "cancellation_reason": null,
  "cancelled_on_utc": "2026-10-16T23:00:40.550375Z",
  "category": "SRV",
  "close_date_time": "2026-10-27T16:00:00",
  "commodity_codes": [
    {
      "class": null,
      "class_title": null,
      "code": "77000000",
      "commodity": null,
      "commodity_title": null,
      "family": null,
      "family_title": null,
      "gsin_code": "E199",
      "id": 6419,
      "level": "Segment",
      "segment": "77000000",
      "segment_title": "Environmental Services",
      "title": "Environmental Services"
    }
  ],
  "contact": {
    "address_line1": "9803-102A Avenue",
    "address_line2": null,
    "city": "Edmonton",
    "country": "Canada",
    "other_contact_method_details": "All inquiries and questions, including technical inquiries and inquiries regarding the procedure of this Sourcing Event, are to be made via SAP Ariba Event M...",
    "postal_code": "T5J 3A3",
    "preferred_contact_method": "other",
    "province": "Alberta",
    "title": "Senior Buyer"
  },
  "contracting_entity_addresses": [
    {
      "city": "Edmonton",
      "country": "CA",
      "postal_code": "T5J 3A3",
      "state_province": "CA-AB",
      "street_address": "9803-102A Avenue",
      "street_address2": null
    }
  ],
  "contracting_organization_id": "a64a620a-f020-4bc8-ab85-c1ec1e87a441",
  "created_on_utc": "2026-10-04T05:12:21.348399Z",
  "currency": "CAD",
  "delivery_end_date": "2027-11-30T23:59:00",
  "delivery_start_date": "2026-12-01T00:00:00",
  "documents": [
    {
      "amendment_number": 0,
      "description": null,
      "filename": "935775 Cancellation Letter.pdf",
      "id": "4232705f-fe82-490e-a56b-eb0ad4075527",
      "mime_type": "application/pdf",
      "size_bytes": 69437,
      "title": "935775 Cancellation Letter",
      "type_code": "CANCELLATION-NOTICE",
      "uploaded_on_utc": "2026-10-16T22:59:32Z",
      "version": 0
    }
  ],
  "documents_downloadable": false,
  "estimated_trade_agreement": "NWPTA",
  "estimated_trade_agreement_type_code": "TA-01",
  "estimated_value": 0,
  "external_origin_link": "https://portal.us.bn.cloud.ariba.com/dashboard/public/appext/comsapsbncdiscoveryui#/RfxEvent/preview/1110027187?anId=ANONYMOUS",
  "id": "dd3a1153-eb9a-4f4d-8db8-d88397e7f159",
  "information_session": {
    "date_time": null,
    "details": null,
    "is_mandatory": false
  },
  "interested_suppliers": [
    {
      "address": null,
      "branch_or_regional_office_name": null,
      "business_name": "WELLIFT INCORPORATED",
      "id": "2ec98ee3-0861-4b75-9d8d-8facb6558cd1",
      "operating_or_trade_name": null,
      "supplier_id": "727d3650-6f74-4c81-a2fe-92a3650615da",
      "website_url": null
    }
  ],
  "is_award_notice": false,
  "is_direct_award": false,
  "is_general_notice": false,
  "is_notice": false,
  "is_posted_on_behalf_of": false,
  "is_unawardable": false,
  "last_amendment_date": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `reference_number` | The standard Alberta Purchasing Connection reference code formatted as 'AB-YYYY-NNNNN'. |
| `status` | The current lifecycle status of the opportunity, such as CANCELLED or OPEN. |
| `close_date_time` | The deadline timestamp for bid submissions in local time. |
| `estimated_value` | Estimated procurement monetary value in Canadian dollars (CAD). |
| `commodity_codes[]` | Array of categorized commodity references, including UNSPSC segmentation, family, class, and GSIN codes. |
| `contact` | Procurement officer contact information including location and inquiry guidelines. |
| `documents[]` | Metadata for attached procurement files, including file name, MIME type, upload timestamp, and size in bytes. |
| `interested_suppliers[]` | List of businesses registered as interested suppliers or plan holders for the procurement. |
| `submission` | Rules and channel specifications for submitting tender responses, such as third-party portal requirements. |

### Notes

- Supply exactly one parameter: either `reference_number` (matching `^[Aa][Bb]-[0-9]{4}-[0-9]{1,5}$`) or a full posting `url`.
- Returns a 404 not found status if the reference number does not match an existing public procurement record.
- The `documents` array exposes file metadata only; raw document binaries require interactive portal verification and are not returned.
- You can search for valid opportunity references using [purchasing-alberta-ca/search-postings](search-postings.md).
- Data comes from Alberta Purchasing Connection and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/purchasing-alberta-ca/get-posting.json`](../../../catalog/models/purchasing-alberta-ca/get-posting.json) · Store page: https://www.sandbase.ai/model/purchasing-alberta-ca/get-posting
