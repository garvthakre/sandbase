# eBay Spain listings Seller Profile API: pricing, parameters and code examples

`ebay-es/seller-profile` · data API · eBay Spain listings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ebay-spain-listings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ebay-es%2Fseller-profile#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

You have a seller user id (from listing) and want their seller-wide reputation and sales volume.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Fseller-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ebay-es%2Fseller-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ebay-es/seller-profile", "username": "mrstockplanet"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ebay-es/seller-profile', {'username': 'mrstockplanet'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ebay-es/seller-profile", {
  "username": "mrstockplanet"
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
	result, err := c.Run(ctx, "ebay-es/seller-profile", sandbase.Params{
		"username": "mrstockplanet",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ebay-es/seller-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `username` | string | yes | eBay user id, e.g. "mattoncini_preziosi" Pattern: ^[A-Za-z0-9._*-]{2,64}$.  |

## Details

This API retrieves public seller profile and reputation metrics for an eBay Spain (ebay.es) account. It requires a seller's username, which can be extracted from search results or listing details. The response includes total feedback scores, historical rating distributions, top-rated status, and store metadata.

### Use cases

- Evaluate a seller's fulfillment reliability using detailed ratings for shipping speed and item description accuracy.
- Monitor positive, neutral, and negative feedback trends across 1-month, 6-month, and 12-month intervals.
- Confirm whether an account has business seller or top-rated seller status before sourcing inventory.
- Check long-term account volume using historical items sold text and account registration details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ebay-es/seller-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "mrstockplanet"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `username` | string | Yes | eBay user id, e.g. "mattoncini_preziosi" Pattern: ^[A-Za-z0-9._*-]{2,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_seller": true,
  "detailed_ratings": [
    {
      "average": 4.7,
      "count": 3825,
      "label": "Descripción precisa"
    }
  ],
  "display_name": "MRSTOCKPLANET",
  "feedback_score": 71976,
  "feedback_url": "https://www.ebay.es/fdbk/feedback_profile/mrstockplanet",
  "followers": null,
  "followers_text": "14 mil seguidores",
  "items_sold": null,
  "items_sold_text": "271 mil artículos vendidos",
  "member_since": "Antigüedad del usuario: 15-Jul-15 en Italia",
  "observed_at_ms": 1798473109423,
  "positive_feedback_text": "Votos positivos (últimos 12 meses): 98,3%",
  "positive_percent": 98.3,
  "profile_url": "https://www.ebay.es/usr/mrstockplanet",
  "ratings": {
    "negative": {
      "one_month": 42,
      "six_months": 203,
      "twelve_months": 308
    },
    "neutral": {
      "one_month": 27,
      "six_months": 123,
      "twelve_months": 214
    },
    "positive": {
      "one_month": 3409,
      "six_months": 13371,
      "twelve_months": 19187
    }
  },
  "store_url": "https://stores.ebay.es/phonevillages",
  "top_rated": true,
  "username": "mrstockplanet"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `business_seller` | Boolean flag indicating whether the account is registered as a commercial business seller. |
| `feedback_score` | The overall count of positive feedback adjustments received by the member over the lifetime of the account. |
| `positive_percent` | The percentage of positive ratings calculated over the preceding 12 months, formatted as a float. |
| `top_rated` | Boolean indicating whether the seller holds eBay's top-rated seller badge. |
| `detailed_ratings[].label` | The specific metric evaluated, such as shipping speed, shipping charges, or item description accuracy. |
| `detailed_ratings[].average` | The average rating score out of 5.0 for the specified metric. |
| `ratings.positive.twelve_months` | The total count of positive feedback ratings received within the last twelve months. |
| `ratings.negative.one_month` | The total count of negative feedback ratings received within the past thirty days. |
| `items_sold_text` | A localized Spanish string indicating the estimated lifetime item sales volume. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the profile data was extracted. |

### Notes

- The `username` parameter must be an eBay user ID between 2 and 64 characters matching the regex `^[A-Za-z0-9._*-]{2,64}$`.
- Numeric counters for `followers` and `items_sold` may return `null`; the localized text representations in `followers_text` and `items_sold_text` should be parsed as fallbacks.
- You can discover seller usernames by extracting them from listing metadata returned by [ebay-es/listing](listing.md) or query results from [ebay-es/search](search.md).
- Data comes from eBay Spain listings and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ebay-es/seller-profile.json`](../../../catalog/models/ebay-es/seller-profile.json) · Store page: https://www.sandbase.ai/model/ebay-es/seller-profile
