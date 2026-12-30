# PeerSpot Compare API: pricing, parameters and code examples

`peerspot/compare` · data API · PeerSpot · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/peerspot.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=peerspot%2Fcompare#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

PeerSpot head-to-head comparison of two products: category ranking, average rating (out of 10), reviews sentiment and review count per product, category mindshare, and per-theme sentiment scores with editorial…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fcompare#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=peerspot%2Fcompare#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "peerspot/compare", "product_a": "microsoft-teams", "product_b": "slack-business-enterprise"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('peerspot/compare', {'product_a': 'microsoft-teams', 'product_b': 'slack-business-enterprise'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("peerspot/compare", {
  "product_a": "microsoft-teams",
  "product_b": "slack-business-enterprise"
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
	result, err := c.Run(ctx, "peerspot/compare", sandbase.Params{
		"product_a": "microsoft-teams",
		"product_b": "slack-business-enterprise",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/peerspot/compare` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_a` | string | yes | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$.  |
| `product_b` | string | yes | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$.  |

## Details

The PeerSpot Compare API returns head-to-head evaluation data between two enterprise software products, including overall ratings, category mindshare, and category rankings. It also breaks down comparison themes such as ROI, customer service, and scalability with side-by-side sentiment scores, editorial summaries, and verified user quotes. The endpoint requires two product slugs, which can be supplied in any order.

### Use cases

- Building automated software evaluation matrices for enterprise procurement teams.
- Tracking category mindshare shifts between two competing business applications.
- Extracting side-by-side sentiment scores across specific dimensions like customer service and ROI.
- Sourcing verified user quotes and summaries for competitive analysis reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/peerspot/compare" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_a": "microsoft-teams", "product_b": "slack-business-enterprise"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_a` | string | Yes | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$. |
| `product_b` | string | Yes | PeerSpot product slug, the part between /products/ and -reviews in the product URL, e.g. slack-business-enterprise. Obtain it from search. Pattern: ^[a-z0-9-]{1,200}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "mindshare": {
    "distribution": [
      {
        "label": "Slack Business - Enterprise",
        "value": 9.2
      }
    ],
    "summary": "As of December 2026, in the Enterprise Social Software category, the mindshare of Microsoft Teams is 6.6%, down from 10.1% compared to the previous year. The..."
  },
  "observed_at_ms": 1798475858367,
  "product_a": "microsoft-teams",
  "product_b": "slack-business-enterprise",
  "products": [
    {
      "average_rating": 4.2,
      "name": "Microsoft Teams",
      "other_rankings": [
        "Virtual Meetings (2nd)"
      ],
      "primary_ranking": {
        "category": "Enterprise Social Software",
        "position": "2nd"
      },
      "rating_scale": 10,
      "review_count": 181,
      "reviews_sentiment": 6.6
    }
  ],
  "source": "peerspot.com",
  "source_url": "https://www.peerspot.com/products/comparisons/microsoft-teams_vs_slack-business-enterprise",
  "themes": [
    {
      "sides": [
        {
          "product": "Microsoft Teams",
          "quotes": [
            {
              "author": "Amar-Kumar",
              "author_info": "Technical Lead at a tech services company with 501-1,000 employees",
              "quote": "I have seen a return on investment from using Microsoft Teams."
            }
          ],
          "sentiment_scale": 10,
          "sentiment_score": 6,
          "summary": "Microsoft Teams boosts communication and productivity with real-time collaboration and virtual meeting convenience, despite varying ROI experiences."
        }
      ],
      "theme": "ROI"
    }
  ],
  "title": "Microsoft Teams vs Slack Business - Enterprise comparison",
  "url": "https://www.peerspot.com/products/comparisons/microsoft-teams_vs_slack-business-enterprise"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `mindshare.distribution[]` | Market mindshare breakdown within the category, providing the entity name and numerical percentage value. |
| `mindshare.summary` | Narrative summary of current mindshare metrics and historical year-over-year changes. |
| `products[].average_rating` | The overall average user rating for the product, scaled according to rating_scale (out of 10). |
| `products[].review_count` | Total count of reviews submitted for the product. |
| `products[].primary_ranking.position` | Ordinal rank of the product within its primary software category (e.g., '1st' or '2nd'). |
| `themes[].theme` | The specific evaluation topic being compared, such as 'ROI', 'Customer Service', or 'Scalability Issues'. |
| `themes[].sides[].sentiment_score` | Calculated sentiment score for the product on the given theme, typically out of 10. |
| `themes[].sides[].quotes[].quote` | Direct excerpt from a verified user review addressing the specific evaluation theme. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the comparison data was recorded. |

### Notes

- Product slugs must match the pattern ^[a-z0-9-]{1,200}$ and can be discovered using the [peerspot/search](search.md) API.
- The placement order of product_a and product_b does not impact the comparison results.
- Individual quote lists under themes[].sides[].quotes may be empty if not enough theme-specific feedback has been collected.
- Detailed single-product metadata and full user reviews can be queried via [peerspot/product](product.md) and [peerspot/reviews](reviews.md).
- Data comes from PeerSpot and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/peerspot/compare.json`](../../../catalog/models/peerspot/compare.json) · Store page: https://www.sandbase.ai/model/peerspot/compare
