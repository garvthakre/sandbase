# OfferUp Seller Listings API: pricing, parameters and code examples

`offerup/seller-listings` · data API · OfferUp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/offerup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=offerup%2Fseller-listings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See everything a seller found through `listing` or `seller` currently offers; pass `continuation` back to page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fseller-listings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=offerup%2Fseller-listings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "offerup/seller-listings", "user_id": "166215742"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('offerup/seller-listings', {'user_id': '166215742'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("offerup/seller-listings", {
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
	result, err := c.Run(ctx, "offerup/seller-listings", sandbase.Params{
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

Same call via the path form: `POST /v1/api/offerup/seller-listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Listings per page.  |
| `user_id` | string | yes | Numeric OfferUp user id. Pattern: ^[0-9]{1,12}$.  |
| `continuation` | string |  | Opaque `continuation` from the previous page for the same user.  |

## Details

This API retrieves a paginated list of active and past listings posted by a specific OfferUp seller using their numeric user ID. Each listing record includes basic item attributes such as title, price, location, status, and item identifiers. It requires a valid `user_id` and accepts optional parameters for result limits and pagination cursors.

### Use cases

- Retrieve all items currently or previously offered by a seller discovered via [offerup/seller](seller.md).
- Collect `listing_id` values from a seller's catalog to fetch full item details using [offerup/listing](listing.md).
- Monitor inventory changes or newly posted listings for specific sellers over time.
- Audit a seller's past transaction history by tracking items marked as sold.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/offerup/seller-listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "166215742"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque `continuation` from the previous page for the same user. |
| `limit` | number | No | Listings per page. |
| `user_id` | string | Yes | Numeric OfferUp user id. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "count": 1,
  "currency": "USD",
  "listings": [
    {
      "image_url": "https://images.offerup.com/ezTpqXWmGATB67AwD4agDt3I4Zs=/250x250/d255/d255e7f39fbb47a1bed9ed8acbf8b9e8.jpg",
      "is_removed": false,
      "item_id": "1873891084",
      "listing_id": "1401511d-1928-3dcd-90f0-bec2f95c0bb1",
      "location_name": "Woodinville, WA",
      "post_date": "2026-12-26T21:14:00.604+00:00",
      "price": "0",
      "price_amount": 0,
      "state": "SOLD",
      "title": "Wood Gun Rifle Cabinet",
      "url": "https://offerup.com/item/detail/1401511d-1928-3dcd-90f0-bec2f95c0bb1",
      "vehicle_miles": null
    }
  ],
  "observed_at_ms": 1798474077126,
  "url": "https://offerup.com/p/166215742",
  "user_id": "166215742"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `user_id` | The numeric identifier of the OfferUp seller whose listings are being returned. |
| `continuation` | An opaque token passed to subsequent requests to retrieve the next page of listings, or null if on the last page. |
| `count` | The number of listings returned in the current response page. |
| `listings[].listing_id` | The unique UUID assigned to the listing, used to look up full item details. |
| `listings[].item_id` | The numeric identifier for the item as a string. |
| `listings[].title` | The headline title of the listing provided by the seller. |
| `listings[].price_amount` | The listing price represented as a numeric value in USD. |
| `listings[].state` | The current availability status of the item, such as SOLD. |
| `listings[].post_date` | The ISO 8601 timestamp with timezone offset indicating when the item was listed. |
| `listings[].location_name` | The city and state where the listed item is located. |

### Notes

- The `user_id` must be a numeric string matching the pattern `^[0-9]{1,12}$`.
- Pagination is handled via the `continuation` string token; pass it directly into the next request alongside `user_id`.
- If a user profile does not exist or has been deactivated, the API returns a `not_found` error rather than an empty listing array.
- Use the returned `listing_id` with [offerup/listing](listing.md) to retrieve complete item details such as description and seller messaging capabilities.
- Data comes from OfferUp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/offerup/seller-listings.json`](../../../catalog/models/offerup/seller-listings.json) · Store page: https://www.sandbase.ai/model/offerup/seller-listings
