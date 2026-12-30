# Contracts Finder (UK) Get Notice API: pricing, parameters and code examples

`contractsfinder-service-gov-uk/get-notice` · data API · Contracts Finder (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/contracts-finder-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=contractsfinder-service-gov-uk%2Fget-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get UK procurement notice details, award values, buyer contacts, and document links using a notice ID, OCID, or Contracts Finder URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=contractsfinder-service-gov-uk%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "contractsfinder-service-gov-uk/get-notice", "notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('contractsfinder-service-gov-uk/get-notice', {'notice_id': 'd31a962c-38c5-4a90-bf3c-7c045a2f5c6c'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("contractsfinder-service-gov-uk/get-notice", {
  "notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c"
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
	result, err := c.Run(ctx, "contractsfinder-service-gov-uk/get-notice", sandbase.Params{
		"notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/contractsfinder-service-gov-uk/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A Contracts Finder notice URL, `https://www.contractsfinder.service.gov.uk/Notice/<guid>`.  |
| `ocid` | string |  | Open Contracting id of a Contracts Finder procurement. Pattern: ^\s*ocds-b5fd17-[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}\s*$.  |
| `notice_id` | string |  | Contracts Finder notice GUID. Pattern: ^\s*[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}\s*$.  |

## Details

This API retrieves normalised public procurement notice details and full procurement histories from the UK Contracts Finder service. It accepts either a notice GUID, a full Contracts Finder notice URL, or an Open Contracting Data Standard identifier (OCID). Depending on the identifier provided, it returns either the latest notice release or compiled procurement records with associated awards, buyers, and document links.

### Use cases

- Retrieve contract award values and winning supplier details following an open procurement process.
- Verify buyer contact points and public organisation addresses for a specific tender opportunity.
- Download procurement specification files and contract attachments directly via returned document URLs.
- Determine whether a tender was flagged as suitable for small and medium-sized enterprises (SMEs) or VCSE organisations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/contractsfinder-service-gov-uk/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `notice_id` | string | No | Contracts Finder notice GUID. Pattern: ^\s*[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}\s*$. |
| `ocid` | string | No | Open Contracting id of a Contracts Finder procurement. Pattern: ^\s*ocds-b5fd17-[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}\s*$. |
| `url` | string | No | A Contracts Finder notice URL, `https://www.contractsfinder.service.gov.uk/Notice/<guid>`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "licence": "Open Government Licence v3.0",
    "licence_url": "https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
    "text": "Contains public sector information licensed under the Open Government Licence v3.0. Source: Contracts Finder (https://www.contractsfinder.service.gov.uk)"
  },
  "license": "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/",
  "lookup": {
    "by": "notice_id",
    "value": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c"
  },
  "notice": {
    "additional_classifications": [],
    "awards": [
      {
        "contract_end": "2023-03-31T23:59:59+01:00",
        "contract_start": "2023-02-01T00:00:00Z",
        "date": "2023-02-22T00:00:00Z",
        "description": null,
        "id": "ocds-b5fd17-e5836043-ff75-4b68-b6b8-5461d30c0d60-1",
        "published_at": "2023-03-01T21:29:25Z",
        "status": "active",
        "suppliers": [
          {
            "address": "Appletree Cottage, Mickley, Ripon HG4 3JE",
            "id": "GB-CFS-237276",
            "identifier": null,
            "name": "Live Well with Pain - Pain Toolkit Ltd",
            "scale": null,
            "vcse": null
          }
        ],
        "value": {
          "amount": 20015,
          "currency": "GBP"
        }
      }
    ],
    "buyer": {
      "address": {
        "country": "United Kingdom",
        "locality": "Leeds",
        "postal_code": "LS1 4PL",
        "region": null,
        "street": "Blenheim House , Duncombe Street"
      },
      "contact": {
        "email": "commercial@hee.nhs.uk",
        "name": "Commercial Team",
        "telephone": null,
        "url": null
      },
      "id": "GB-CFS-214475",
      "name": "Health Education England",
      "url": null
    },
    "classification": {
      "code": "80000000",
      "description": "Education and training services",
      "scheme": "CPV"
    },
    "contract_end": "2023-03-31T23:59:59+01:00",
    "contract_start": "2023-02-01T00:00:00Z",
    "deadline": "2023-01-30T12:00:00Z",
    "delivery_locations": [
      {
        "country": null,
        "postal_code": "LS1 4PL",
        "region": null
      }
    ],
    "description": "We are launching an innovation fund that will support local education projects demonstrating innovative approaches to upskilling workforces to improve popula...",
    "documents": [
      {
        "description": "Awarded contract notice on Contracts Finder",
        "format": "text/html",
        "id": "1",
        "published_at": "2023-03-01T21:29:25Z",
        "section": "award",
        "title": null,
        "type": "awardNotice",
        "url": "https://www.contractsfinder.service.gov.uk/Notice/d31a962c-38c5-4a90-bf3c-7c045a2f5c6c"
      }
    ],
    "main_category": "services",
    "min_value": null,
    "notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c",
    "notice_url": "https://www.contractsfinder.service.gov.uk/Notice/d31a962c-38c5-4a90-bf3c-7c045a2f5c6c",
    "ocid": "ocds-b5fd17-e5836043-ff75-4b68-b6b8-5461d30c0d60",
    "procurement_method": "open",
    "procurement_method_details": "Open procedure (below threshold)",
    "published_at": null,
    "reference": "CF-1376000D0O000000rwimUAA",
    "release_date": "2023-03-01T21:29:25Z",
    "release_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c-620219",
    "status": "complete",
    "suitable_for_sme": false,
    "suitable_for_vcse": false,
    "tags": [
      "award"
    ],
    "title": "LONG TERM CONDITIONS & PREVENTION - Live Well with Pain - Pain Toolkit Ltd",
    "value": {
      "amount": 20015,
      "currency": "GBP"
    }
  },
  "observed_at_ms": 1798442654237,
  "package_published_at": "2023-03-01T21:29:25Z",
  "releases": [
    {
      "date": "2023-03-01T21:29:25Z",
      "notice_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c",
      "release_id": "d31a962c-38c5-4a90-bf3c-7c045a2f5c6c-620219",
      "tags": [
        "award"
      ]
    }
  ],
  "source_url": "https://www.contractsfinder.service.gov.uk/Published/Notice/releases/d31a962c-38c5-4a90-bf3c-7c045a2f5c6c.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `notice.title` | The title of the procurement notice or awarded contract. |
| `notice.value.amount` | The total estimated or awarded monetary value represented as a numeric figure. |
| `notice.value.currency` | The three-letter ISO currency code for the procurement value, such as GBP. |
| `notice.buyer.name` | The legal name of the contracting public body or purchasing authority. |
| `notice.deadline` | The ISO 8601 timestamp representing the final submission deadline for responses. |
| `notice.awards[].suppliers[].name` | The name of the vendor or supplier awarded the contract. |
| `notice.documents[].url` | The direct web URL to view the notice or download contract-related attachment files. |
| `releases[].release_id` | The specific identifier for each tender or award release associated with the procurement. |

### Notes

- Identifiers must be passed as `notice_id` (a standard UUID string), `url` (the full Contracts Finder notice link), or `ocid` (prefixed with `ocds-b5fd17-`).
- Procurements published after March 2026 return 404 responses when queried by `ocid`; look these records up using `notice_id` or `url` instead.
- Notice identifiers can be discovered via [contractsfinder-service-gov-uk/search-notices](search-notices.md) or [contractsfinder-service-gov-uk/notices-by-date](notices-by-date.md).
- Data comes from Contracts Finder (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/contractsfinder-service-gov-uk/get-notice.json`](../../../catalog/models/contractsfinder-service-gov-uk/get-notice.json) · Store page: https://www.sandbase.ai/model/contractsfinder-service-gov-uk/get-notice
