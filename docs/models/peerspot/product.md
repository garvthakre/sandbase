# PeerSpot Product API: pricing, parameters and code examples

`peerspot/product` · data API · PeerSpot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/peerspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=peerspot%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One PeerSpot product page: average rating and review count, willingness to recommend, category ranking and mindshare, editorial review-theme summaries (valuable features, room for improvement, ROI, pricing, use cases,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "peerspot/product", "slug": "slack-business-enterprise"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('peerspot/product', {'slug': 'slack-business-enterprise'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("peerspot/product", {
  "slug": "slack-business-enterprise"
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
	result, err := c.Run(ctx, "peerspot/product", sandbase.Params{
		"slug": "slack-business-enterprise",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/peerspot/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | https://www.peerspot.com/products/<slug>-reviews URL. Supply this or slug.  |
| `slug` | string |  | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$.  |

## Details

This API returns aggregated review metrics, qualitative theme summaries, and demographic breakdowns for a single product on PeerSpot. It accepts either a product slug or the full product reviews URL as input.

### Use cases

- Benchmark software products by average rating, review count, and willingness-to-recommend percentage.
- Extract synthesized customer sentiment themes, including valuable features, room for improvement, and ROI.
- Analyze the demographic fit of a tool by inspecting reviewer breakdowns across company sizes and industries.
- Identify key market competitors and fetch links to direct side-by-side comparison pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/peerspot/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "slack-business-enterprise"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$. |
| `url` | string | No | https://www.peerspot.com/products/<slug>-reviews URL. Supply this or slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "average_rating": 4.2,
  "categories": [
    {
      "name": "Enterprise Social Software",
      "url": "https://www.peerspot.com/categories/enterprise-social-software"
    }
  ],
  "comparisons": [
    {
      "label": "Slack Business - Enterprise vs Adobe Experience Manager",
      "product_a": "adobe-experience-manager",
      "product_b": "slack-business-enterprise",
      "url": "https://www.peerspot.com/products/comparisons/adobe-experience-manager_vs_slack-business-enterprise"
    }
  ],
  "description": "Slack Business - Enterprise supports internal communication and team collaboration through direct messages, project channels, calls, file sharing, and integr...",
  "id": "29323",
  "mindshare": "As of December 2026, the mindshare of Slack Business - Enterprise in the Enterprise Social Software category stands at 9.2%, down from 13.0% compared to the ...",
  "mindshare_distribution": [
    {
      "label": "Slack Business - Enterprise",
      "value": 9.2
    }
  ],
  "name": "Slack Business - Enterprise",
  "observed_at_ms": 1798478254170,
  "pricing": {
    "quotes": [
      "It is an affordable solution."
    ],
    "summary": "Users reported mixed pricing experiences with Slack Business - Enterprise: some found it affordable or worth the cost, while others considered it expensive. ...",
    "theme": "Pricing"
  },
  "ranking_badge": "Slack Business - Enterprise is first in Enterprise Social Software based on this month's crowdsourced ranking score.",
  "rating_scale": 5,
  "review_count": 84,
  "review_summaries": [
    {
      "author_info": "Senior Consultant at a consultancy with 10,001+ employees",
      "rating": 4,
      "summary": "I've found Slack Business - Enterprise excellent for team communication, especially through threads and webhooks, helping us manage automation and tickets ef..."
    }
  ],
  "reviewers_by_company_size": [
    {
      "label": "Small Company",
      "value": 46
    }
  ],
  "sample_customers": "Strava, The New York Times, Spotify, Blue Bottle Coffee Company, Eventbrite, Box, Circa, Stripe",
  "slug": "slack-business-enterprise",
  "source": "peerspot.com",
  "source_url": "https://www.peerspot.com/products/slack-business-enterprise-reviews",
  "themes": [
    {
      "quotes": [
        "The user interface and user experience of Slack Business - Enterprise are great because I know exactly where each option is located."
      ],
      "summary": "Teams value Slack Business - Enterprise for fast messaging, organized channels, threaded discussions, searchable histories, file sharing, screen sharing, hud...",
      "theme": "Valuable Features"
    }
  ],
  "top_industries": [
    {
      "label": "Outsourcing Company",
      "value": 18
    }
  ],
  "url": "https://www.peerspot.com/products/slack-business-enterprise-reviews",
  "vendor": "Slack",
  "visitors_by_company_size": [
    {
      "label": "Small Company",
      "value": 259
    }
  ],
  "willing_to_recommend_pct": 93
}
```

### Response fields

| Field | Meaning |
|---|---|
| `average_rating` | Average user rating for the product, scored on the scale defined by rating_scale. |
| `review_count` | Total count of reviews published for the product. |
| `willing_to_recommend_pct` | Percentage of reviewers who recommend the product, expressed as an integer between 0 and 100. |
| `mindshare_distribution[].value` | Percentage of category mindshare captured by the named product. |
| `themes[].theme` | Editorial review category, such as Valuable Features, Room for Improvement, or ROI. |
| `themes[].quotes[]` | Representative reviewer quote excerpted for the corresponding theme. |
| `review_summaries[].author_info` | Role, industry, and company size bracket of the individual reviewer. |
| `reviewers_by_company_size[].value` | Number of reviewers that fall into the specified company size category. |
| `comparisons[].url` | URL to a PeerSpot comparison page comparing this product with a competitor. |

### Notes

- Provide either `slug` or `url` in the request; if unknown, product slugs can be resolved using [peerspot/search](search.md).
- Individual entries in the `themes` list may contain an empty `quotes` array if no specific excerpts were curated for that topic.
- For full, unabbreviated text of individual user evaluations rather than theme summaries, query [peerspot/reviews](reviews.md).
- Data comes from PeerSpot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/peerspot/product.json`](../../../catalog/models/peerspot/product.json) · Store page: https://www.sandbase.ai/model/peerspot/product
