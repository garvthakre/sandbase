# CFPB Consumer Complaints & Newsroom Search Complaints API: pricing, parameters and code examples

`consumerfinance/search-complaints` · data API · CFPB Consumer Complaints & Newsroom · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cfpb-consumer-complaints-newsroom.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=consumerfinance%2Fsearch-complaints#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching US consumer financial complaints filed with the CFPB against banks, lenders, mortgage servicers, or credit bureaus.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Fsearch-complaints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Fsearch-complaints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "consumerfinance/search-complaints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('consumerfinance/search-complaints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("consumerfinance/search-complaints", {});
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
	result, err := c.Run(ctx, "consumerfinance/search-complaints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/consumerfinance/search-complaints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort order (defaults to created_date_desc).  |
| `limit` | number |  | Maximum complaints per page (default 20, max 100).  |
| `query` | string |  | Full-text search query (search_term).  |
| `state` | string |  | Two-letter US state code filter (e.g. CA, NY).  |
| `offset` | number |  | Zero-based result offset (frm parameter).  |
| `company` | string |  | Exact company name filter.  |
| `product` | string |  | Financial product category filter (e.g. Mortgage, Credit reporting).  |
| `continuation` | string |  | Opaque continuation cursor returned by the previous page.  |
| `has_narrative` | boolean |  | When true, return only complaints with public consumer narratives.  |
| `date_received_max` | string |  | Maximum date received in YYYY-MM-DD format.  |
| `date_received_min` | string |  | Minimum date received in YYYY-MM-DD format.  |

## Details

This API queries the CFPB Consumer Complaint Database and returns matching complaint records alongside match counts. It accepts optional filters including text queries, company names, product categories, two-letter state codes, date ranges, and a flag for public narratives.

### Use cases

- Track complaint volume and issue trends filed against a specific bank, lender, or credit bureau.
- Analyze common consumer disputes within a product category like credit reporting or mortgages across different states.
- Filter for complaints containing published consumer narratives to inspect firsthand accounts of financial servicing issues.
- Monitor newly submitted complaints within a specific date window to detect emerging regulatory risks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/consumerfinance/search-complaints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | Exact company name filter. |
| `continuation` | string | No | Opaque continuation cursor returned by the previous page. |
| `date_received_max` | string | No | Maximum date received in YYYY-MM-DD format. |
| `date_received_min` | string | No | Minimum date received in YYYY-MM-DD format. |
| `has_narrative` | boolean | No | When true, return only complaints with public consumer narratives. |
| `limit` | number | No | Maximum complaints per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (frm parameter). |
| `product` | string | No | Financial product category filter (e.g. Mortgage, Credit reporting). |
| `query` | string | No | Full-text search query (search_term). |
| `sort` | string | No | Sort order (defaults to created_date_desc). |
| `state` | string | No | Two-letter US state code filter (e.g. CA, NY). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company": "TRANSUNION INTERMEDIATE HOLDINGS, INC.",
      "company_public_response": null,
      "company_response": "In progress",
      "complaint_id": "36648962",
      "date_received": "2026-12-28T04:59:12.000Z",
      "date_sent_to_company": "2026-12-28T04:59:36.000Z",
      "issue": "Incorrect information on your report",
      "narrative": null,
      "product": "Credit reporting or other personal consumer reports",
      "state": "MS",
      "sub_issue": "Information belongs to someone else",
      "sub_product": "Credit reporting",
      "submitted_via": "Web",
      "tags": null,
      "timely": "Yes",
      "url": "https://www.consumerfinance.gov/data-research/consumer-complaints/search/detail/36648962",
      "zip_code": "38834"
    }
  ],
  "offset": 0,
  "total": 20100985
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of complaint records matching the specified search criteria. |
| `items[].complaint_id` | Unique numeric identifier assigned to the complaint by the CFPB, represented as a string. |
| `items[].company` | Official name of the financial institution or company named in the complaint. |
| `items[].date_received` | Timestamp indicating when the complaint was received by the CFPB, in ISO 8601 UTC format. |
| `items[].product` | High-level financial product or service category involved in the complaint. |
| `items[].issue` | Primary category describing the problem reported by the consumer. |
| `items[].company_response` | Current status or resolution type provided by the company, such as 'In progress'. |
| `items[].url` | Direct URL to the public complaint detail page on the CFPB website. |
| `offset` | Zero-based index of the first record returned in the current page. |
| `total` | Total number of complaints matching the query across the entire database. |

### Notes

- Dates passed to `date_received_min` and `date_received_max` must be in YYYY-MM-DD format.
- Results can be paginated using `offset` and `limit` (default 20, maximum 100), or by supplying the `continuation` cursor from a previous response.
- To view full details for an individual record using its complaint ID, use [consumerfinance/get-complaint](get-complaint.md).
- Data comes from CFPB Consumer Complaints & Newsroom and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/consumerfinance/search-complaints.json`](../../../catalog/models/consumerfinance/search-complaints.json) · Store page: https://www.sandbase.ai/model/consumerfinance/search-complaints
