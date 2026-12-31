# Missouri Secretary of State Entity Details API: pricing, parameters and code examples

`bsd-sos-mo/get-entity` · data API · Missouri Secretary of State · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/missouri-secretary-of-state.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bsd-sos-mo%2Fget-entity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a business_entity_id from search_entities or get_registered_agent and need the full registration record, filing history or document links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fget-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bsd-sos-mo%2Fget-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bsd-sos-mo/get-entity", "business_entity_id": "2945014"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bsd-sos-mo/get-entity', {'business_entity_id': '2945014'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bsd-sos-mo/get-entity", {
  "business_entity_id": "2945014"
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
	result, err := c.Run(ctx, "bsd-sos-mo/get-entity", sandbase.Params{
		"business_entity_id": "2945014",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bsd-sos-mo/get-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filings_page` | number |  | 1-based page of the filed documents grid (10 rows per page, newest first). The general information and address grids are the same on every page.  |
| `business_entity_id` | string | yes | The registry's internal entity id (digits), or a pasted BusinessEntityDetail.aspx URL carrying ID=.  |

## Details

This API retrieves complete registration details, office addresses, officer rosters, and filing histories for a specific business entity registered with the Missouri Secretary of State. It requires an internal entity ID or detail page URL, with an optional parameter to paginate through filed documents. You can obtain the required entity ID from search or registered agent lookup endpoints.

### Use cases

- Verify the current standing, legal name, and formation date of a Missouri entity.
- Retrieve public document download URLs for past corporate filings, amendments, and dissolutions.
- Look up the assigned registered agent name, address, and agent ID for service of process.
- Extract historical principal office addresses and associated officer or owner records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bsd-sos-mo/get-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_entity_id": "2945014"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_entity_id` | string | Yes | The registry's internal entity id (digits), or a pasted BusinessEntityDetail.aspx URL carrying ID=. |
| `filings_page` | number | No | 1-based page of the filed documents grid (10 rows per page, newest first). The general information and address grids are the same on every page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_entity_id": "2945014",
  "charter_number": "LC1041362",
  "contacts": [],
  "date_formed": "3/8/2010",
  "date_formed_iso": "2010-03-08",
  "domesticity": "Domestic",
  "duration": "Perpetual",
  "entity_type": "Limited Liability Company",
  "filings": [
    {
      "date_filed": "09/16/2010",
      "date_filed_iso": "2010-09-16",
      "document_id": "8186567",
      "document_url": "https://bsd.sos.mo.gov/Common/CorrespondenceItemViewHandler.ashx?IsTIFF=true&filedDocumentid=8186567&version=2",
      "document_version": 2,
      "effective_date": "09/16/2010",
      "effective_date_iso": "2010-09-16",
      "filing_id": "7986914",
      "name": "Articles of Termination",
      "type": "Voluntary Dissolutions,Cancellation"
    }
  ],
  "filings_as_of": "12/28/2026 9:56 AM",
  "filings_page": 1,
  "filings_page_count": 1,
  "filings_total": null,
  "home_state": "MO",
  "name": "A-B PP Holdings for Canton, LLC",
  "names": [
    "A-B PP Holdings for Canton, LLC"
  ],
  "observed_at_ms": 1798473406967,
  "officers": [],
  "other_fields": {},
  "owners": [],
  "principal_office_addresses": [
    {
      "address_id": "4086691",
      "address_lines": [
        "221 Bolivar Street, Suite 101"
      ],
      "since": "3/8/2010",
      "since_iso": "2010-03-08",
      "to": null,
      "to_iso": null,
      "type": "Reg. Office"
    }
  ],
  "registered_agent": {
    "address_lines": [
      "221 Bolivar Street, Suite 101"
    ],
    "name": "BCRA CO.",
    "reg_agent_id": "8740334"
  },
  "source_url": "https://bsd.sos.mo.gov/BusinessEntity/BusinessEntityDetail.aspx?page=beSearch&ID=2945014",
  "status": "Term/Cancel",
  "stock": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `business_entity_id` | The internal numeric identifier assigned to the entity by the Missouri registry. |
| `charter_number` | The state charter or file number assigned to the entity, such as LC1041362. |
| `date_formed_iso` | The date the entity was formed or registered, formatted as YYYY-MM-DD. |
| `status` | The current registration status of the entity, such as 'Term/Cancel' or active. |
| `registered_agent.name` | The legal name of the entity's designated registered agent. |
| `principal_office_addresses[].address_lines` | Street address and city/state/ZIP lines for a recorded principal or registered office. |
| `filings[].document_url` | The direct public URL to download the filing's TIFF or PDF document image. |
| `filings[].filing_id` | The unique internal identifier for the specific document filing event. |
| `filings_page` | The current 1-based page number returned for the entity's filing history grid. |

### Notes

- Accepts either a raw numeric entity ID or a full registry URL containing the ID parameter, obtainable from [bsd-sos-mo/search-entities](search-entities.md) or [bsd-sos-mo/get-registered-agent](get-registered-agent.md).
- Filings are paginated at 10 rows per page in reverse chronological order; pass `filings_page` to retrieve older records without altering the entity details.
- The API returns a `not_found` error if the provided identifier does not map to an existing entity details record.
- Data comes from Missouri Secretary of State and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bsd-sos-mo/get-entity.json`](../../../catalog/models/bsd-sos-mo/get-entity.json) · Store page: https://www.sandbase.ai/model/bsd-sos-mo/get-entity
