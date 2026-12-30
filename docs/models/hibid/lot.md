# HiBid Lot API: pricing, parameters and code examples

`hibid/lot` · data API · HiBid · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hibid.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hibid%2Flot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_lots`, or when given a hibid.com/lot/{id} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Flot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hibid%2Flot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hibid/lot", "lot_id": "318256200"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hibid/lot', {'lot_id': '318256200'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hibid/lot", {
  "lot_id": "318256200"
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
	result, err := c.Run(ctx, "hibid/lot", sandbase.Params{
		"lot_id": "318256200",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hibid/lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A lot page URL, https://hibid.com/lot/{id}/{slug}, with HiBid's region prefix (https://hibid.com/alberta/lot/{id}/{slug}) or on an auctioneer subdomain.  |
| `lot_id` | string |  | HiBid lot id (eventItemId), e.g. 318256200. Pattern: ^[0-9]{1,12}$.  |

## Details

The HiBid Lot API retrieves detailed information for a single auction lot, including its title, images, category taxonomy, and real-time bidding state. It also returns context about the hosting auction, such as terms, buyer's premium, shipping rules, and auctioneer details. Requests accept either a numeric lot ID or a full HiBid lot page URL.

### Use cases

- Display detailed lot pages with full image galleries, estimates, and lot descriptions.
- Track the current bidding state, high bid, and closure status of a specific item.
- Retrieve shipping instructions, buyer's premiums, and terms associated with a lot's auction.
- Hydrate detailed item views after obtaining lot IDs from search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hibid/lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "318256200"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_id` | string | No | HiBid lot id (eventItemId), e.g. 318256200. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A lot page URL, https://hibid.com/lot/{id}/{slug}, with HiBid's region prefix (https://hibid.com/alberta/lot/{id}/{slug}) or on an auctioneer subdomain. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction": {
    "auctioneer": {
      "city": "Leamington",
      "id": "136746",
      "name": "Legacy Auctions",
      "state": "ON",
      "website": "legacyauctionson.hibid.com"
    },
    "bid_close_at": "2026-11-22T07:00:00",
    "bid_open_at": "2026-08-20T19:00:00",
    "bid_type": "INTERNET_ONLY",
    "buyer_premium": "Buyers Premium 18%",
    "city": "Leamington",
    "currency": "CAD",
    "id": "770343",
    "lot_count": 74,
    "name": "Auction 210 Silver and Miscellaneous",
    "payment_info": "Due to fraudulent activity, we accept only E-Transfers for all winnings.",
    "shipping_and_pickup_info": "All shipping will be at the cost of the customer. Shipping will start at $25 depending on weight and distance in Canada.\u0013\r\n\r\nAll shipping to U.S.A. will incu...",
    "state": "ON",
    "terms_and_conditions": "Terms and Conditions\r\n\r\nAt Legacy, we thrive to bring you the best products at the price you choose. We are an online auction featuring various categories of...",
    "url": "https://hibid.com/catalog/770343",
    "zip": "N8H 1N8"
  },
  "category_path": [
    {
      "full_name": "Coins & Currency",
      "id": "40118",
      "name": "Coins & Currency",
      "parent_id": null,
      "url_path": "coins-and-currency"
    }
  ],
  "description": null,
  "estimate": null,
  "id": "318256200",
  "item_id": 13926,
  "lead": "1-1883 O USA MORGAN SILVER DOLLAR",
  "lot_number": "22",
  "navigator": null,
  "observed_at_ms": 1798477224257,
  "picture_count": 2,
  "pictures": [
    {
      "description": null,
      "thumbnail_url": "https://cdn.hibid.com/img.axd?id=8412513427&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=RlwW%2beyCFkIFIoi9u8bLkONZBsuB5ghk&h=200&w=200",
      "url": "https://cdn.hibid.com/img.axd?id=8412513427&wid=&rwl=false&p=&ext=&w=0&h=0&t=&lp=&c=true&wt=false&sz=MAX&checksum=RlwW%2beyCFkIFIoi9u8bLkONZBsuB5ghk"
    }
  ],
  "quantity": 1,
  "sale_order": 22,
  "shipping_offered": true,
  "state": {
    "bid_count": 0,
    "buy_now": 0,
    "high_bid": 0,
    "is_archived": true,
    "is_closed": true,
    "is_live": false,
    "min_bid": 0,
    "price_realized": 0,
    "price_realized_message": null,
    "reserve_satisfied": true,
    "show_reserve_status": false,
    "status": "CLOSED",
    "time_left_seconds": 0
  },
  "url": "https://hibid.com/lot/318256200"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique identifier for the lot as a string of up to 12 digits. |
| `lead` | The primary title or lead headline describing the lot item. |
| `category_path[].name` | The display name for a specific tier within the lot's category hierarchy. |
| `pictures[].url` | The direct web address to the full-size image of the lot item. |
| `state.status` | The current bidding status string of the lot, such as CLOSED. |
| `state.high_bid` | The current or closing highest bid amount placed on the lot in the auction currency. |
| `auction.id` | The identifier of the parent auction event hosting this lot. |
| `auction.currency` | The 3-letter currency code used for bids and premiums, such as CAD or USD. |
| `auction.buyer_premium` | A string describing the auctioneer's buyer's premium policy applied on top of winning bids. |
| `shipping_offered` | A boolean indicating whether the auctioneer offers shipping services for this lot. |

### Notes

- Provide either `lot_id` matching `^[0-9]{1,12}$` or a full lot `url` from hibid.com or an auctioneer subdomain.
- Use [hibid/search-lots](search-lots.md) to discover lot IDs across catalogs before requesting individual lot details.
- For the complete bid history of an active or concluded lot, use [hibid/lot-bids](lot-bids.md).
- Data comes from HiBid and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hibid/lot.json`](../../../catalog/models/hibid/lot.json) · Store page: https://www.sandbase.ai/model/hibid/lot
