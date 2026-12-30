# Indeed Company Reviews API: pricing, parameters and code examples

`indeed/company-reviews` · data API · Indeed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/indeed.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=indeed%2Fcompany-reviews#inspect)

**Price:** variable (reference: $0.00085) · **Modes:** sync

List employee reviews for an employer on Indeed using a company name or URL. Returns review ratings, text, reviewer roles, locations, and timestamps ordered newest first.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00085**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=indeed%2Fcompany-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=indeed%2Fcompany-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "indeed/company-reviews", "company": "Starbucks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('indeed/company-reviews', {'company': 'Starbucks'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("indeed/company-reviews", {
  "company": "Starbucks"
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
	result, err := c.Run(ctx, "indeed/company-reviews", sandbase.Params{
		"company": "Starbucks",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/indeed/company-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Pagination cursor: pass the previous response's nextCursor; omit for the first page.  |
| `company` | string | yes | Indeed company page name or URL (e.g. Starbucks or https://www.indeed.com/cmp/Starbucks). Use the name exactly as it appears in the company's indeed.com/cmp/ address.  |

## Details

This endpoint retrieves employee reviews from an Indeed company page. It requires an employer name or direct company profile URL as input. Responses return review headlines, star ratings, full feedback text, reviewer job titles, and pagination tokens.

### Use cases

- Monitor employee sentiment and workplace ratings for a specific employer over time.
- Analyze recurring feedback and workplace experiences across distinct job titles.
- Benchmark employer reputation and satisfaction scores against industry competitors.
- Extract structured review records for human resources and workplace satisfaction research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/indeed/company-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "Starbucks"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | Yes | Indeed company page name or URL (e.g. Starbucks or https://www.indeed.com/cmp/Starbucks). Use the name exactly as it appears in the company's indeed.com/cmp/ address. |
| `cursor` | string | No | Pagination cursor: pass the previous response's nextCursor; omit for the first page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "cons": null,
        "createdUtc": 1798416000,
        "helpfulCount": 0,
        "id": "71665928ffc8d591",
        "isCurrentEmployee": false,
        "jobTitle": "Barista",
        "location": null,
        "pros": null,
        "rating": 5,
        "text": "Working at Starbucks is fast-paced but rewarding. The environment can get stressful during rushes, but you build strong customer service, teamwork, and commu...",
        "title": "Work environment ",
        "url": "https://www.indeed.com/cmp/Starbucks/reviews/work-environment?id=71665928ffc8d591"
      }
    ],
    "nextCursor": "cur_ZcjuY-FSZTpPbHjphyZLBw"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.items[].id` | Unique identifier for the review. |
| `data.items[].title` | Headline or title of the review. |
| `data.items[].text` | Main body text containing the reviewer's feedback. |
| `data.items[].rating` | Numeric rating assigned to the company by the reviewer. |
| `data.items[].jobTitle` | Position or role held by the reviewer at the organization. |
| `data.items[].isCurrentEmployee` | Indicates whether the reviewer worked at the company when submitting the review. |
| `data.items[].location` | City and state or region of the reviewer, or null if omitted. |
| `data.items[].createdUtc` | Submission date and time represented as a Unix epoch timestamp in seconds. |
| `data.items[].helpfulCount` | Number of users who marked the review as helpful. |
| `data.nextCursor` | Pagination token used to fetch the subsequent page of reviews. |

### Notes

- Accepts either the company slug matching the indeed.com/cmp/ URL path or the full company page URL.
- Paginate through results by passing the value of data.nextCursor into the cursor parameter on subsequent requests.
- The found field indicates whether a matching company profile was located.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00085 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/indeed/company-reviews.json`](../../../catalog/models/indeed/company-reviews.json) · Store page: https://www.sandbase.ai/model/indeed/company-reviews
