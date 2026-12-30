# OzBargain Store Coupons API: pricing, parameters and code examples

`ozbargain-com-au/store-coupons` · data API · OzBargain · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ozbargain.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ozbargain-com-au%2Fstore-coupons#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For coupon codes, promo codes or recent deals at one Australian store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Fstore-coupons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ozbargain-com-au%2Fstore-coupons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ozbargain-com-au/store-coupons", "store": "amazon.com.au"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ozbargain-com-au/store-coupons', {'store': 'amazon.com.au'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ozbargain-com-au/store-coupons", {
  "store": "amazon.com.au"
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
	result, err := c.Run(ctx, "ozbargain-com-au/store-coupons", sandbase.Params{
		"store": "amazon.com.au",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ozbargain-com-au/store-coupons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An ozbargain.com.au/deals/<store> URL.  |
| `page` | number |  | 1-based page; OzBargain challenges pages past 9.  |
| `store` | string |  | Store slug as OzBargain uses it, normally the store domain without www: amazon.com.au, jbhifi.com.au, koorong.com.  |

## Details

This API retrieves active coupon codes and a paginated list of deals associated with a specific merchant on OzBargain. It accepts a store identifier, typically the store domain name, or a direct OzBargain store URL, alongside an optional page number. Responses include store metadata, active promotional codes with expiry dates, and individual deal listings.

### Use cases

- Monitor active discount codes and promotional campaigns for specific Australian retailers.
- Track recent discounts and price drops submitted for a competitor store.
- Build merchant deal feeds by aggregating coupon codes and current deal submissions.
- Detect whether merchant promotions are verified as editor picks or community-flagged as expired.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ozbargain-com-au/store-coupons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store": "amazon.com.au"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; OzBargain challenges pages past 9. |
| `store` | string | No | Store slug as OzBargain uses it, normally the store domain without www: amazon.com.au, jbhifi.com.au, koorong.com. |
| `url` | string | No | An ozbargain.com.au/deals/<store> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 220,
  "coupon_count": 5,
  "coupons": [
    {
      "code": "GET10GC",
      "description": "$10 Promo Credit on $250 Amazon Gift Card Spend in 1 Transaction",
      "editors_pick": true,
      "expires_on": "2026-12-31",
      "node_id": "989030",
      "source_url": "https://www.couponese.com/goto/c/217600"
    }
  ],
  "deals": [
    {
      "author": "Nayf3r105",
      "comment_count": null,
      "coupon_codes": [],
      "deal_url": "https://www.amazon.com.au/dp/B0GJTNZS4Z",
      "expired": false,
      "expiry": null,
      "image_url": "https://files.ozbargain.com.au/n/23/990923l.jpg?h=ca891a6a",
      "list_price": 599,
      "node_id": "990923",
      "posted_at_local": "2026-12-28T23:02",
      "price": 303.6,
      "section": "active",
      "store_domain": null,
      "store_name": "Amazon AU",
      "title": "[Prime] Philips Baristina Espresso Machine, 16 Bar $303.60 (RRP $599) Delivered @ Amazon AU",
      "url": "https://www.ozbargain.com.au/node/990923",
      "votes_neg": 0,
      "votes_pos": 8
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477325094,
  "page": 1,
  "store": {
    "name": "Amazon AU",
    "slug": "amazon.com.au",
    "url": "https://www.ozbargain.com.au/deals/amazon.com.au",
    "website": "www.amazon.com.au"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `coupons[].code` | The promotional voucher or coupon code to be used at checkout. |
| `coupons[].editors_pick` | A boolean indicating whether the coupon code is featured as an OzBargain editor's pick. |
| `coupons[].expires_on` | The expiration date of the coupon code formatted as YYYY-MM-DD. |
| `deals[].node_id` | The unique OzBargain post identifier for the deal listing. |
| `deals[].deal_url` | The outbound direct link to the product or deal on the merchant website. |
| `deals[].price` | The discounted price in local currency, or null if not explicitly parsed. |
| `deals[].posted_at_local` | The local submission timestamp formatted as an ISO-8601 string without a time zone offset. |
| `deals[].expired` | A boolean indicating whether the deal listing has been marked as expired. |
| `deals[].votes_pos` | The number of positive community votes the deal listing has received. |
| `next_page` | The 1-based index of the subsequent page of deals, or null if there are no further pages. |

### Notes

- The `store` parameter typically accepts the domain name without the www prefix, such as `amazon.com.au` or `jbhifi.com.au`.
- Pagination uses 1-based page indices, but upstream challenges typically restrict pagination beyond page 9.
- To retrieve full discussion comments and details for a specific post, pass the deal's `node_id` to [ozbargain-com-au/get-deal](get-deal.md).
- Data comes from OzBargain and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ozbargain-com-au/store-coupons.json`](../../../catalog/models/ozbargain-com-au/store-coupons.json) · Store page: https://www.sandbase.ai/model/ozbargain-com-au/store-coupons
