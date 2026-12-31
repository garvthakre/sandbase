# mydealz Deal Details API: pricing, parameters and code examples

`mydealz-de/get-deal` · data API · mydealz · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mydealz.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mydealz-de%2Fget-deal#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_deals or search_deals, or when the user pastes a mydealz deal URL, to read the description, check the code or whether it expired.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fget-deal#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mydealz-de%2Fget-deal#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mydealz-de/get-deal", "deal_id": "2903022"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mydealz-de/get-deal', {'deal_id': '2903022'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mydealz-de/get-deal", {
  "deal_id": "2903022"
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
	result, err := c.Run(ctx, "mydealz-de/get-deal", sandbase.Params{
		"deal_id": "2903022",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mydealz-de/get-deal` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A mydealz.de /deals/<title>-<id> (or /gutscheine/, /diskussion/) thread URL.  |
| `deal_id` | string |  | Thread id, e.g. 2866857. Pattern: ^[1-9][0-9]*$.  |

## Details

This API retrieves full details for a single mydealz thread, including price, merchant data, voucher codes, community voting temperature, and expiration status. Requests require either a numeric thread ID or a valid mydealz thread URL.

### Use cases

- Fetch complete deal descriptions and voucher codes after discovering thread IDs via search or list endpoints.
- Check whether a specific deal has expired before displaying it to users or sending price alerts.
- Parse user-pasted mydealz URLs to extract deal pricing, merchant info, and outbound affiliate links.
- Monitor community engagement metrics like voting temperature and comment counts for trending items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mydealz-de/get-deal" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"deal_id": "2903022"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `deal_id` | string | No | Thread id, e.g. 2866857. Pattern: ^[1-9][0-9]*$. |
| `url` | string | No | A mydealz.de /deals/<title>-<id> (or /gutscheine/, /diskussion/) thread URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "enuri",
  "comment_count": 1,
  "deal_id": "2903022",
  "description": "Bei Alibaba bekommt ihr den Keyestudio Smart Little Turtle Robot V3.0 aktuell als Neukunde für 38,80 € inklusive Versand.\nDer nächstbeste Preis liegt bei etw...",
  "discount_percent": null,
  "ends_at": null,
  "group": {
    "name": "Elektronik",
    "slug": "elektronik"
  },
  "groups": [
    {
      "name": "Elektronik",
      "slug": "elektronik"
    }
  ],
  "image_url": "https://static.mydealz.de/threads/raw/ZHfvP/2903022_1/re/300x300/qt/60/2903022_1.jpg",
  "is_expired": false,
  "is_hot": true,
  "is_local": false,
  "link_host": "www.alibaba.com",
  "merchant": {
    "id": "4337",
    "name": "Alibaba",
    "slug": "german-alibaba-com"
  },
  "next_best_price": 56.12,
  "observed_at_ms": 1798478556283,
  "posted_at": "2026-12-28T14:23:45Z",
  "price": 38.8,
  "share_url": "https://www.mydealz.de/share-deal/2903022",
  "shipping_free": false,
  "shipping_price": null,
  "starts_at": null,
  "status": "Activated",
  "temperature": 124.92,
  "temperature_level": "Hot2",
  "title": "Keyestudio Smart Little Turtle Robot V3.0: STEM-Roboterbausatz für Arduino mit Bluetooth, Ultraschallsensor, App- & IR-Steuerung | Neukunden",
  "type": "deal",
  "updated_at": "2026-12-28T14:31:32Z",
  "url": "https://www.mydealz.de/deals/keyestudio-smart-little-turtle-robot-v30-arduino-stem-bausatz-mit-bluetooth-ultraschallsensor-app-ir-steuerung-ohne-loten-neukun...",
  "visit_url": "https://www.mydealz.de/visit/threadmain/2903022",
  "voucher_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `deal_id` | Unique numeric identifier for the mydealz thread as a string. |
| `title` | Full headline of the posted deal. |
| `price` | Current offer price formatted as a floating-point number, typically in Euros. |
| `next_best_price` | Comparison reference price from other merchants as a float, or null if unavailable. |
| `is_expired` | Boolean flag indicating whether the deal is marked as expired. |
| `temperature` | Community voting score as a floating-point degree value. |
| `merchant.name` | Display name of the retailer selling the product. |
| `visit_url` | Outbound redirect URL leading to the merchant offer page. |
| `voucher_code` | Coupon or promo code required to get the deal price, or null if none is needed. |
| `posted_at` | Timestamp when the deal thread was published, in ISO 8601 UTC format. |

### Notes

- You can identify the thread using either a positive integer string in `deal_id` or a full mydealz URL in `url`.
- To discover thread IDs to look up, use [mydealz-de/list-deals](list-deals.md) or [mydealz-de/search-deals](search-deals.md).
- Fields such as `discount_percent`, `voucher_code`, `starts_at`, and `ends_at` return null when not specified by the poster or merchant.
- Data comes from mydealz and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mydealz-de/get-deal.json`](../../../catalog/models/mydealz-de/get-deal.json) · Store page: https://www.sandbase.ai/model/mydealz-de/get-deal
