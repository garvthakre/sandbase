# hotukdeals Deal Details API: pricing, parameters and code examples

`hotukdeals/get-deal` · data API · hotukdeals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hotukdeals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hotukdeals%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_deals or search_deals, or when the user pastes a hotukdeals deal URL, to read the description, check the code or whether it expired.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hotukdeals%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hotukdeals/get-deal", "deal_id": "5076121"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hotukdeals/get-deal', {'deal_id': '5076121'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hotukdeals/get-deal", {
  "deal_id": "5076121"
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
	result, err := c.Run(ctx, "hotukdeals/get-deal", sandbase.Params{
		"deal_id": "5076121",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hotukdeals/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A hotukdeals.com /deals/<title>-<id> or /share-deal/<id> URL.  |
| `deal_id` | string |  | Thread id, e.g. 5028218. Pattern: ^[1-9][0-9]*$.  |

## Details

Retrieves comprehensive details for a single hotukdeals thread using either its numeric deal ID or its web URL. It returns thread content including title, pricing, merchant metadata, community voting metrics, voucher codes, and expiration status. Use this endpoint to inspect full deal data after finding candidates through listing or search queries.

### Use cases

- Verify whether a posted deal has expired before featuring it in an external price-tracking feed.
- Extract active voucher codes and delivery terms from user-submitted deal URLs.
- Fetch the full product description and original outbound retailer link for automated catalog syncs.
- Track community sentiment and upvote temperature for a specific deal over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hotukdeals/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"deal_id": "5076121"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deal_id` | string | No | Thread id, e.g. 5028218. Pattern: ^[1-9][0-9]*$. |
| `url` | string | No | A hotukdeals.com /deals/<title>-<id> or /share-deal/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "ZTS2023",
  "comment_count": 1,
  "deal_id": "5076121",
  "description": "Citizen Men’s Automatic Tsuyosa Watch, Sapphire Crystal, Yellow Dial, Model: NJ0150-56Z\nThe Citizen Men’s Automatic Tsuyosa Watch, available on Amazon for £1...",
  "discount_percent": null,
  "ends_at": null,
  "group": {
    "name": "Fashion & Accessories",
    "slug": "fashion"
  },
  "groups": [
    {
      "name": "Watch",
      "slug": "watch"
    }
  ],
  "image_url": "https://images.hotukdeals.com/threads/raw/AGUDF/5076121_1/re/300x300/qt/60/5076121_1.jpg",
  "is_expired": false,
  "is_hot": true,
  "is_local": false,
  "link_host": "www.amazon.co.uk",
  "merchant": {
    "id": "1650",
    "name": "Amazon",
    "slug": "amazon-uk"
  },
  "next_best_price": null,
  "observed_at_ms": 1798478595074,
  "posted_at": "2026-12-28T13:47:35Z",
  "price": 173.42,
  "share_url": "https://www.hotukdeals.com/share-deal/5076121",
  "shipping_free": true,
  "shipping_price": null,
  "starts_at": null,
  "status": "Activated",
  "temperature": 135.29,
  "temperature_level": "Hot2",
  "title": "Citizen Men’s Automatic Tsuyosa Watch, Sapphire Crystal, Yellow Dial, Model: NJ0150-56Z",
  "type": "deal",
  "updated_at": "2026-12-28T17:00:28Z",
  "url": "https://www.hotukdeals.com/deals/citizen-mens-automatic-tsuyosa-watch-sapphire-crystal-yellow-dial-model-nj0150-56z-5076121",
  "visit_url": "https://www.hotukdeals.com/visit/threadmain/5076121",
  "voucher_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deal_id` | Unique numeric string identifying the hotukdeals thread. |
| `price` | Current listed deal price as a decimal number. |
| `is_expired` | Boolean indicating whether the deal is marked as inactive or expired. |
| `temperature` | Community voting score represented as degrees of temperature. |
| `merchant.name` | Name of the retailer or retailer platform offering the item. |
| `voucher_code` | Promo or discount code required to obtain the price, or null if none is needed. |
| `groups[].slug` | URL-friendly identifier for each category or topic tag assigned to the thread. |
| `visit_url` | Outbound redirect URL leading to the merchant's product page. |
| `posted_at` | ISO 8601 timestamp representing when the thread was originally submitted. |

### Notes

- Provide either 'deal_id' (a positive integer string) or 'url' (a standard '/deals/<title>-<id>' or '/share-deal/<id>' path) to locate the thread.
- Pair this endpoint with [hotukdeals/search-deals](search-deals.md) or [hotukdeals/list-deals](list-deals.md) to obtain deal IDs for batch lookup workflows.
- Fields such as 'discount_percent', 'voucher_code', 'ends_at', and 'next_best_price' evaluate to null when not specified by the original poster.
- Data comes from hotukdeals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hotukdeals/get-deal.json`](../../../catalog/models/hotukdeals/get-deal.json) · Store page: https://www.sandbase.ai/model/hotukdeals/get-deal
