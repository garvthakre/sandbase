# Find a Tender (UK) Search Commercial Tools API: pricing, parameters and code examples

`find-tender-service-gov-uk/search-commercial-tools` · data API · Find a Tender (UK) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/find-a-tender-uk.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=find-tender-service-gov-uk%2Fsearch-commercial-tools#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find frameworks or dynamic markets to join, by keyword, tool type, status or whether other authorities may use them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-commercial-tools#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=find-tender-service-gov-uk%2Fsearch-commercial-tools#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "find-tender-service-gov-uk/search-commercial-tools"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('find-tender-service-gov-uk/search-commercial-tools', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("find-tender-service-gov-uk/search-commercial-tools", {});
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
	result, err := c.Run(ctx, "find-tender-service-gov-uk/search-commercial-tools", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/find-tender-service-gov-uk/search-commercial-tools` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 20 cards. Pages after the first replay the search session page 1 minted (two requests).  |
| `sort` | string |  | Sort.  |
| `status` | array |  | Status.  |
| `keyword` | string |  | Free-text keyword; the site matches titles and descriptions.  |
| `cpv_codes` | array |  | CPV codes (8 digits) as filters.cpv-codes.  |
| `authority_name` | string |  | Filter on contracting authority name (substring, as the site's filter).  |
| `commercial_tool_type` | array |  | Commercial tool type.  |
| `open_to_other_authorities` | string |  | Open to other authorities.  |

## Details

This API searches UK public sector commercial tools, including frameworks and dynamic purchasing systems, published on Find a Tender. It returns lot-level summaries containing contracting authority details, CPV classifications, active dates, and access restrictions. All query parameters are optional, allowing broad lookups or targeted filtering by keyword, authority name, CPV code, tool type, or operational status.

### Use cases

- Identify active or upcoming frameworks that suppliers can bid to join within a specific industry.
- Find commercial tools and dynamic markets that other contracting authorities are permitted to use for procurement.
- Track the expiration dates and renewal cycles of existing framework agreements across UK authorities.
- Monitor specific contracting authorities to see which commercial vehicles and lots they manage.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/find-tender-service-gov-uk/search-commercial-tools" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `authority_name` | string | No | Filter on contracting authority name (substring, as the site's filter). |
| `commercial_tool_type` | array<string> | No | Commercial tool type. |
| `cpv_codes` | array<string> | No | CPV codes (8 digits) as filters.cpv-codes. |
| `keyword` | string | No | Free-text keyword; the site matches titles and descriptions. |
| `open_to_other_authorities` | string | No | Open to other authorities. |
| `page` | number | No | 1-based page of 20 cards. Pages after the first replay the search session page 1 minted (two requests). |
| `sort` | string | No | Sort. |
| `status` | array<string> | No | Status. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "GB",
  "language": "en",
  "observed_at_ms": 1798437024998,
  "page": 1,
  "page_count": 888,
  "page_size": 20,
  "query": [],
  "results": [
    {
      "authority_name": "Leicestershire County Council, trading as ESPO",
      "authority_type": null,
      "cpv_codes": [
        {
          "code": "15000000",
          "description": "Food, beverages, tobacco and related products"
        }
      ],
      "cpv_more": null,
      "deadline": null,
      "delivery_location": null,
      "description": "This lot encompasses a comprehensive selection of everyday ambient and chilled groceries, including fresh fruit and vegetables. Products include but are not ...",
      "end_date": {
        "date": "2027-07-31",
        "label": "End date",
        "text": "31 July 2027"
      },
      "id": "ocds-h6vhtk-04a5e6",
      "kind": "commercial_active",
      "open_to_other_authorities": "Yes",
      "other_details": [],
      "parent_title": null,
      "start_date": {
        "date": "2025-08-01",
        "label": "Start date",
        "text": "1 August 2025"
      },
      "status": "Active",
      "supplier": null,
      "tags": [
        "Active"
      ],
      "title": "01 Ambient, Chilled and Fresh Foods",
      "url": "https://www.find-tender.service.gov.uk/commercial-tools/fb40cedc-384a-4645-b124-4291789f520c?ReturnUrl=%2Fsearch%2Fcommercial-tools%3Fpage%3D1&LotId=01%20Amb...",
      "value": null
    }
  ],
  "source_url": "https://www.find-tender.service.gov.uk/search/commercial-tools?page=1",
  "total_count": 17741
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique Open Contracting Data Standard (OCDS) identifier for the commercial tool or lot. |
| `results[].title` | Title of the commercial tool or specific lot. |
| `results[].authority_name` | Name of the public contracting authority that established the tool. |
| `results[].status` | Current operational state of the commercial tool, such as Active. |
| `results[].open_to_other_authorities` | Flag indicating whether other public bodies are eligible to use the agreement, typically 'Yes' or 'No'. |
| `results[].start_date.date` | Agreement start date formatted as YYYY-MM-DD. |
| `results[].end_date.date` | Agreement end date formatted as YYYY-MM-DD. |
| `results[].cpv_codes[].code` | Eight-digit Common Procurement Vocabulary (CPV) numeric classification code. |
| `results[].tags[]` | Labels classifying the status and legal structure of the tool, such as 'Framework (PCR2015)'. |
| `total_count` | Total number of matching commercial tool lots across all pages for the submitted query. |

### Notes

- Results are paginated at 20 lots per page; the `page` parameter uses 1-based indexing.
- CPV codes must be submitted as 8-digit numeric strings. You can look up valid classifications using [find-tender-service-gov-uk/suggest-cpv](suggest-cpv.md).
- To view full underlying notice documents referenced by these commercial vehicles, query [find-tender-service-gov-uk/get-notice](get-notice.md).
- Data comes from Find a Tender (UK) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/find-tender-service-gov-uk/search-commercial-tools.json`](../../../catalog/models/find-tender-service-gov-uk/search-commercial-tools.json) · Store page: https://www.sandbase.ai/model/find-tender-service-gov-uk/search-commercial-tools
