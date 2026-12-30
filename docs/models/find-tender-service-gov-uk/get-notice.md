# Find a Tender (UK) Get Notice API: pricing, parameters and code examples

`find-tender-service-gov-uk/get-notice` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fget-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a notice id (nnnnnn-yyyy, or the printed '2026/S 000-090240' form) or a pasted /Notice/ URL and need the structured notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/get-notice", "notice_id": "122421-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/get-notice', {'notice_id': '122421-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/get-notice", {
  "notice_id": "122421-2026"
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/get-notice", sandbase.Params{
		"notice_id": "122421-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted notice URL, https://www.find-tender.service.gov.uk/Notice/{notice_id}.  |
| `notice_id` | string |  | Notice id, e.g. 090240-2026 (also accepted: 2026/S 000-090240).  |

## Details

This API retrieves a single public procurement notice from the UK Find a Tender service as a structured Open Contracting Data Standard (OCDS) release. It returns details on the tender, participating parties, awards, and contract modifications, alongside the raw release package. Requests require either a valid notice identifier or a direct notice URL.

### Use cases

- Extract buyer contact information and organization identifiers for a specific procurement event.
- Monitor contract amendments and value revisions published in UK public tenders.
- Verify the legal basis and classification of an individual public sector tender.
- Ingest standardized OCDS JSON releases into procurement analytics pipelines using pasted web portal links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"notice_id": "122421-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `notice_id` | string | No | Notice id, e.g. 090240-2026 (also accepted: 2026/S 000-090240). |
| `url` | string | No | Pasted notice URL, https://www.find-tender.service.gov.uk/Notice/{notice_id}. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/122421-2026",
  "awards": [],
  "buyer": {
    "id": "GB-PPON-PHTN-1551-GCQH",
    "name": "British Council"
  },
  "contracts": [
    {
      "above_threshold": false,
      "award_id": "1",
      "date_signed": null,
      "documents": [
        {
          "date_published": "2026-12-28T03:49:15Z",
          "description": "Contract change notice on Find a Tender",
          "document_type": "contractNotice",
          "format": "text/html",
          "id": "122421-2026",
          "notice_type": "UK10",
          "title": null,
          "url": "https://www.find-tender.service.gov.uk/Notice/122421-2026"
        }
      ],
      "id": "1",
      "period": {
        "duration_in_days": null,
        "end_date": null,
        "start_date": "2026-12-17T00:00:00Z"
      },
      "status": null,
      "title": null,
      "value": {
        "amount": null,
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
  "observed_at_ms": 1798442223265,
  "ocid": "ocds-h6vhtk-07d3af",
  "package": {
    "license": "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "ocds_version": "1.1",
    "published_date": "2026-12-28T03:49:15Z",
    "publisher": "Cabinet Office",
    "uri": "https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages/122421-2026?limit=100&updatedTo=2026-12-28T07:17:02"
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
  "release": {
    "buyer": {
      "id": "GB-PPON-PHTN-1551-GCQH",
      "name": "British Council"
    },
    "contracts": [
      {
        "aboveThreshold": false,
        "amendments": [
          {
            "date": "2026-12-17T00:00:00Z",
            "id": "122421-2026"
          }
        ],
        "awardID": "1",
        "documents": [
          {
            "datePublished": "2026-12-28T03:49:15Z",
            "description": "Contract change notice on Find a Tender",
            "documentType": "contractNotice",
            "format": "text/html",
            "id": "122421-2026",
            "noticeType": "UK10",
            "url": "https://www.find-tender.service.gov.uk/Notice/122421-2026"
          }
        ],
        "id": "1",
        "period": {
          "startDate": "2026-12-17T00:00:00Z"
        },
        "value": {
          "amountGross": 8044578,
          "currency": "BDT"
        }
      }
    ],
    "date": "2026-12-28T03:49:15Z",
    "id": "122421-2026",
    "initiationType": "tender",
    "language": "en",
    "ocid": "ocds-h6vhtk-07d3af",
    "parties": [
      {
        "address": {
          "country": "GB",
          "countryName": "United Kingdom",
          "locality": "London",
          "postalCode": "E20 1JQ",
          "region": "UKI41",
          "streetAddress": "1 Redman Place"
        },
        "contactPoint": {
          "email": "Siddhesh.Tijare@britishcouncil.org",
          "name": "Siddhesh  Tijare"
        },
        "details": {
          "classifications": [
            {
              "description": "Public authority - sub-central government",
              "id": "publicAuthoritySubCentralGovernment",
              "scheme": "UK_CA_TYPE"
            }
          ],
          "url": "https://www.britishcouncil.org"
        },
        "id": "GB-PPON-PHTN-1551-GCQH",
        "identifier": {
          "id": "PHTN-1551-GCQH",
          "scheme": "GB-PPON"
        },
        "name": "British Council",
        "roles": [
          "buyer"
        ]
      }
    ],
    "tag": [
      "contractAmendment"
    ],
    "tender": {
      "id": "ocds-h6vhtk-07d3af",
      "legalBasis": {
        "id": "2023/54",
        "scheme": "UKPGA",
        "uri": "https://www.legislation.gov.uk/ukpga/2023/54/contents"
      },
      "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event."
    }
  },
  "tags": [
    "contractAmendment"
  ],
  "tender": {
    "additional_classifications": [],
    "award_period": null,
    "classification": null,
    "contract_period": null,
    "description": null,
    "documents": [],
    "enquiry_period": null,
    "id": "ocds-h6vhtk-07d3af",
    "items": [],
    "legal_basis": {
      "id": "2023/54",
      "scheme": "UKPGA"
    },
    "lots": [],
    "main_procurement_category": null,
    "procurement_method": null,
    "procurement_method_details": null,
    "status": null,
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
| `notice_id` | The unique identifier of the notice in standard format, such as '122421-2026'. |
| `ocid` | The Open Contracting Identification prefix shared across all notices for the same procurement. |
| `buyer.name` | The legal name of the contracting authority publishing the notice. |
| `parties[].contact_point.email` | The primary email address for the designated contact person at an involved party. |
| `contracts[].value.amount_gross` | The gross value of the contract expressed as a numeric amount in the stated currency. |
| `contracts[].value.currency` | The three-letter ISO currency code for the contract value, such as BDT or GBP. |
| `tender.title` | The public title describing the scope of the tender or procurement opportunity. |
| `tender.legal_basis.id` | The statutory instrument or legislation reference governing the procurement procedure. |
| `tags[]` | OCDS status tags identifying the notice action, such as 'contractAmendment'. |
| `date` | The ISO 8601 UTC timestamp when the notice release was published. |

### Notes

- The `notice_id` parameter accepts both hyphenated formats ('122421-2026') and official publication codes ('2026/S 000-090240').
- Alternatively, pass a complete web URL in the `url` parameter matching `https://www.find-tender.service.gov.uk/Notice/{notice_id}`.
- To retrieve the entire history and every related notice for a procurement rather than an individual notice, use [find-tender-service-gov-uk/get-procurement](get-procurement.md).
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/get-notice.json`](../../../catalog/models/find-tender-service-gov-uk/get-notice.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/get-notice
