# CFPB Consumer Complaints & Newsroom Get Complaint API: pricing, parameters and code examples

`consumerfinance/get-complaint` · data API · CFPB Consumer Complaints & Newsroom · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cfpb-consumer-complaints-newsroom.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=consumerfinance%2Fget-complaint#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching full details for a specific CFPB consumer complaint ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Fget-complaint#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Fget-complaint#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "consumerfinance/get-complaint", "complaint_id": "36648962"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('consumerfinance/get-complaint', {'complaint_id': '36648962'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("consumerfinance/get-complaint", {
  "complaint_id": "36648962"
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
	result, err := c.Run(ctx, "consumerfinance/get-complaint", sandbase.Params{
		"complaint_id": "36648962",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/consumerfinance/get-complaint` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | CFPB complaint detail URL.  |
| `complaint_id` | string |  | Numeric CFPB complaint ID.  |

## Details

The CFPB Consumer Complaints & Newsroom Get Complaint API retrieves full details for a single consumer complaint filed with the Consumer Financial Protection Bureau. It requires either a numeric CFPB complaint ID or the full consumerfinance.gov complaint detail URL. The response includes company information, product classification, issue categories, and response status.

### Use cases

- Looking up the current status and resolution details of a specific CFPB complaint by its ID.
- Auditing company responses and timeliness for individual consumer disputes.
- Retrieving full issue and sub-product classifications for a complaint surfaced in batch search results.
- Extracting submission metadata and location data for single consumer complaint records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/consumerfinance/get-complaint" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"complaint_id": "36648962"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `complaint_id` | string | No | Numeric CFPB complaint ID. |
| `url` | string | No | CFPB complaint detail URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
```

### Response fields

| Field | Meaning |
|---|---|
| `complaint_id` | The unique numeric identifier assigned to the complaint by the CFPB as a string. |
| `company` | The official name of the financial institution or entity named in the complaint. |
| `company_response` | The current status or resolution provided by the company, such as 'In progress'. |
| `date_received` | The timestamp when the CFPB received the complaint, formatted in ISO 8601 UTC. |
| `product` | The high-level financial product or service category associated with the complaint. |
| `issue` | The primary issue or problem reported by the consumer. |
| `sub_issue` | The more detailed secondary classification of the consumer's issue. |
| `timely` | Indicates whether the company submitted a timely response ('Yes' or 'No'). |
| `submitted_via` | The channel through which the consumer submitted the complaint, such as 'Web'. |
| `url` | The direct consumerfinance.gov URL for the complaint's public detail page. |

### Notes

- Requests can identify the target complaint using either the numeric `complaint_id` string or the full `url` parameter.
- Optional attributes like `company_public_response`, `narrative`, and `tags` return `null` if the data was not provided or published.
- To discover complaint IDs across categories or date ranges before retrieving individual records, use the [consumerfinance/search-complaints](search-complaints.md) API.
- Data comes from CFPB Consumer Complaints & Newsroom and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/consumerfinance/get-complaint.json`](../../../catalog/models/consumerfinance/get-complaint.json) · Store page: https://www.sandbase.ai/model/consumerfinance/get-complaint
