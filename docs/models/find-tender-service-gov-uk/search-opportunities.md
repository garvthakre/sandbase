# Find a Tender (UK) Search Opportunities API: pricing, parameters and code examples

`find-tender-service-gov-uk/search-opportunities` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fsearch-opportunities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Supplier opportunity screening by keyword, status, CPV, value range, authority type or SME/VCSE suitability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-opportunities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-opportunities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/search-opportunities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/search-opportunities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/search-opportunities", {});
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/search-opportunities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/search-opportunities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 20 cards. Pages after the first replay the search session page 1 minted (two requests).  |
| `sort` | string |  | Sort.  |
| `status` | array |  | Opportunity stages to include.  |
| `keyword` | string |  | Free-text keyword; the site matches titles and descriptions.  |
| `cpv_codes` | array |  | CPV codes (8 digits) as filters.cpv-codes.  |
| `value_max` | number |  | Value max.  |
| `value_min` | number |  | Minimum total value (GBP, including VAT).  |
| `suitability` | array |  | Suitability.  |
| `authority_name` | string |  | Filter on contracting authority name (substring, as the site's filter).  |
| `authority_type` | array |  | Authority type.  |

## Details

Searches current UK public procurement opportunities published on Find a Tender, including active tenders, planned pipelines, and preliminary market engagements. It accepts filters such as keywords, CPV codes, contracting authority, status, and value ranges, returning paginated summaries with 20 opportunity cards per page.

### Use cases

- Identify active public tenders matched to specific 8-digit CPV service codes.
- Monitor upcoming pipeline opportunities and market engagements within specific budget thresholds.
- Screen for government procurement notices flagged as suitable for SMEs or VCSEs.
- Filter public sector opportunities issued by specific local councils or central government authorities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/search-opportunities" \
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
| `status` | array<string> | No | Opportunity stages to include. |
| `suitability` | array<string> | No | Suitability. |
| `value_max` | number | No | Value max. |
| `value_min` | number | No | Minimum total value (GBP, including VAT). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "GB",
  "language": "en",
  "observed_at_ms": 1798437032940,
  "page": 1,
  "page_count": 827,
  "page_size": 20,
  "query": [],
  "results": [
    {
      "authority_name": "Maldon Town Council",
      "authority_type": "Regional and local public authority",
      "cpv_codes": [
        {
          "code": "77314000",
          "description": "Grounds maintenance services"
        }
      ],
      "cpv_more": null,
      "deadline": {
        "date": "2027-01-15",
        "label": "Submission deadline date",
        "text": "15 January 2027"
      },
      "delivery_location": "East of England",
      "description": null,
      "end_date": null,
      "id": "ocds-h6vhtk-07d11f",
      "kind": "opportunity_tender",
      "open_to_other_authorities": null,
      "other_details": [],
      "parent_title": null,
      "start_date": null,
      "status": "Active tender",
      "supplier": null,
      "tags": [
        "Active tender"
      ],
      "title": "Maldon Town Council - Grounds Maintenance and Floral Displays Contract 2027-2030",
      "url": "https://www.find-tender.service.gov.uk/procurement/ocds-h6vhtk-07d11f",
      "value": {
        "amount": 378000,
        "currency": "GBP",
        "text": "£378,000.00"
      }
    }
  ],
  "source_url": "https://www.find-tender.service.gov.uk/search/opportunities?page=1",
  "total_count": 16528
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique Open Contracting Data Standard identifier (OCID) for the procurement process. |
| `results[].title` | Title of the procurement opportunity. |
| `results[].status` | Current stage of the opportunity, such as Active tender. |
| `results[].authority_name` | Name of the contracting authority issuing the tender. |
| `results[].authority_type` | Classification of the contracting entity, such as Regional and local public authority. |
| `results[].delivery_location` | Geographical region or city where the contract will be delivered. |
| `results[].cpv_codes[].code` | Standard 8-digit Common Procurement Vocabulary (CPV) classification code. |
| `results[].deadline.date` | Submission deadline date formatted as YYYY-MM-DD. |
| `results[].value.amount` | Total estimated contract value as a numeric integer in the specified currency. |
| `results[].tags[]` | Descriptive labels indicating tender status and suitability criteria such as SME or VCSE flags. |

### Notes

- Pagination is 1-based via the `page` parameter, returning 20 records per page as indicated by `page_size`.
- Monetary filters `value_min` and `value_max` expect amounts in GBP including VAT.
- To retrieve the full details of an individual tender, pass the `results[].id` to [find-tender-service-gov-uk/get-procurement](get-procurement.md).
- Find relevant 8-digit codes for the `cpv_codes` parameter using [find-tender-service-gov-uk/suggest-cpv](suggest-cpv.md).
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/search-opportunities.json`](../../../catalog/models/find-tender-service-gov-uk/search-opportunities.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/search-opportunities
