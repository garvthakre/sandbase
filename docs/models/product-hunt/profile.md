# Product Hunt Profile Details API: pricing, parameters and code examples

`product-hunt/profile` · data API · Product Hunt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-hunt.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=product-hunt%2Fprofile#inspect)

**Price:** $0.004167 per run in this example (actual price may vary) · **Modes:** sync

Get profile metadata, launch details, and community ratings for a Product Hunt listing using its page URL.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.004167 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.004167)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=product-hunt%2Fprofile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=product-hunt%2Fprofile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "product-hunt/profile", "url": "https://www.producthunt.com/products/claude"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('product-hunt/profile', {'url': 'https://www.producthunt.com/products/claude'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("product-hunt/profile", {
  "url": "https://www.producthunt.com/products/claude"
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
	result, err := c.Run(ctx, "product-hunt/profile", sandbase.Params{
		"url": "https://www.producthunt.com/products/claude",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/product-hunt/profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Specifies the full Product Hunt target URL in /posts/SLUG or /products/SLUG format. The profile action reads overall product details, comments fetch discussion threads on launches, and reviews retrieve star-rating…  |

## Details

This endpoint returns profile details for tools and products listed on Product Hunt. Provide a target product or post URL to retrieve metadata including descriptions, review scores, follower counts, and launch dates. It provides structured access to public product metrics and contact information.

### Use cases

- Track average review scores and review counts for competitor benchmarking.
- Collect official website links and support emails for lead discovery.
- Extract category topic tags to analyze market segment classifications.
- Monitor follower growth and top product designations to measure audience traction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/product-hunt/profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.producthunt.com/products/claude"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Specifies the full Product Hunt target URL in /posts/SLUG or /products/SLUG format. The profile action reads overall product details, comments fetch discussion threads on launches, and reviews retrieve star-rating entries. Launch discussion threads and product reviews represent distinct dataset entities. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "profile",
  "platform": "producthunt",
  "results": {
    "comment_count": 3,
    "contact_email": "support@anthropic.com",
    "contact_website": "https://claude.com",
    "description": "We're an AI research company that builds reliable, interpretable, and steerable AI systems. Our first product is Claude, an AI assistant for tasks at any scale.",
    "emails": [
      "support@anthropic.com"
    ],
    "follower_count": 117841,
    "id": "576351",
    "is_top_product": true,
    "latest_launch_at": "2026-12-23T00:01:00-08:00",
    "latest_launch_name": "Claude 3D Builds",
    "name": "Claude by Anthropic",
    "platform": "producthunt",
    "rating": 4.97,
    "rating_scale": 5,
    "review_count": 1186,
    "slug": "claude",
    "tagline": "A family of foundational AI models",
    "topics": [
      "LLMs"
    ],
    "url": "https://www.producthunt.com/products/claude",
    "website": "https://claude.com/product/claude-duet"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.name` | Official name of the product. |
| `results.tagline` | Brief summary phrase describing the product. |
| `results.description` | Full text description of the product and its functionality. |
| `results.rating` | Average user rating score. |
| `results.review_count` | Total count of user reviews submitted for the listing. |
| `results.follower_count` | Number of platform users following the product. |
| `results.latest_launch_at` | ISO 8601 timestamp representing the most recent launch date and time. |
| `results.topics[]` | Category and topic labels assigned to the product. |
| `results.website` | External destination URL for the product. |

### Notes

- The url parameter requires a full Product Hunt URL ending with /products/SLUG or /posts/SLUG.
- Lists such as emails and topics return empty arrays if no relevant records exist.
- Launch discussion threads and star ratings are separate entities from profile summary details.

### Pricing

$0.004167 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/product-hunt/profile.json`](../../../catalog/models/product-hunt/profile.json) · Store page: https://www.sandbase.ai/model/product-hunt/profile
