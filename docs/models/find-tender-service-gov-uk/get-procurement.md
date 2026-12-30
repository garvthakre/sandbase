# Find a Tender (UK) Get Procurement API: pricing, parameters and code examples

`find-tender-service-gov-uk/get-procurement` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fget-procurement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an ocid from search_opportunities, list_notices or a pasted /procurement/ URL and want the current state and the notice history of the process.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fget-procurement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fget-procurement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/get-procurement", "ocid": "ocds-h6vhtk-07d3af"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/get-procurement', {'ocid': 'ocds-h6vhtk-07d3af'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/get-procurement", {
  "ocid": "ocds-h6vhtk-07d3af"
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/get-procurement", sandbase.Params{
		"ocid": "ocds-h6vhtk-07d3af",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/get-procurement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted procurement URL, https://www.find-tender.service.gov.uk/procurement/{ocid}.  |
| `ocid` | string |  | OCDS ocid, e.g. ocds-h6vhtk-06ca9d.  |

## Details

This API retrieves a complete Open Contracting Data Standard (OCDS) record for a single UK public procurement process. It returns the compiled release representing the current state of the procurement along with a historical list of all individual notices published under it. You can query the endpoint using either an OCDS identifier (`ocid`) or a Find a Tender procurement URL.

### Use cases

- Track the full lifecycle of a procurement from initial tender to contract awards and amendments.
- Retrieve current contract values, durations, and supplier details using an ocid discovered through search endpoints.
- Extract structured buyer and supplier party information, including addresses and contact details, for market analysis.
- Audit historical changes by inspecting the chronological summary of notices published under a tender.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/get-procurement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ocid": "ocds-h6vhtk-07d3af"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ocid` | string | No | OCDS ocid, e.g. ocds-h6vhtk-06ca9d. |
| `url` | string | No | Pasted procurement URL, https://www.find-tender.service.gov.uk/procurement/{ocid}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/122421-2026",
  "awards": [
    {
      "contract_period": null,
      "date": null,
      "description": null,
      "documents": [],
      "id": "1",
      "related_lots": [
        "1"
      ],
      "status": "active",
      "suppliers": [
        {
          "id": "GB-PPON-PGWD-5823-JXWQ",
          "name": "ASIATIC EXPERIENTIAL MARKETING Ltd"
        }
      ],
      "title": null,
      "value": null
    }
  ],
  "buyer": {
    "id": "GB-PPON-PHTN-1551-GCQH",
    "name": "British Council"
  },
  "compiled_release_id": "ocds-h6vhtk-07d3af-2026-12-28T03:49:15Z",
  "contracts": [
    {
      "above_threshold": false,
      "award_id": "1",
      "date_signed": "2026-12-04T00:00:00Z",
      "documents": [
        {
          "date_published": "2026-12-16T10:17:30Z",
          "description": "Contract details notice on Find a Tender",
          "document_type": "contractNotice",
          "format": "text/html",
          "id": "119014-2026",
          "notice_type": "UK7",
          "title": null,
          "url": "https://www.find-tender.service.gov.uk/Notice/119014-2026"
        }
      ],
      "id": "1",
      "period": {
        "duration_in_days": null,
        "end_date": "2027-02-26T23:59:59Z",
        "start_date": "2026-12-17T00:00:00Z"
      },
      "status": "active",
      "title": null,
      "value": {
        "amount": 4938010,
        "amount_gross": 8044578,
        "currency": "BDT"
      }
    }
  ],
  "country": "GB",
  "date": "2026-12-28T03:49:15Z",
  "description": null,
  "initiation_type": "tender",
  "language": "en",
  "notice_id": "122421-2026",
  "notice_url": "https://www.find-tender.service.gov.uk/Notice/122421-2026",
  "observed_at_ms": 1798442229199,
  "ocid": "ocds-h6vhtk-07d3af",
  "package": {
    "license": "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "ocds_version": "1.1",
    "published_date": "2026-12-28T03:49:16Z",
    "publisher": "Cabinet Office",
    "uri": "https://www.find-tender.service.gov.uk/api/1.0/ocdsRecordPackages/ocds-h6vhtk-07d3af"
  },
  "parties": [
    {
      "address": {
        "country_name": "United Kingdom",
        "locality": "London",
        "postal_code": "E20 1JQ",
        "region": "UKI41",
        "street_address": "1 Redman Place"
      },
      "classifications": [
        {
          "description": "Public authority - sub-central government",
          "id": "publicAuthoritySubCentralGovernment",
          "scheme": "UK_CA_TYPE"
        }
      ],
      "contact_point": {
        "email": "Siddhesh.Tijare@britishcouncil.org",
        "name": "Siddhesh  Tijare",
        "telephone": null,
        "url": null
      },
      "id": "GB-PPON-PHTN-1551-GCQH",
      "identifier": {
        "id": "PHTN-1551-GCQH",
        "legal_name": null,
        "scheme": "GB-PPON"
      },
      "name": "British Council",
      "roles": [
        "buyer"
      ],
      "website": "https://www.britishcouncil.org"
    }
  ],
  "procurement_url": "https://www.find-tender.service.gov.uk/procurement/ocds-h6vhtk-07d3af",
  "record_api_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsRecordPackages/ocds-h6vhtk-07d3af",
  "releases": [
    {
      "api_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/119014-2026",
      "buyer": {
        "id": "GB-PPON-PHTN-1551-GCQH",
        "name": "British Council"
      },
      "classification": null,
      "date": "2026-12-16T10:17:30Z",
      "lots_count": 1,
      "main_procurement_category": null,
      "notice_id": "119014-2026",
      "notice_url": "https://www.find-tender.service.gov.uk/Notice/119014-2026",
      "ocid": "ocds-h6vhtk-07d3af",
      "procurement_method": null,
      "procurement_url": "https://www.find-tender.service.gov.uk/procurement/ocds-h6vhtk-07d3af",
      "status": "complete",
      "suppliers": [
        {
          "id": "GB-PPON-PGWD-5823-JXWQ",
          "name": "ASIATIC EXPERIENTIAL MARKETING Ltd"
        }
      ],
      "tags": [
        "award"
      ],
      "tender_period_end": null,
      "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event.",
      "value": null
    }
  ],
  "tags": [
    "compiled"
  ],
  "tender": {
    "additional_classifications": [],
    "award_period": null,
    "classification": null,
    "contract_period": null,
    "description": "The detailed specification of Printing goodies items and event management for Practitioner's \nworkshop and ELT networking event. Is provided below. \nUnder th...",
    "documents": [],
    "enquiry_period": null,
    "id": "ocds-h6vhtk-07d3af",
    "items": [],
    "legal_basis": {
      "id": "2023/54",
      "scheme": "UKPGA"
    },
    "lots": [
      {
        "contract_period": null,
        "description": null,
        "has_options": null,
        "has_renewal": null,
        "id": "1",
        "status": "complete",
        "suitability": null,
        "title": null,
        "value": null
      }
    ],
    "main_procurement_category": null,
    "procurement_method": null,
    "procurement_method_details": "Below threshold - unknown",
    "status": "complete",
    "submission_method": [],
    "submission_method_details": null,
    "submission_url": null,
    "suitability": null,
    "tender_period": null,
    "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event.",
    "value": null
  },
  "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ocid` | The globally unique Open Contracting Data Standard identifier for the procurement process. |
| `compiled_release_id` | The unique identifier of the compiled release, containing the ocid and the timestamp of the latest update. |
| `buyer` | The legal name and public procurement organization identifier of the buying authority. |
| `awards[]` | An array of awarded suppliers, their lot mappings, and award statuses. |
| `contracts[].value` | The gross monetary value and ISO currency code for an active or signed contract. |
| `contracts[].period` | The start and end dates of the contract execution period in ISO 8601 UTC format. |
| `parties[]` | Details about organizations involved in the procurement, including addresses, roles, contact points, and classification schemes. |
| `releases[]` | Historical record of every notice published under this ocid, including notice IDs, publication dates, and OCDS release tags. |
| `tender` | Current tender specifications, procurement methods, legal basis, and individual lot definitions. |

### Notes

- You can look up a procurement by providing either the `ocid` string or the full `url` path (e.g., `https://www.find-tender.service.gov.uk/procurement/{ocid}`).
- Identifiers can be found using [find-tender-service-gov-uk/search-opportunities](search-opportunities.md) or [find-tender-service-gov-uk/list-notices](list-notices.md).
- To inspect a single notice in isolation rather than the compiled multi-notice record, query [find-tender-service-gov-uk/get-notice](get-notice.md) using the `notice_id` from the `releases[]` list.
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/get-procurement.json`](../../../catalog/models/find-tender-service-gov-uk/get-procurement.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/get-procurement
