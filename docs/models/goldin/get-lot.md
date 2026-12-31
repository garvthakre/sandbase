# Goldin Lot Details API: pricing, parameters and code examples

`goldin/get-lot` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Fget-lot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_lots, or with a pasted goldin.co/item/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-lot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-lot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/get-lot", "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/get-lot', {'lot_id': '202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/get-lot", {
  "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"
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
	result, err := c.Run(ctx, "goldin/get-lot", sandbase.Params{
		"lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/get-lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A goldin.co/item/{meta_slug} or /fixed-price/item/{meta_slug} URL.  |
| `lot_id` | string |  | Goldin lot id, e.g. 202610-0221-0917-28c3cba0-7054-4257-871d-be2760337171. Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `meta_slug` | string |  | The lot's URL slug, e.g. 1993-94-topps-finest-refractors-1-michael-jordan-bgs-gem-mint-9-5yhfzl. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,250}$.  |
| `serial_number` | string |  | Goldin item serial number, e.g. SF0000451415. Pattern: ^[A-Za-z0-9_-]{1,40}$.  |

## Details

The Goldin Get Lot API returns the complete details of a single collectible lot from Goldin. It provides lot metadata, item grading, current and final prices, bid metrics, high-resolution images, and auction association. Requests accept a Goldin lot ID, URL slug, serial number, or full goldin.co item URL as the identifier.

### Use cases

- Fetch detailed metadata and image URLs for a lot discovered through search results.
- Parse item properties and final sale amounts from a pasted goldin.co item URL.
- Monitor live bidding metrics including view counts, current price, and total bids for an ongoing auction lot.
- Verify professional grading certification details like grading company and certification number for a specific card or memorabilia piece.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/get-lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lot_id` | string | No | Goldin lot id, e.g. 202610-0221-0917-28c3cba0-7054-4257-871d-be2760337171. Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `meta_slug` | string | No | The lot's URL slug, e.g. 1993-94-topps-finest-refractors-1-michael-jordan-bgs-gem-mint-9-5yhfzl. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,250}$. |
| `serial_number` | string | No | Goldin item serial number, e.g. SF0000451415. Pattern: ^[A-Za-z0-9_-]{1,40}$. |
| `url` | string | No | A goldin.co/item/{meta_slug} or /fixed-price/item/{meta_slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allow_offers": null,
  "auction_id": "202512-1918-3018-925819e2-7bfc-4e60-a624-05d1e2f2d4a3",
  "auction_title": "2026 Pokémon & TCG Auction Featuring Logan Paul's Pikachu Illustrator",
  "auction_type": "Elite",
  "buyer_premium_percent": 24,
  "category": "As Seen On Netflix King of Collectibles: The Goldin Touch",
  "cert_number": "23000982",
  "created_at": "2025-08-05T14:29:04.540924",
  "currency": "USD",
  "current_price": 13300000,
  "description_html": "<iframe class=\"ql-video\" frameborder=\"0\" allowfullscreen=\"true\" src=\"https://www.youtube.com/embed/s1T3VVSipQE\" width=\"100%\" style=\"aspect-ratio: auto 16 / 9...",
  "end_timestamp": "2026-02-16T06:14:45Z",
  "extended_bidding_duration": 30,
  "final_price": 13300000,
  "grade": null,
  "grading_company": "PSA",
  "images": [
    "https://d2tt46f3mh26nl.cloudfront.net/public/Lots/202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354/GHQ102774481__a4c20a09-9f53-453c-8733-ca6893db32fc@1x"
  ],
  "item_type": "Single Cards",
  "lot_id": "202508-0514-2904-bc78348b-4f91-4563-96d0-75c513529354",
  "lot_number": 1,
  "meta_slug": "logan-paul-personally-owned-1998-pokemon-japanese-corocoro-promo-raretua0w",
  "min_bid_price": 500000,
  "next_lot": null,
  "number_of_bids": 97,
  "number_of_views": 6105769,
  "observed_at_ms": 1798477410990,
  "previous_lot": null,
  "recent_bid_timestamp": "2026-02-16T05:44:45.981978",
  "reserve_amount": 0,
  "serial_number": "GHQ10277448",
  "sold_at": null,
  "start_timestamp": "2026-01-06T01:00:00Z",
  "status": "Completed_Sold",
  "sub_category": "Pokemon",
  "title": "Logan Paul's World-Record-Holding Pikachu Illustrator as Seen on King of Collectibles: The Goldin Touch - PSA GEM MT 10 - Pop 1 - Includes Custom Diamond Nec...",
  "url": "https://goldin.co/item/logan-paul-personally-owned-1998-pokemon-japanese-corocoro-promo-raretua0w",
  "vaultable": true,
  "views_last_day": 1249,
  "year": 1998
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lot_id` | Unique string identifier assigned to the lot by Goldin. |
| `title` | Full title describing the collectible item and its attributes. |
| `status` | Current auction lifecycle state of the lot, such as Completed_Sold. |
| `current_price` | Current price of the lot as an integer in USD. |
| `final_price` | Final closing price of the lot as an integer in USD. |
| `number_of_bids` | Total count of bids placed on the lot. |
| `grading_company` | Authentication or grading organization that evaluated the item, such as PSA. |
| `cert_number` | Certificate or serial number issued by the grading authority. |
| `images[]` | Direct URLs to item images hosted on CloudFront. |
| `buyer_premium_percent` | Percentage added on top of the hammer price charged to the buyer. |

### Notes

- A lot can be queried using any one of four parameters: `lot_id`, `meta_slug`, `serial_number`, or a full goldin.co item `url`.
- Prices such as `current_price`, `final_price`, and `min_bid_price` are reported as whole integers in USD.
- To retrieve multiple lots by keyword or category filters prior to fetching individual lot details, use [goldin/search-lots](search-lots.md).
- To see the individual bids placed on an item over time, pass the lot identifier to [goldin/get-bid-history](get-bid-history.md).
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/get-lot.json`](../../../catalog/models/goldin/get-lot.json) · Store page: https://www.sandbase.ai/model/goldin/get-lot
