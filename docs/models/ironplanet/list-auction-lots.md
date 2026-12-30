# IronPlanet List Auction Lots API: pricing, parameters and code examples

`ironplanet/list-auction-lots` · data API · IronPlanet · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ironplanet.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ironplanet%2Flist-auction-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the lots of an auction found with `list_upcoming_auctions`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-auction-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ironplanet%2Flist-auction-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ironplanet/list-auction-lots", "sale_group_id": 117340}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ironplanet/list-auction-lots', {'sale_group_id': 117340})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ironplanet/list-auction-lots", {
  "sale_group_id": 117340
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
	result, err := c.Run(ctx, "ironplanet/list-auction-lots", sandbase.Params{
		"sale_group_id": 117340,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ironplanet/list-auction-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a pasted auction URL: https://www.ironplanet.com/jsp/s/auction.ips?msg=117083 or /jsp/auction/auction_info.jsp?groupId=117083.  |
| `sort` | string |  | Sort key as the site encodes it: `bm asc` Best Match, `p asc`/`p desc` price, `d asc` closest to the exit IP (not reproducible), `ad asc`/`ad desc` ending sooner/later, `yr desc` year (newest first).  |
| `realm_id` | number |  | Alternatively a realm (1 IronPlanet, 21 TruckPlanet, 22 GovPlanet, ...; see `list_upcoming_auctions`): lists the lots of its soonest upcoming auction. Ignored when `sale_group_id` or `url` is given.  |
| `page_size` | number |  | Items per page (`prows`).  |
| `continuation` | string |  | Continuation cursor: the `next_offset` of the previous page as a decimal string. Pattern: ^[0-9]{1,7}$.  |
| `sale_group_id` | number |  | Sale group id from `list_upcoming_auctions` (`sale_group_id`).  |

## Details

Returns a paginated list of equipment lots featured in a specific IronPlanet online auction event. The endpoint requires an auction identifier, which can be provided via a sale group ID, a full auction URL, or a realm ID to target the soonest upcoming event.

### Use cases

- List all lots scheduled for an upcoming auction found via the auction schedule endpoint.
- Monitor live bids, reserve statuses, and opening prices for equipment in an active sale event.
- Extract location coordinates and inspection notes for fleet vehicles assigned to a regional auction.
- Track attendee engagement counts and total inventory volume across specific auction dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ironplanet/list-auction-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sale_group_id": 117340}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation cursor: the `next_offset` of the previous page as a decimal string. Pattern: ^[0-9]{1,7}$. |
| `page_size` | number | No | Items per page (`prows`). |
| `realm_id` | number | No | Alternatively a realm (1 IronPlanet, 21 TruckPlanet, 22 GovPlanet, ...; see `list_upcoming_auctions`): lists the lots of its soonest upcoming auction. Ignored when `sale_group_id` or `url` is given. |
| `sale_group_id` | number | No | Sale group id from `list_upcoming_auctions` (`sale_group_id`). |
| `sort` | string | No | Sort key as the site encodes it: `bm asc` Best Match, `p asc`/`p desc` price, `d asc` closest to the exit IP (not reproducible), `ad asc`/`ad desc` ending sooner/later, `yr desc` year (newest first). |
| `url` | string | No | Alternatively a pasted auction URL: https://www.ironplanet.com/jsp/s/auction.ips?msg=117083 or /jsp/auction/auction_info.jsp?groupId=117083. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attendees": 48665,
  "items": [
    {
      "bid_count": null,
      "bid_url": "https://www.ironplanet.com/jsp/equip/bidPage.jsp?equipId=13462649",
      "buy_it_now": false,
      "buy_it_now_text": null,
      "catalog_notes": null,
      "country_code": "USA",
      "currency": "USD",
      "equip_id": "13462649",
      "features": [
        "Cat C12 11.9 L Diesel 430 hp Engine"
      ],
      "ironclad_assurance": false,
      "latitude": 36.9406,
      "location": "Missouri",
      "longitude": -89.5948,
      "marketplace": "T",
      "marketplace_name": "TruckPlanet",
      "meter": "342,044 mi",
      "photo": "https://cdn.ironpla.net/i/19214/830/fdcc29db-9efa-4954-b8c2-6e66ee5b146e-nowater.jpg",
      "photo_large": "https://cdn.ironpla.net/i/19214/830/fdcc29db-9efa-4954-b8c2-6e66ee5b146e-full.jpg",
      "photo_thumb": "https://cdn.ironpla.net/i/19214/830/fdcc29db-9efa-4954-b8c2-6e66ee5b146e-small.jpg",
      "price_amount": 21000,
      "price_display": "US $21,000",
      "realm_id": 21,
      "registration_number": null,
      "sale_date": "Dec 28",
      "sale_format": "Online Auction",
      "seller_currency": "USD",
      "status_code": 30,
      "title": "1999 Palfinger PK24001 16310 lb Knuckle Boom on 2000 Kenworth T800 12x4 Flatbed Truck with Crane",
      "url": "https://www.ironplanet.com/for-sale/Flatbed-Trucks-1999-Palfinger-PK24001-16310-lb-Knuckle-Boom-on-2000-Kenworth-T800-12x4-Flatbed-Truck-with-Crane-Missouri/..."
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798477538590,
  "offset": 0,
  "page_size": 20,
  "sale_group_id": 117340,
  "source_url": "https://www.ironplanet.com/jsp/s/auction.ips?msg=117340&sm=0&prows=20",
  "title": "Equipment & Trucks Auction - Dec 28 2026",
  "total": 596
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sale_group_id` | The unique numerical identifier of the auction event. |
| `title` | The name and scheduled date of the auction event as a descriptive title. |
| `total` | The total number of equipment lots listed in the entire auction event. |
| `attendees` | The total number of registered users attending or watching the auction event. |
| `items[].equip_id` | The unique string identifier for the individual equipment listing. |
| `items[].title` | The descriptive make, model, and year title of the lot item. |
| `items[].price_amount` | The current bid or starting price amount as an integer. |
| `items[].location` | The state or region where the equipment is physically located. |
| `items[].ironclad_assurance` | A boolean indicating whether the item has been verified by the marketplace's equipment inspection guarantee. |
| `next_offset` | The integer record index to supply to the continuation parameter for retrieving the next page. |

### Notes

- Use `sale_group_id` values gathered from [ironplanet/list-upcoming-auctions](list-upcoming-auctions.md) to target specific auction catalogs.
- Pagination is handled by passing the `next_offset` value as a string into the `continuation` parameter.
- Requests for closed auction sale groups or invalid IDs will return a `not_found` error because the platform redirects finished auctions to past results pages.
- If `sale_group_id` and `url` are omitted, setting `realm_id` will default to loading lots from the earliest upcoming auction for that marketplace category.
- Data comes from IronPlanet and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ironplanet/list-auction-lots.json`](../../../catalog/models/ironplanet/list-auction-lots.json) · Store page: https://www.sandbase.ai/model/ironplanet/list-auction-lots
