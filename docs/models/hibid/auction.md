# HiBid Auction API: pricing, parameters and code examples

`hibid/auction` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Fauction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_auctions` or `search_lots`, or when given a hibid.com/catalog/{id} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fauction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Fauction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/auction", "auction_id": "805737"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/auction', {'auction_id': '805737'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/auction", {
  "auction_id": "805737"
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
	result, err := c.Run(ctx, "hibid/auction", sandbase.Params{
		"auction_id": "805737",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A catalog page URL, https://hibid.com/catalog/{id}/{slug}, with HiBid's region prefix (https://hibid.com/alberta/catalog/{id}/{slug}) or on an auctioneer subdomain.  |
| `auction_id` | string |  | HiBid auction id (eventId), e.g. 770343. Pattern: ^[0-9]{1,12}$.  |

## Details

The HiBid Auction API returns comprehensive details for a specific auction event, including schedule dates, location, bidding rules, terms, accepted payment methods, and auctioneer contact information. It accepts either a numeric HiBid auction identifier or a direct catalog page URL.

### Use cases

- Inspect payment terms, buyer premium rates, and shipping policies before bidding.
- Retrieve bid open and close timestamps alongside tiered bid increment schedules.
- Extract the auctioneer's business contact information and physical venue address.
- Confirm auction status and total lot counts before fetching catalog items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "805737"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | No | HiBid auction id (eventId), e.g. 770343. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A catalog page URL, https://hibid.com/catalog/{id}/{slug}, with HiBid's region prefix (https://hibid.com/alberta/catalog/{id}/{slug}) or on an auctioneer subdomain. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "1560 Livingston Avenue Suite 104",
  "auction_notice": null,
  "auctioneer": {
    "address": "1560 Livingston Avenue Suite 104",
    "city": "West Saint Paul",
    "country": "United States",
    "id": "149605",
    "logo_url": null,
    "name": "Treasure Vault, Inc.",
    "phone": "+16513730468",
    "postal_code": "55118",
    "state": "MN",
    "url": "https://hibid.com/auctioneer/149605",
    "website": null
  },
  "bid_amount_type": "MAX_BIDDING",
  "bid_close_at": "2026-12-28T08:35:00",
  "bid_increments": [
    {
      "increment": 5,
      "up_to": 95
    }
  ],
  "bid_open_at": "2026-12-27T16:35:00",
  "bid_type": "INTERNET_ONLY",
  "bidding_notice": null,
  "buyer_premium": null,
  "buyer_premium_rate": 1,
  "cards_accepted": [
    "amex"
  ],
  "checkout_date_info": null,
  "city": "INDIANAPOLIS",
  "currency": "USD",
  "description": "Treasure Hunt for Gold, Collectible Coins and Authentic Meteorites..!   There are only 59 lots in this auction....!!!  Massive value hiding in the lots:  Low...",
  "event_date_begin": "2026-12-27T00:00:00",
  "event_date_end": "2026-12-28T00:00:00",
  "event_date_info": null,
  "hold_amount": 0,
  "id": "805737",
  "image_url": "https://cdn.hibid.com/img.axd?id=8488743692&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=%2fdRjMNgZ2y2ia%2fOPffpi2nQHZH6T%2bHh%2f",
  "lot_count": 59,
  "name": "12/28 MYSTERY LOT TREASURE HUNT  COINS METEORITES GOLD***A3",
  "observed_at_ms": 1798477219767,
  "open_lot_count": 14,
  "options": {
    "bidding": true,
    "catalog": true,
    "live_catalog": true,
    "preview": false,
    "registration": true,
    "shipping_type": "SHIPPING_OFFERED_ALL",
    "webcast": false
  },
  "payment_info": "your credit card will be charged after the auction closes",
  "preview_date_info": null,
  "registration_type": "CREDIT_CARD_EVERY_TIME",
  "shipping_and_pickup_info": "all lots will be shipped using the postal service, usually within one business day",
  "state": "IN",
  "status": "OPEN_LIVE_CATALOG",
  "terms_and_conditions": "Treasure Hunt for Gold, Collectible Coins and Authentic Meteorites..!   There are only 59 lots in this auction....!!!  Massive value hiding in the lots:  Low...",
  "url": "https://hibid.com/catalog/805737",
  "zip": "46218"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric string identifying the auction event. |
| `status` | Current state of the auction, such as OPEN_LIVE_CATALOG. |
| `bid_close_at` | ISO 8601 timestamp when auction bidding closes. |
| `bid_increments[].increment` | Amount added per bid step for bid amounts up to the corresponding up_to ceiling. |
| `lot_count` | Total number of lots listed in the auction catalog. |
| `open_lot_count` | Number of lots currently open for active bidding. |
| `cards_accepted[]` | Credit and debit card brand names accepted for registration and payment. |
| `options.shipping_type` | Shipping availability setting for the event, such as SHIPPING_OFFERED_ALL. |
| `auctioneer.name` | Full business or operating name of the auctioneer hosting the event. |

### Notes

- Requests require either `auction_id` (a numeric string of up to 12 digits) or a catalog `url` from hibid.com or an auctioneer subdomain.
- Fields such as `buyer_premium`, `preview_date_info`, and `checkout_date_info` return `null` when not configured by the auctioneer.
- To retrieve the individual items listed in this auction, pass the auction `id` to [hibid/search-lots](search-lots.md).
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/auction.json`](../../../catalog/models/hibid/auction.json) · Store page: https://www.sandbase.ai/model/hibid/auction
