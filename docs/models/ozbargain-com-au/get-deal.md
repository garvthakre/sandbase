# OzBargain Deal Details API: pricing, parameters and code examples

`ozbargain-com-au/get-deal` · data API · OzBargain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ozbargain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ozbargain-com-au%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_deals or store_coupons, or when the user pastes an ozbargain.com.au/node/<id> URL, to get the coupon code, check whether a deal expired, or read its details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ozbargain-com-au/get-deal", "node_id": "990933"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ozbargain-com-au/get-deal', {'node_id': '990933'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ozbargain-com-au/get-deal", {
  "node_id": "990933"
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
	result, err := c.Run(ctx, "ozbargain-com-au/get-deal", sandbase.Params{
		"node_id": "990933",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ozbargain-com-au/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An ozbargain.com.au/node/<id> URL.  |
| `node_id` | string |  | OzBargain node id, e.g. 982471. Pattern: ^[1-9][0-9]*$.  |

## Details

Returns comprehensive details for a single OzBargain deal post, including title, description, external merchant link, coupon codes, vote counts, and expiration status. Requests require either a numeric `node_id` or an OzBargain deal page URL.

### Use cases

- Look up coupon codes and full descriptions for deal IDs discovered via [ozbargain-com-au/list-deals](list-deals.md).
- Check whether a specific deal has expired before sending users to the merchant website.
- Parse metadata, tags, and category info from an OzBargain node URL submitted by an end user.
- Track voting feedback and click counts for specific product promotions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ozbargain-com-au/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"node_id": "990933"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `node_id` | string | No | OzBargain node id, e.g. 982471. Pattern: ^[1-9][0-9]*$. |
| `url` | string | No | An ozbargain.com.au/node/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "RentFree",
  "category": {
    "name": "Gaming",
    "slug": "gaming"
  },
  "click_count": 319,
  "comment_count": null,
  "coupon_codes": [],
  "deal_url": "https://store.epicgames.com/p/alien-isolation",
  "description": "Next freebie from Epic games. As usual, available from 2am AEST.\nCheckout https://store.epicgames.com/purchase?offers=1-df37f065c3f14e…",
  "expired": false,
  "expiry": "30 Dec 3:00am",
  "image_url": "https://files.ozbargain.com.au/n/33/990933x.jpg?h=c19ecbb4",
  "list_price": null,
  "node_id": "990933",
  "observed_at_ms": 1798477320013,
  "posted_at_local": "2026-12-29T02:02",
  "price": null,
  "store_domain": "store.epicgames.com",
  "store_name": null,
  "stores": [
    {
      "name": "Epic Games",
      "slug": "epicgames.com"
    }
  ],
  "tags": [
    {
      "name": "Epic Store Game",
      "slug": "epic-store-game",
      "type": "tag"
    }
  ],
  "title": "[PC, Epic] Free - Alien: Isolation @ Epic Games",
  "url": "https://www.ozbargain.com.au/node/990933",
  "votes_neg": 0,
  "votes_pos": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `node_id` | The unique numeric identifier of the OzBargain deal post as a string. |
| `title` | The full headline of the deal post, including platform tags and pricing mentions. |
| `deal_url` | The external target URL pointing directly to the merchant deal or product page. |
| `expired` | Boolean flag indicating whether the deal is currently marked as expired on OzBargain. |
| `expiry` | The textual expiration date and time string posted for the deal, or null if unspecified. |
| `votes_pos` | Total count of positive community upvotes. |
| `votes_neg` | Total count of negative community downvotes. |
| `stores[].slug` | The URL slug for an associated merchant store. |

### Notes

- You can identify the target deal using either a numeric `node_id` or a full OzBargain URL via `url`.
- This endpoint is designed to provide full deal details following list queries from [ozbargain-com-au/list-deals](list-deals.md) or [ozbargain-com-au/store-coupons](store-coupons.md).
- Fields such as `price`, `list_price`, and `comment_count` return `null` if the data was not present in the post.
- Data comes from OzBargain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ozbargain-com-au/get-deal.json`](../../../catalog/models/ozbargain-com-au/get-deal.json) · Store page: https://www.sandbase.ai/model/ozbargain-com-au/get-deal
