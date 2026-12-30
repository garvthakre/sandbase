# Tenders WA (tenders.wa.gov.au) Get Tender API: pricing, parameters and code examples

`tenders-wa-gov-au/get-tender` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Fget-tender#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_tenders or search_tenders, to read one notice in full: closing time, briefing requirement, documents, description.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fget-tender#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fget-tender#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/get-tender", "tender_id": "69911"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/get-tender', {'tender_id': '69911'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/get-tender", {
  "tender_id": "69911"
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/get-tender", sandbase.Params{
		"tender_id": "69911",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/get-tender` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tender_id` | string | yes | Numeric tender id (e.g. 70279) or a pasted tender-details.action URL carrying id=.  |

## Details

Retrieves the complete public notice for a single Western Australia government tender using its numeric ID or details URL. Returned data includes tender specifications, closing dates, issuing agency details, UNSPSC categories, and awarded contract identifiers when applicable. Contact officer names, phone numbers, and emails are omitted, returning only contact roles.

### Use cases

- Retrieve the full description and document requirements for a tender discovered via search.
- Check whether an awarded contract has been issued and obtain its associated contract ID.
- Verify mandatory briefing details and site visit instructions prior to submitting a bid.
- Track tender status transitions and updates to closing dates for active procurement notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/get-tender" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tender_id": "69911"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tender_id` | string | Yes | Numeric tender id (e.g. 70279) or a pasted tender-details.action URL carrying id=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "awarded_contract_id": "142413",
  "awarded_contract_url": "https://www.tenders.wa.gov.au/watenders/contract/view.action?id=142413",
  "briefing": null,
  "closes_at": null,
  "closes_text": null,
  "contact_roles": [
    "Enquiries"
  ],
  "date_awarded": "2026-09-14",
  "description": "The Customer is seeking offers for the provision of supply and delivery of One (1) new 6 tonne excavator as described in this Request. The provision is for o...",
  "documents": [
    {
      "availability": "Available by Download",
      "date": "2026-07-27",
      "date_text": "(Ver 1 - 27 Jul, 2026)",
      "file_type": "Microsoft Word Open XML Document",
      "name": "SRT2026023 RFQ Excavator Final.docx",
      "version": 1
    }
  ],
  "extra_fields": [],
  "issued_by": "South Regional TAFE",
  "observed_at_ms": 1798441916307,
  "regions": [
    "Great Southern"
  ],
  "request_type": "Tender",
  "status": "Awarded",
  "tender_id": "69911",
  "tender_number": "SRT2026023",
  "title": "Supply and Delivery of One (1) x New or Second-Hand Excavator for South Regional TAFE, Albany Campus (mobile classroom)",
  "unspsc": [
    {
      "name": "Track excavators",
      "percent": 100
    }
  ],
  "url": "https://www.tenders.wa.gov.au/watenders/tender/display/tender-details.action?id=69911&action=display-tender-details"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tender_id` | Unique numeric identifier for the tender notice as a string. |
| `tender_number` | Agency-assigned procurement reference code or request number. |
| `status` | Current publication status of the tender, such as 'Current' or 'Awarded'. |
| `awarded_contract_id` | Identifier of the resulting contract if the tender has been awarded, otherwise null. |
| `documents[]` | List of specification and tender files attached to the notice. |
| `documents[].name` | Filename of the tender document. |
| `unspsc[]` | Array of assigned UNSPSC commodity classifications and their percentage allocations. |
| `date_awarded` | Date the tender contract was officially awarded, formatted as YYYY-MM-DD. |
| `contact_roles[]` | Roles of the designated contact officers without personal names, phone numbers, or emails. |

### Notes

- Accepts either a numeric ID string (e.g., '69911') or a full `tender-details.action` URL containing an `id=` parameter.
- If the provided ID does not exist on Tenders WA, the endpoint returns a not-found status.
- Specification files listed in `documents` indicate file metadata only; downloading the underlying files requires an authenticated supplier login on the source website.
- To discover tender IDs to query with this endpoint, use [tenders-wa-gov-au/list-tenders](list-tenders.md) or [tenders-wa-gov-au/search-tenders](search-tenders.md).
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/get-tender.json`](../../../catalog/models/tenders-wa-gov-au/get-tender.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/get-tender
