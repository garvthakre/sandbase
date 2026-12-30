# eBay Germany listings Seller Profile API: pricing, parameters and code examples

`ebay-de/seller-profile` · data API · eBay Germany listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-germany-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-de%2Fseller-profile#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have a seller user id (from listing) and want their seller-wide reputation and sales volume.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Fseller-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-de%2Fseller-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-de/seller-profile", "username": "trendtech24"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-de/seller-profile', {'username': 'trendtech24'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-de/seller-profile", {
  "username": "trendtech24"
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
	result, err := c.Run(ctx, "ebay-de/seller-profile", sandbase.Params{
		"username": "trendtech24",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-de/seller-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `username` | string | yes | eBay user id, e.g. "medimops" Pattern: ^[A-Za-z0-9._*-]{2,64}$.  |

## Details

This API retrieves public seller profile details and reputation metrics for an eBay Germany (ebay.de) account using their user ID. It returns feedback scores, positive rating percentages, historical feedback counts across 1, 6, and 12 months, detailed category ratings, and seller badges. It also provides account metadata such as registration text, store links, and business seller status.

### Use cases

- Vetting seller reliability and customer satisfaction before purchasing or integrating a merchant.
- Monitoring competitor feedback trends, volume of transactions, and rating breakdowns over time.
- Enriching seller usernames extracted from search results or listing data with comprehensive account reputation metrics.
- Auditing merchant status to verify top-rated and commercial business seller qualifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-de/seller-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "trendtech24"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | eBay user id, e.g. "medimops" Pattern: ^[A-Za-z0-9._*-]{2,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_seller": true,
  "detailed_ratings": [
    {
      "average": 5,
      "count": 7503,
      "label": "Genaue Beschreibung"
    }
  ],
  "display_name": null,
  "feedback_score": 52626,
  "feedback_url": "https://www.ebay.de/fdbk/feedback_profile/trendtech24",
  "followers": null,
  "followers_text": null,
  "items_sold": null,
  "items_sold_text": null,
  "member_since": "Angemeldet seit: 07.06.19 in Deutschland",
  "observed_at_ms": 1798473025602,
  "positive_feedback_text": "Positive Bewertungen (letzte 12 Monate): 99,8%",
  "positive_percent": 99.8,
  "profile_url": "https://www.ebay.de/usr/trendtech24",
  "ratings": {
    "negative": {
      "one_month": 3,
      "six_months": 15,
      "twelve_months": 27
    },
    "neutral": {
      "one_month": 7,
      "six_months": 23,
      "twelve_months": 45
    },
    "positive": {
      "one_month": 1583,
      "six_months": 8981,
      "twelve_months": 15593
    }
  },
  "store_url": "https://stores.ebay.de/trendtech24de",
  "top_rated": true,
  "username": "trendtech24"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `username` | The eBay user ID of the seller. |
| `feedback_score` | Total feedback score accumulated by the account across all transactions. |
| `positive_percent` | Percentage of positive feedback ratings received over the last 12 months. |
| `business_seller` | Boolean flag indicating whether the account is registered as a commercial business seller. |
| `top_rated` | Boolean flag indicating whether the seller holds eBay Top-Rated status. |
| `ratings.positive.twelve_months` | Total count of positive reviews received by the seller over the past 12 months. |
| `detailed_ratings[].average` | Average star rating for a specific evaluation category, measured on a 1.0 to 5.0 scale. |
| `detailed_ratings[].label` | German-language label for the detailed rating criterion, such as 'Lieferzeit' or 'Genaue Beschreibung'. |
| `member_since` | Registration date and country text as reported on eBay.de. |
| `store_url` | Direct URL to the merchant's eBay storefront, or null if they do not operate one. |

### Notes

- The `username` parameter accepts eBay user IDs matching the pattern `^[A-Za-z0-9._*-]{2,64}$`.
- Fields sourced directly from the profile page, such as `display_name`, `items_sold`, and `followers`, will be `null` if eBay restricts access to the profile sub-page.
- Seller usernames can be identified from item pages using the [ebay-de/listing](listing.md) API or via search queries using [ebay-de/search](search.md).
- Data comes from eBay Germany listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-de/seller-profile.json`](../../../catalog/models/ebay-de/seller-profile.json) · Store page: https://www.sandbase.ai/model/ebay-de/seller-profile
