# Atlassian Marketplace Reviews API: pricing, parameters and code examples

`marketplace-atlassian/reviews` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Review counts and review text for a known app_key (or app_id).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/reviews", "app_key": "com.mxgraph.confluence.plugins.diagramly"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/reviews', {'app_key': 'com.mxgraph.confluence.plugins.diagramly'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/reviews", {
  "app_key": "com.mxgraph.confluence.plugins.diagramly"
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
	result, err := c.Run(ctx, "marketplace-atlassian/reviews", sandbase.Params{
		"app_key": "com.mxgraph.confluence.plugins.diagramly",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Reviews per page, 1-50; default 10.  |
| `app_id` | string |  | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$.  |
| `offset` | number |  | 0-based offset; default 0.  |
| `app_key` | string |  | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |
| `hosting` | string |  | cloud (default), server or data_center.  |

## Details

This API retrieves user reviews for an Atlassian Marketplace app filtered by a specific hosting type, sorted with the most recent entries first. Requests require either an `app_key` or numeric `app_id`, with optional parameters for hosting environment, page limit, and pagination offset. Each response includes the total review count, overall average star rating, and a list of individual reviews with author details, text, and vote metrics.

### Use cases

- Monitor user feedback and sentiment over time for your own Atlassian apps.
- Track customer satisfaction and feature requests across competing apps in the same category.
- Audit vendor responsiveness by checking whether developers post replies to user reviews.
- Display recent customer reviews and average star ratings on external product dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_key": "com.mxgraph.confluence.plugins.diagramly"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | string | No | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$. |
| `app_key` | string | No | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `hosting` | string | No | cloud (default), server or data_center. |
| `limit` | number | No | Reviews per page, 1-50; default 10. |
| `offset` | number | No | 0-based offset; default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_key": "com.mxgraph.confluence.plugins.diagramly",
  "average_stars": 4.820520581113802,
  "hosting": "cloud",
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798477940087,
  "offset": 0,
  "reviews": [
    {
      "author": {
        "id": "712020%3Ac0123d1f-d706-43a1-8962-a9d00912463b",
        "name": "Matt Geltch",
        "profile_url": "https://marketplace.atlassian.com/users/712020%3Ac0123d1f-d706-43a1-8962-a9d00912463b"
      },
      "date": "2026-12-02T02:18:15.916537425Z",
      "helpful_votes": 0,
      "hosting": "CLOUD",
      "id": "712020:c0123d1f-d706-43a1-8962-a9d00912463b",
      "response": null,
      "stars": 5,
      "text": "Very useful flowcharting tool. We use this to map processes within the business. Great to use!",
      "total_votes": 0,
      "transitioned_to_five_star_rating": true
    }
  ],
  "sort": "RECENT",
  "source_url": "https://marketplace.atlassian.com/apps/1210933/draw-io-diagrams-uml-bpmn-aws-erd-flowcharts?hosting=cloud&tab=reviews",
  "total_count": 826
}
```

### Response fields

| Field | Meaning |
|---|---|
| `average_stars` | The average rating of the app for the selected hosting option on a scale from 1 to 5. |
| `total_count` | The total number of published reviews available for the app on the specified hosting option. |
| `next_offset` | The numeric offset to use in the subsequent request to fetch the next page of reviews, or null if no more exist. |
| `reviews[].id` | The unique identifier string for the individual review. |
| `reviews[].date` | The timestamp when the review was posted, formatted as an ISO 8601 UTC string. |
| `reviews[].stars` | The star rating given by the reviewer, expressed as an integer between 1 and 5. |
| `reviews[].text` | The main body text of the review submitted by the user. |
| `reviews[].author.name` | The display name of the user who submitted the review. |
| `reviews[].author.profile_url` | The full URL to the author's public profile on the Atlassian Marketplace. |
| `reviews[].response` | The vendor's public reply to the review, or null if no reply has been provided. |

### Notes

- Identify the target listing using either `app_key` (such as `com.mxgraph.confluence.plugins.diagramly`) or `app_id` (the numeric identifier from [marketplace-atlassian/search](search.md) or [marketplace-atlassian/app](app.md)).
- Pagination uses 0-based offset indexing; set `offset` to the value returned in `next_offset` to retrieve subsequent pages, with `limit` accepting values between 1 and 50 (default 10).
- The `hosting` parameter defaults to `cloud`, but can be set to `server` or `data_center` to view platform-specific reviews.
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/reviews.json`](../../../catalog/models/marketplace-atlassian/reviews.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/reviews
