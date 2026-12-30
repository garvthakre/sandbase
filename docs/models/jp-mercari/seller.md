# Mercari Japan Seller API: pricing, parameters and code examples

`jp-mercari/seller` · data API · Mercari Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jp-mercari%2Fseller#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Vet the seller behind a listing (seller_id from `search` or `item.seller.id`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fseller#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fseller#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jp-mercari/seller", "user_id": "869812187"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jp-mercari/seller', {'user_id': '869812187'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jp-mercari/seller", {
  "user_id": "869812187"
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
	result, err := c.Run(ctx, "jp-mercari/seller", sandbase.Params{
		"user_id": "869812187",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jp-mercari/seller` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `user_id` | string | yes | Numeric user id (869812187) or a https://jp.mercari.com/user/profile/{id} URL.  |

## Details

Returns public profile information for a Mercari Japan seller, including profile text, account age, listing totals, follower counts, and awarded platform badges. It requires either a numeric user ID or a full Mercari Japan profile URL.

### Use cases

- Verify seller reliability and historical rating scores before placing an order.
- Check seller verification status and platform-awarded badges such as high-rating designations.
- Filter out newly created or low-reputation accounts in automated buying workflows.
- Inspect seller shop bio text and packaging notes retrieved from listing details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jp-mercari/seller" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "869812187"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `user_id` | string | Yes | Numeric user id (869812187) or a https://jp.mercari.com/user/profile/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badges": [
    {
      "description": "直近の取引の評価がすべて「良かった」の出品者",
      "icon_url": "https://static.mercdn.net/images/badges/seller/highly_rated.png",
      "id": "10004",
      "name": "高評価"
    }
  ],
  "country": "JP",
  "created_at": "2020-08-06T12:02:45Z",
  "follower_count": 2,
  "following_count": 3,
  "introduction": "即購入OKです。\n発送方法を変更する場合があります。\n梱包材を再利用する場合があります。",
  "is_official": false,
  "is_organizational_user": false,
  "listings_count": 61,
  "name": "sora",
  "observed_at_ms": 1798473012172,
  "photo_url": "https://static.mercdn.net/members/resized/webp/869812187.jpg?1603524702",
  "rating_count": 92,
  "ratings": {
    "bad": 0,
    "good": 92,
    "normal": 0
  },
  "star_rating": 5,
  "url": "https://jp.mercari.com/user/profile/869812187",
  "user_id": "869812187"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `user_id` | The numeric unique identifier for the seller account as a string. |
| `name` | The display name chosen by the seller. |
| `created_at` | ISO 8601 UTC timestamp indicating when the seller account was registered. |
| `star_rating` | The seller's aggregate rating score, on a scale up to 5. |
| `ratings.good` | Total count of positive reviews received by the seller. |
| `listings_count` | The total number of items the seller currently has listed. |
| `follower_count` | Number of users currently following this seller. |
| `badges[].name` | The label of a platform-awarded achievement or seller status badge. |
| `is_official` | Boolean flag indicating whether the account is an officially verified brand or partner. |

### Notes

- The `user_id` parameter accepts both a raw numeric string like `"869812187"` or a full URL in the format `https://jp.mercari.com/user/profile/{id}`.
- Seller IDs can be extracted from search results or listing data via [jp-mercari/item](item.md).
- To view active listings from the retrieved profile, query [jp-mercari/seller-items](seller-items.md) using the returned `user_id`.
- Data comes from Mercari Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jp-mercari/seller.json`](../../../catalog/models/jp-mercari/seller.json) · Store page: https://www.sandbase.ai/model/jp-mercari/seller
