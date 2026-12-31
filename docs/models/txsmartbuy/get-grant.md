# Texas SmartBuy ESBD Grant Details API: pricing, parameters and code examples

`txsmartbuy/get-grant` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Fget-grant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading a grant opportunity returned by search_grants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-grant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Fget-grant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/get-grant", "grant_number": "320-32027-00029"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/get-grant', {'grant_number': '320-32027-00029'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/get-grant", {
  "grant_number": "320-32027-00029"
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
	result, err := c.Run(ctx, "txsmartbuy/get-grant", sandbase.Params{
		"grant_number": "320-32027-00029",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/get-grant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted grant URL: https://www.txsmartbuy.gov/esbd-grants/<grant_number>.  |
| `grant_number` | string |  | Grant opportunity number, e.g. 320-32027-00029. Either this or url.  |

## Details

This API returns detailed information for a single Texas Electronic State Business Daily (ESBD) grant opportunity. It provides program descriptions, award funding ranges, eligibility rules, issuing agency contact info, and attachment links. Requests require either a specific grant number or a full Texas SmartBuy grant URL.

### Use cases

- Retrieve complete program descriptions and file attachments after identifying an opportunity through search.
- Check eligibility classifications and matching requirements to qualify potential applicants.
- Extract award amounts and submission deadlines into internal pipeline tracking tools.
- Pull agency contact details and physical addresses for submission inquiries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/get-grant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grant_number": "320-32027-00029"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `grant_number` | string | No | Grant opportunity number, e.g. 320-32027-00029. Either this or url. |
| `url` | string | No | Pasted grant URL: https://www.txsmartbuy.gov/esbd-grants/<grant_number>. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activity_categories": [
    "Employment & Training"
  ],
  "additional_eligibility_info": null,
  "agency_address": {
    "city": "Austin",
    "line1": "101 E. 15th Street",
    "line2": null,
    "state": "Texas",
    "zip": "78778"
  },
  "agency_id": "8542",
  "agency_name": "Texas Workforce Commission - 320",
  "agency_url": "https://www.twc.texas.gov/",
  "agreement_type": "Competitive",
  "application_deadline_date": "10/6/2026",
  "application_deadline_local": "2026-10-06T10:00:00",
  "application_deadline_time": "10:00 AM",
  "approved": true,
  "attachments": [
    {
      "description": "32027-00029 Procurement Viewing and Submission Instructions",
      "file_id": "33669081",
      "file_name": "Grants_159_1787864996265_32027-00029 SCSEP Procurement Viewing and Submission Instructions.pdf",
      "url": "https://www.txsmartbuy.gov/core/media/media.nl?id=33669081&c=852252&h=CWAYLFzdvl-Wo3iLvy9ghHzkv5GMQJeDwwd-YBkJThTl5qCs&_xt=.pdf"
    }
  ],
  "complete_posting_url": "https://twc-texas-gov.bonfirehub.com/portal/?tab=openOpportunities",
  "contact": {
    "email": "RFAGrants@twc.texas.gov",
    "name": "James Golsan",
    "phone": "(512) 936-4292"
  },
  "created": null,
  "currency": "USD",
  "deadline_notes": null,
  "description_html": "<p>The Texas Workforce Commission (TWC) is seeking applications for the Texas Senior Community Service Employment Program (SCSEP). SCSEP is a community servi...",
  "description_text": "The Texas Workforce Commission (TWC) is seeking applications for the Texas Senior Community Service Employment Program (SCSEP). SCSEP is a community service ...",
  "eligibility_activities": [
    "Non-profit Organization 501 (c)(3) - All"
  ],
  "estimated_grant_amount": 4139302,
  "estimated_grant_amount_text": "4139302.00",
  "expected_number_of_awards": 1,
  "grant_action_notice": null,
  "grant_action_notice_date": null,
  "grant_number": "320-32027-00029",
  "grant_program_office": "Grant Administration Department",
  "instrument_type": "Grant",
  "internal_id": "159",
  "keywords": "Nonprofits, Community Based, Senior, Employment, training, supportive services, SCSEP, Older Americans Act, Department of Labor",
  "last_modified": null,
  "matching_requirement": "F",
  "max_award": 4139302,
  "max_award_text": "4139302.00",
  "min_award": 1,
  "min_award_text": "1.00",
  "notes": [],
  "observed_at_ms": 1798442921452,
  "other_agreement_type": null,
  "post_date": "9/3/2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `grant_number` | The unique opportunity identifier assigned by the state, such as 320-32027-00029. |
| `status` | The current posting status of the grant, such as Expired or Open. |
| `estimated_grant_amount` | Total estimated funding amount allocated for the grant program in USD. |
| `min_award` | Minimum single award amount distributed under the grant in USD. |
| `max_award` | Maximum single award amount distributed under the grant in USD. |
| `application_deadline_local` | Application deadline represented as an ISO 8601 timestamp in the local time zone. |
| `eligibility_activities[]` | Specific organization types or classifications permitted to apply for the grant. |
| `attachments[].url` | Direct download URL for an attached application document or instruction file. |
| `contact.email` | Direct email address for the agency's designated grant point of contact. |
| `agency_address.line1` | Primary street address for the issuing agency office. |

### Notes

- Requests require either grant_number or url; you do not need to provide both.
- Use [txsmartbuy/search-grants](search-grants.md) to discover valid grant numbers across agencies.
- Deadlines are calculated in the time zone specified by the time_zone field (typically America/Chicago).
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/get-grant.json`](../../../catalog/models/txsmartbuy/get-grant.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/get-grant
