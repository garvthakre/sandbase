# OfferUp Seller API: pricing, parameters and code examples

`offerup/seller` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Fseller#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Assess the seller behind a listing (`seller.user_id` from `listing`) before contacting them; use `seller_listings` for what they currently sell.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fseller#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fseller#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/seller", "user_id": "166215742"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/seller', {'user_id': '166215742'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/seller", {
  "user_id": "166215742"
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
	result, err := c.Run(ctx, "offerup/seller", sandbase.Params{
		"user_id": "166215742",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/offerup/seller` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An offerup.com/p/{user_id} profile URL.  |
| `user_id` | string |  | Numeric OfferUp user id (`seller.user_id` in `listing`, `ownerId` on the site), as a string or integer. Pattern: ^[0-9]{1,12}$.  |

## Details

The OfferUp Seller API returns public profile details for an OfferUp user, including ratings, transaction counts, verification badges, and business metadata. It accepts either a numeric user ID or a full OfferUp profile URL. Use this endpoint to evaluate a seller's credibility and account history.

### Use cases

- Verify a seller's reputation and average rating before initiating contact on a marketplace item.
- Screen for verified identity badges, email confirmation, and TruYou verification flags.
- Inspect commercial seller metadata such as business account status, physical address, and operating hours.
- Cross-reference user transaction history by comparing the total number of items sold against items purchased.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/seller" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "166215742"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | No | An offerup.com/p/{user_id} profile URL. |
| `user_id` | string | No | Numeric OfferUp user id (`seller.user_id` in `listing`, `ownerId` on the site), as a string or integer. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avatar_url": "https://d2fa3j67sd1nwo.cloudfront.net/images/default-avatar-small-v2.png",
  "badges": [
    {
      "icon_url": "https://d2fa3j67sd1nwo.cloudfront.net/images/app/morpho/email-verified-v2-ios-3x.png",
      "label": "Confirmed email"
    }
  ],
  "bio": null,
  "business_account_id": null,
  "date_joined": "2025-11-01T22:51:50Z",
  "followers": 0,
  "following": 0,
  "is_autos_dealer": false,
  "is_business_account": false,
  "is_premium": false,
  "is_sub_prime_dealer": false,
  "is_truyou_verified": null,
  "items_purchased": 0,
  "items_sold": 22,
  "last_active": "Active in the last day",
  "location_name": "Woodinville, WA",
  "name": "Jessica Gross",
  "not_active": false,
  "observed_at_ms": 1798477216778,
  "opening_hours": null,
  "public_location": null,
  "rating_attributes": [
    {
      "count": 7,
      "value": "Item as described"
    }
  ],
  "rating_average": 5,
  "rating_count": 9,
  "response_time": null,
  "url": "https://offerup.com/p/166215742",
  "user_id": "166215742",
  "website": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `user_id` | The unique numeric identifier for the OfferUp user as a string. |
| `name` | The public display name shown on the user's OfferUp profile. |
| `date_joined` | The account creation timestamp in ISO 8601 format. |
| `items_sold` | The total number of completed item sales recorded on the profile. |
| `rating_average` | The seller's average review score on a 5-point scale. |
| `rating_count` | The total number of reviews submitted for this user. |
| `rating_attributes[]` | Feedback tags awarded by buyers, containing the specific attribute value and its tally count. |
| `badges[]` | Verification credentials earned by the user, including the display label and icon image URL. |
| `is_business_account` | Boolean flag indicating whether the profile is designated as a commercial business entity. |
| `location_name` | The public city and state string associated with the user's account. |

### Notes

- Provide either `user_id` (a 1 to 12 digit numeric string) or a full profile `url` in the format `offerup.com/p/{user_id}`.
- To extract a seller ID from an item, check the `seller.user_id` field returned by [offerup/listing](listing.md).
- To view the active items currently posted by this user, pass their identifier to [offerup/seller-listings](seller-listings.md).
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/seller.json`](../../../catalog/models/offerup/seller.json) · Store page: https://www.sandbase.ai/model/offerup/seller
