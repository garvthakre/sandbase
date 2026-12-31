# Texas SmartBuy ESBD Solicitation Details API: pricing, parameters and code examples

`txsmartbuy/get-solicitation` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fget-solicitation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading the full notice and attachment links for an id returned by search_solicitations or found in an ESBD URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-solicitation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-solicitation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/get-solicitation", "solicitation_id": "HHS0018226"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/get-solicitation', {'solicitation_id': 'HHS0018226'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/get-solicitation", {
  "solicitation_id": "HHS0018226"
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
	result, err := c.Run(ctx, "txsmartbuy/get-solicitation", sandbase.Params{
		"solicitation_id": "HHS0018226",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/get-solicitation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted ESBD notice URL: https://www.txsmartbuy.gov/esbd/<id> or /esbd-presolicitations/<id>. Sets notice_type from the path.  |
| `notice_type` | string |  | Defaults to 'presolicitation' when the id starts with 'Pre-', else 'solicitation'; set it to override.  |
| `solicitation_id` | string |  | Public solicitation id, e.g. HHS0017399v3 or Pre-701-26-027. Either this or url.  |

## Details

This API retrieves detailed information for a single Texas Electronic State Business Daily (ESBD) solicitation or pre-solicitation notice. It accepts either a public solicitation ID or a full Texas SmartBuy ESBD URL as input. The response includes procurement descriptions, deadlines, estimated contract values, point of contact details, NIGP commodity codes, and download links for all notice attachments.

### Use cases

- Retrieve complete procurement descriptions and download attachment files for an ID found via [txsmartbuy/search-solicitations](search-solicitations.md).
- Parse ESBD notice URLs directly from external tracking spreadsheets to extract contact emails and response submission links.
- Check the current posting status, response deadline, and any addenda posted for a specific state procurement ID.
- Extract NIGP classification codes and highway district regional coverage for a designated tender.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/get-solicitation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"solicitation_id": "HHS0018226"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `notice_type` | string | No | Defaults to 'presolicitation' when the id starts with 'Pre-', else 'solicitation'; set it to override. |
| `solicitation_id` | string | No | Public solicitation id, e.g. HHS0017399v3 or Pre-701-26-027. Either this or url. |
| `url` | string | No | Pasted ESBD notice URL: https://www.txsmartbuy.gov/esbd/<id> or /esbd-presolicitations/<id>. Sets notice_type from the path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "addendum": null,
  "agency_name": "Dept Of State Health Services - 537",
  "agency_number": "537",
  "attachments": [
    {
      "description": "PCS_137G_Formal_IFB_Pharmacy product TopRx",
      "file_id": "34279255",
      "file_name": "ESBD_581407_1796945208187_HHS0018226_PCS_137G_Formal_IFB_Pharmacy product TopRx.pdf",
      "url": "https://www.txsmartbuy.gov/core/media/media.nl?id=34279255&c=852252&h=JdvWrok7boyph7P4Or_u-xI_pTRZDML5joEBij63-OXAdsuo&_xt=.pdf"
    }
  ],
  "awardees": [],
  "bid_response_email": "pcsbids@hhs.texas.gov",
  "bid_response_url": "https://iamonline.hhs.state.tx.us/",
  "cancellation_note": null,
  "cancelled_date": null,
  "contact": {
    "email": "Gustavo.chamorro@hhs.texas.gov",
    "name": "Gustavo Chamorro",
    "phone": "(512) 406-2630"
  },
  "created": "12/10/2026 5:22 pm",
  "ctcd_certification_number": "1900023962",
  "currency": "USD",
  "description_html": "<p>HHSC PCS is seeking competitive bids to establish contract(s) for Lentocilin. Due to the unavailability of Bicillin, the FDA has authorized a similar medi...",
  "description_text": "HHSC PCS is seeking competitive bids to establish contract(s) for Lentocilin. Due to the unavailability of Bicillin, the FDA has authorized a similar medicat...",
  "estimated_value": 325096,
  "estimated_value_text": "325,096.00",
  "external_url": null,
  "goods_or_service": null,
  "highway_districts": [
    {
      "district": "1",
      "name": "Paris"
    }
  ],
  "internal_id": "581407",
  "last_modified": "12/27/2026 10:31 pm",
  "nigp_codes": [
    {
      "code": "26972",
      "description": "Miscellaneous Drugs And Pharmaceuticals (Not Otherwise Classified)"
    }
  ],
  "no_award_note": null,
  "notes": [],
  "notice_type": "solicitation",
  "observed_at_ms": 1798442925490,
  "plan_repost": false,
  "posting_date": "12/10/2026",
  "posting_date_iso": "2026-12-10",
  "posting_requirement": "14+ Days for Entire Solicitation Package",
  "repost_url": null,
  "response_due_date": "12/28/2026",
  "response_due_local": "2026-12-28T22:30:00",
  "response_due_time": "10:30 PM",
  "solicitation_id": "HHS0018226",
  "source_url": "https://www.txsmartbuy.gov/esbd/HHS0018226",
  "state_agency_certification": "CTCD",
  "status": "Addendum Posted",
  "status_code": "6"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `solicitation_id` | The public identifier assigned to the solicitation or pre-solicitation notice. |
| `status` | The current state of the procurement notice, such as 'Addendum Posted'. |
| `estimated_value` | The projected contract value represented as a numeric integer in USD. |
| `response_due_local` | The proposal submission deadline formatted as an ISO-8601 local timestamp (YYYY-MM-DDTHH:MM:SS). |
| `contact.email` | The direct email address for the agency's procurement point of contact. |
| `attachments[].url` | The signed, direct URL used to download the corresponding solicitation file attachment. |
| `nigp_codes[].code` | The 5-digit National Institute of Governmental Purchasing (NIGP) commodity code classifying the goods or services. |
| `highway_districts[].name` | The geographic Texas highway district name where the contracted work or delivery applies. |

### Notes

- You must provide either 'solicitation_id' or 'url'; passing 'url' automatically determines the notice type from the URL path.
- The 'notice_type' parameter defaults to 'presolicitation' if the ID begins with 'Pre-', and defaults to 'solicitation' otherwise.
- Attachment download URLs include signed access parameters and tokens directly in their query strings.
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/get-solicitation.json`](../../../catalog/models/txsmartbuy/get-solicitation.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/get-solicitation
