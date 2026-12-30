# Find a Tender (UK) Search Contracts API: pricing, parameters and code examples

`find-tender-service-gov-uk/search-contracts` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fsearch-contracts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find who won what: competitor and incumbent research by keyword, authority, CPV or value.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-contracts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-contracts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/search-contracts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/search-contracts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/search-contracts", {});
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/search-contracts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/search-contracts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 20 cards. Pages after the first replay the search session page 1 minted (two requests).  |
| `sort` | string |  | Sort.  |
| `status` | array |  | Status.  |
| `keyword` | string |  | Free-text keyword; the site matches titles and descriptions.  |
| `cpv_codes` | array |  | CPV codes (8 digits) as filters.cpv-codes.  |
| `value_max` | number |  | Value max.  |
| `value_min` | number |  | Value min.  |
| `authority_name` | string |  | Filter on contracting authority name (substring, as the site's filter).  |
| `authority_type` | array |  | Authority type.  |

## Details

This endpoint searches awarded public contract details notices from the UK Find a Tender service. It accepts optional filters including free-text keywords, contracting authority names, authority types, CPV classification codes, contract value ranges, status, and pagination numbers. Responses return paginated summary cards detailing suppliers, values, end dates, delivery locations, and procurement identifiers.

### Use cases

- Identify which suppliers have won contracts within specific public authorities.
- Monitor competitor awards and market share across specific CPV product categories.
- Track upcoming contract expiration dates to prepare for rebidding opportunities.
- Extract historical contract values to benchmark pricing for future public tenders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/search-contracts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `authority_name` | string | No | Filter on contracting authority name (substring, as the site's filter). |
| `authority_type` | array<string> | No | Authority type. |
| `cpv_codes` | array<string> | No | CPV codes (8 digits) as filters.cpv-codes. |
| `keyword` | string | No | Free-text keyword; the site matches titles and descriptions. |
| `page` | number | No | 1-based page of 20 cards. Pages after the first replay the search session page 1 minted (two requests). |
| `sort` | string | No | Sort. |
| `status` | array<string> | No | Status. |
| `value_max` | number | No | Value max. |
| `value_min` | number | No | Value min. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "GB",
  "language": "en",
  "observed_at_ms": 1798437027674,
  "page": 1,
  "page_count": 2944,
  "page_size": 20,
  "query": [],
  "results": [
    {
      "authority_name": "British Council",
      "authority_type": "Regional and local public authority",
      "cpv_codes": [
        {
          "code": "79952000",
          "description": "Event services"
        }
      ],
      "cpv_more": null,
      "deadline": null,
      "delivery_location": "Not specified",
      "description": null,
      "end_date": {
        "date": "2027-02-26",
        "label": "End date",
        "text": "26 February 2027"
      },
      "id": "ocds-h6vhtk-07d3af-1",
      "kind": "contract_active",
      "open_to_other_authorities": null,
      "other_details": [],
      "parent_title": null,
      "start_date": null,
      "status": "Active",
      "supplier": "ASIATIC EXPERIENTIAL MARKETING Ltd",
      "tags": [
        "Active"
      ],
      "title": "Printing goodies items and event management for Practitioner's workshop and ELT networking event.",
      "url": "https://www.find-tender.service.gov.uk/contracts/ocds-h6vhtk-07d3af-1?returnUrl=%252Fsearch%252Fcontracts%253Fpage%253D1",
      "value": {
        "amount": null,
        "currency": null,
        "text": "8,044,578.00 BDT"
      }
    }
  ],
  "source_url": "https://www.find-tender.service.gov.uk/search/contracts?page=1",
  "total_count": 58873
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of contract records matching the search query across all pages. |
| `results[].id` | The unique contract record identifier containing the OCDS procurement prefix. |
| `results[].title` | The title of the awarded contract. |
| `results[].supplier` | The legal name of the awarded supplier or contractor. |
| `results[].authority_name` | The name of the public body or contracting authority that issued the contract. |
| `results[].end_date.date` | The scheduled expiration date of the contract in YYYY-MM-DD format. |
| `results[].value.amount` | The numeric contract award value, or null if currency parsing is unavailable. |
| `results[].value.currency` | The three-letter ISO currency code for the contract value, such as GBP. |
| `results[].cpv_codes[].code` | The 8-digit Common Procurement Vocabulary classification code assigned to the contract. |
| `results[].delivery_location` | The geographic region or territory where services or goods are delivered. |

### Notes

- Results are paginated with a fixed limit of 20 records per page; the `page` parameter uses 1-based indexing.
- The OCID portion of `results[].id` can be used to query full procurement records via [find-tender-service-gov-uk/get-procurement](get-procurement.md).
- CPV filters accept 8-digit code strings, which can be discovered using [find-tender-service-gov-uk/suggest-cpv](suggest-cpv.md).
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/search-contracts.json`](../../../catalog/models/find-tender-service-gov-uk/search-contracts.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/search-contracts
