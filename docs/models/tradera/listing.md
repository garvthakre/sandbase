# Tradera Listing API: pricing, parameters and code examples

`tradera/listing` · data API · Tradera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tradera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradera%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one listing found with search or pasted as a tradera.com link: auction status, what it costs in total, and what shipping to one of the five countries costs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradera/listing", "listing_id": 406931570}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradera/listing', {'listing_id': 406931570})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradera/listing", {
  "listing_id": 406931570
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
	result, err := c.Run(ctx, "tradera/listing", sandbase.Params{
		"listing_id": 406931570,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradera/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tradera.com listing link, e.g. https://www.tradera.com/item/302393/763928650/lenovo-thinkpad-t560. Give url or listing_id, not both.  |
| `ship_to` | string |  | Country to price shipping and the buyer fee for: SE Sweden (default), NL Netherlands, DE Germany, DK Denmark, FR France. Tradera shows no prices for other countries, so they are refused. The language in url does not…  |
| `listing_id` | number |  | The long number in the listing link, e.g. 763928650.  |

## Details

The Tradera Listing API retrieves detailed information for a single Tradera item using either its listing ID or listing URL. It returns listing status, bid and pricing data in SEK, item descriptions, seller details, buyer protection fees, and shipping options. Requests can specify a target delivery country among Sweden, the Netherlands, Germany, Denmark, or France to calculate exact shipping rates.

### Use cases

- Verify the current bid count, next minimum bid, and auction status of an active item.
- Calculate the total purchase cost including shipping and buyer protection fees for a specific destination country.
- Extract historical sale prices and closing dates for ended listings up to four months old.
- Retrieve product descriptions, condition notes, and photo URLs for items discovered via [tradera/search](search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradera/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 406931570}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | The long number in the listing link, e.g. 763928650. |
| `ship_to` | string | No | Country to price shipping and the buyer fee for: SE Sweden (default), NL Netherlands, DE Germany, DK Denmark, FR France. Tradera shows no prices for other countries, so they are refused. The language in url does not set it. |
| `url` | string | No | A tradera.com listing link, e.g. https://www.tradera.com/item/302393/763928650/lenovo-thinkpad-t560. Give url or listing_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accepts_offers": null,
  "active": true,
  "attributes": [],
  "bid_count": 0,
  "buy_now_price_sek": 35,
  "buyer_protection": {
    "buy_now_fee_sek": 4,
    "buy_now_total_sek": 39,
    "current_bid_total_sek": null,
    "required": false
  },
  "category": "Övriga datortillbehör",
  "category_id": 340849,
  "condition": null,
  "currency": "SEK",
  "description": "Passar till Lenovo ThinkPad.\n1 påse med 1 st cap till din Lenovo ThinkPad.\nPassar bland annat:Lenovo Thinkpad T460S\nLenovo Thinkpad T460P\nLenovo Thinkpad P50...",
  "ends_at": "2044-12-27T04:09:00Z",
  "listing_id": 406931570,
  "listing_type": "shop_item",
  "next_bid_sek": null,
  "observed_at_ms": 1798476485799,
  "opening_bid_sek": null,
  "original_price_sek": null,
  "photos": [
    "https://img.tradera.net/images/952/359906952_b2eb3f8c-e186-4c83-ae0a-7305912dafb1.jpg"
  ],
  "price_sek": 35,
  "quantity": 39,
  "reserve_met": null,
  "seller": {
    "country": "SE",
    "name": "DCS-Graphics",
    "seller_id": 4440734,
    "type": "company"
  },
  "seller_updates": [],
  "shipping": {
    "options": [
      {
        "carrier": "Posten",
        "price_sek": 0
      }
    ],
    "pickup_available": false,
    "seller_sells_to": "international",
    "status": "priced",
    "to_country": "SE"
  },
  "sold_price_sek": null,
  "starts_at": "2020-07-05T16:39:51Z",
  "status": "active",
  "title": "1 st Lenovo Thinkpad trackpoint tip / cap",
  "url": "https://www.tradera.com/item/340849/406931570/1-st-lenovo-thinkpad-trackpoint-tip-cap"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The unique numerical identifier for the Tradera listing. |
| `status` | The current state of the listing, such as active, sold, or ended without a sale. |
| `price_sek` | The current item price in Swedish Krona (SEK). |
| `buyer_protection.buy_now_total_sek` | The total cost in SEK for an immediate purchase, including the item price and buyer protection fee. |
| `bid_count` | The total number of bids placed on the listing. |
| `ends_at` | The scheduled or actual end timestamp of the listing in ISO 8601 UTC format. |
| `seller.seller_id` | The unique numerical ID of the Tradera user or company selling the item. |
| `shipping.options[].carrier` | The name of the delivery carrier for a specified shipping option, such as Posten. |
| `shipping.options[].price_sek` | The cost of the shipping method to the destination country in SEK. |
| `photos[]` | An array of image URLs showing the listed item. |

### Notes

- Provide either `listing_id` or `url` in the request, but do not provide both.
- The `ship_to` parameter only accepts two-letter country codes for Sweden (SE), the Netherlands (NL), Germany (DE), Denmark (DK), and France (FR); all other country codes will be rejected.
- Historical listings remain accessible for retrieval for approximately four months after closing.
- Item IDs can be collected in bulk using [tradera/search](search.md) before querying individual details.
- Data comes from Tradera and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradera/listing.json`](../../../catalog/models/tradera/listing.json) · Store page: https://www.sandbase.ai/model/tradera/listing
