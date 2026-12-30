# CFPB Consumer Complaints & Newsroom List Newsroom API: pricing, parameters and code examples

`consumerfinance/list-newsroom` · data API · CFPB Consumer Complaints & Newsroom · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cfpb-consumer-complaints-newsroom.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=consumerfinance%2Flist-newsroom#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking latest CFPB rulemaking announcements, enforcement press releases, and policy updates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Flist-newsroom#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=consumerfinance%2Flist-newsroom#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "consumerfinance/list-newsroom"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('consumerfinance/list-newsroom', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("consumerfinance/list-newsroom", {});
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
	result, err := c.Run(ctx, "consumerfinance/list-newsroom", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/consumerfinance/list-newsroom` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter across title, summary, and categories.  |

## Details

This API retrieves recent press releases, final rules, and regulatory announcements from the official Consumer Financial Protection Bureau (CFPB) newsroom RSS feed. It accepts an optional result limit and an optional case-insensitive keyword filter to search across article titles, summaries, and categories.

### Use cases

- Monitor newly finalized CFPB rules and regulatory amendments affecting financial services.
- Track enforcement actions and official agency press releases regarding consumer lending practices.
- Ingest compliance updates and policy announcements into internal legal monitoring workflows.
- Filter newsroom articles by topic keywords such as mortgages, appraisals, or student loans.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/consumerfinance/list-newsroom" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter across title, summary, and categories. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed_url": "https://www.consumerfinance.gov/about-us/newsroom/feed/",
  "items": [
    {
      "categories": [
        "Press release"
      ],
      "published_date": "Thu, 10 Dec 2026 00:00:00 -0500",
      "summary": "Today, the Consumer Financial Protection Bureau announced the finalization of its rule entitled Streamlining Mortgage Servicing for Borrowers Experiencing Pa...",
      "title": "CFPB Announces Finalization of Rule to Streamline Mortgage Servicing for Borrowers Experiencing Payment Difficulties",
      "url": "https://www.consumerfinance.gov/about-us/newsroom/cfpb-announces-finalization-of-rule-to-streamline-mortgage-servicing-for-borrowers-experiencing-payment-dif..."
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of newsroom items returned in the current response. |
| `feed_url` | The source URL of the CFPB newsroom RSS feed used to retrieve the announcements. |
| `items[]` | An array of CFPB newsroom articles, rules, and press releases. |
| `items[].title` | The headline or title of the CFPB newsroom publication. |
| `items[].url` | The permanent web URL linking directly to the full publication on the CFPB website. |
| `items[].summary` | A brief textual excerpt or summary describing the contents of the announcement. |
| `items[].published_date` | The publication date and time formatted as an RFC 822 string including timezone offset. |
| `items[].categories[]` | Topic tags and document classification labels assigned to the news item, such as 'Press release' or 'Mortgages'. |

### Notes

- The 'limit' parameter defaults to 20 items and accepts a maximum value of 50.
- The 'query' parameter filters items using case-insensitive substring matching against 'title', 'summary', and 'categories'.
- To analyze consumer feedback alongside policy updates, search individual consumer grievance records with [consumerfinance/search-complaints](search-complaints.md).
- Data comes from CFPB Consumer Complaints & Newsroom and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/consumerfinance/list-newsroom.json`](../../../catalog/models/consumerfinance/list-newsroom.json) · Store page: https://www.sandbase.ai/model/consumerfinance/list-newsroom
