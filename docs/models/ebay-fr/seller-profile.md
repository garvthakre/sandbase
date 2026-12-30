# eBay France listings Seller Profile API: pricing, parameters and code examples

`ebay-fr/seller-profile` · data API · eBay France listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-france-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-fr%2Fseller-profile#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have a seller user id (from listing) and want their seller-wide reputation and sales volume.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Fseller-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-fr%2Fseller-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-fr/seller-profile", "username": "gj_store_pro"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-fr/seller-profile', {'username': 'gj_store_pro'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-fr/seller-profile", {
  "username": "gj_store_pro"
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
	result, err := c.Run(ctx, "ebay-fr/seller-profile", sandbase.Params{
		"username": "gj_store_pro",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-fr/seller-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `username` | string | yes | eBay user id, e.g. "eole85-79" Pattern: ^[A-Za-z0-9._*-]{2,64}$.  |

## Details

This API retrieves public seller profile information from eBay France (ebay.fr) for a given eBay member. It accepts an eBay username and returns feedback metrics, rating breakdowns across various timeframes, seller status flags, and registration details.

### Use cases

- Evaluate merchant reliability before purchasing or initiating high-value transactions.
- Monitor competitor feedback scores and review trends across 1-month, 6-month, and 12-month periods.
- Verify if a seller holds business status or top-rated seller qualification on eBay France.
- Audit detailed customer satisfaction ratings across description accuracy, shipping speed, and shipping costs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-fr/seller-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "gj_store_pro"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | eBay user id, e.g. "eole85-79" Pattern: ^[A-Za-z0-9._*-]{2,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_seller": true,
  "detailed_ratings": [
    {
      "average": 5,
      "count": 1459,
      "label": "Description exacte"
    }
  ],
  "display_name": null,
  "feedback_score": 13164,
  "feedback_url": "https://www.ebay.fr/fdbk/feedback_profile/gj_store_pro",
  "followers": null,
  "followers_text": null,
  "items_sold": null,
  "items_sold_text": null,
  "member_since": "Membre depuis le 29-May-21. Pays : France",
  "observed_at_ms": 1798473074467,
  "positive_feedback_text": "Évaluations positives (12 derniers mois) : 99,9 %",
  "positive_percent": 99.9,
  "profile_url": "https://www.ebay.fr/usr/gj_store_pro",
  "ratings": {
    "negative": {
      "one_month": 0,
      "six_months": 2,
      "twelve_months": 3
    },
    "neutral": {
      "one_month": 2,
      "six_months": 4,
      "twelve_months": 9
    },
    "positive": {
      "one_month": 243,
      "six_months": 1259,
      "twelve_months": 2460
    }
  },
  "store_url": null,
  "top_rated": true,
  "username": "gj_store_pro"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `username` | The eBay username or seller ID requested. |
| `business_seller` | Boolean indicator showing whether the account is registered as a business seller. |
| `top_rated` | Boolean indicator showing whether the seller has achieved eBay Top Rated status. |
| `feedback_score` | Total cumulative feedback score accumulated by the member. |
| `positive_percent` | Percentage of positive feedback ratings received over the past 12 months. |
| `detailed_ratings[].label` | Localized label for the detailed seller rating criterion, such as description accuracy or delivery speed. |
| `detailed_ratings[].average` | Average rating score out of 5 for the specified rating category. |
| `ratings.positive.one_month` | Count of positive feedback ratings received within the last 30 days. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the profile snapshot was captured. |

### Notes

- The `username` parameter accepts a string between 2 and 64 characters matching the regex `^[A-Za-z0-9._*-]{2,64}$`.
- Fields extracted directly from the profile page (`display_name`, `followers`, and `items_sold`) will return `null` if eBay restricts access to that specific view.
- To extract a seller ID from a specific product page, use the [ebay-fr/listing](listing.md) API.
- Data comes from eBay France listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-fr/seller-profile.json`](../../../catalog/models/ebay-fr/seller-profile.json) · Store page: https://www.sandbase.ai/model/ebay-fr/seller-profile
