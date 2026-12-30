# Cars & Bids Search Auctions API: pricing, parameters and code examples

`carsandbids/search-auctions` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fsearch-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find auctions or past results; take `auctions[].id` into `auction` and `auction_comments`, `seller_username` into `user_profile`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsearch-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsearch-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/search-auctions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/search-auctions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/search-auctions", {});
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
	result, err := c.Run(ctx, "carsandbids/search-auctions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsandbids/search-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Site sort mode. Live: ending_soon (default), newly_listed, no_reserve, lowest_mileage, random. Closed: recently_ended (default), lowest_mileage, highest_mileage, lowest_price, highest_price. ending_soon and…  |
| `limit` | number |  | Results per page; the site caps at 100.  |
| `query` | string |  | Free-text search (make, model, trim, keywords), e.g. `Porsche 991 911`.  |
| `offset` | number |  | Zero-based offset for the next page; use `next_offset` from the previous result.  |
| `status` | string |  | `live` = auctions open now (site default), `closed` = past auctions (sold, sold after, reserve not met).  |
| `end_year` | number |  | Latest model year.  |
| `featured` | boolean |  | Only featured listings when true.  |
| `start_year` | number |  | Earliest model year.  |
| `transmission` | string |  | Transmission.  |

## Details

This API searches active and past Cars & Bids vehicle auctions based on text queries, model year ranges, transmission types, and featured status. It returns paginated summary cards including titles, pricing, mileage, auction end times, and seller identifiers. All requests are optional and default to retrieving live auctions sorted by ending soonest.

### Use cases

- Find active auctions for specific vehicle models to track current bidding activity.
- Retrieve historical closed sales data to analyze market values across model years.
- Filter listings by transmission type and no-reserve status to monitor specific enthusiast vehicles.
- Collect listing IDs and seller usernames to query detailed vehicle specs and seller profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/search-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_year` | number | No | Latest model year. |
| `featured` | boolean | No | Only featured listings when true. |
| `limit` | number | No | Results per page; the site caps at 100. |
| `offset` | number | No | Zero-based offset for the next page; use `next_offset` from the previous result. |
| `query` | string | No | Free-text search (make, model, trim, keywords), e.g. `Porsche 991 911`. |
| `sort` | string | No | Site sort mode. Live: ending_soon (default), newly_listed, no_reserve, lowest_mileage, random. Closed: recently_ended (default), lowest_mileage, highest_mileage, lowest_price, highest_price. ending_soon and recently_ended are the same site code (1). |
| `start_year` | number | No | Earliest model year. |
| `status` | string | No | `live` = auctions open now (site default), `closed` = past auctions (sold, sold after, reserve not met). |
| `transmission` | string | No | Transmission. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "auction_end": "2026-12-28T18:30:00.000+00:00",
      "current_bid": 130000,
      "featured": true,
      "featured_sub_title": "1 of 10 Built, 9k Miles",
      "has_inspection": false,
      "id": "rx1EZbVO",
      "is_notable": false,
      "location": "Armonk, NY 10504",
      "main_photo_url": "https://media.carsandbids.com/cdn-cgi/image/width=768,quality=70/9004500a220bf3a3d455d15ee052cf8c332606f8/photos/DodgeViperGTSAnodizedCarbonSpecialEdition201...",
      "mileage": "8,600 Miles",
      "no_reserve": false,
      "sale_amount": null,
      "seller_username": "Vipergtsta",
      "status": "live",
      "sub_title": "1 of 10 Built, 9k Miles, 6-Speed Manual, 8.4L V10 Power",
      "title": "2014 Dodge SRT Viper GTS TA Anodized Carbon Special Edition",
      "transmission": "manual",
      "transmission_code": 2,
      "url": "https://carsandbids.com/auctions/rx1EZbVO/2014-dodge-srt-viper-gts-ta-anodized-carbon-special-edition"
    }
  ],
  "count": 50,
  "currency": "USD",
  "next_offset": 50,
  "observed_at_ms": 1798474333518,
  "offset": 0,
  "query": null,
  "sort": "ending_soon",
  "status": "live",
  "total": 161
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].id` | Unique alphanumeric identifier for the auction listing. |
| `auctions[].title` | Full listing title including the vehicle year, make, model, and trim. |
| `auctions[].auction_end` | ISO 8601 timestamp representing when the auction closes. |
| `auctions[].current_bid` | Current highest bid amount in whole USD units for live auctions. |
| `auctions[].sale_amount` | Final sale price in USD for completed auctions, or null if the auction is still active or unsold. |
| `auctions[].mileage` | Odometer reading formatted as a string with unit label, such as '8,600 Miles'. |
| `auctions[].no_reserve` | Boolean flag indicating whether the auction is being sold without a reserve price. |
| `auctions[].seller_username` | Username of the member selling the vehicle. |
| `next_offset` | Zero-based offset integer to use in the offset parameter for retrieving the next page of results. |
| `total` | Total count of auctions matching the filter criteria across all pages. |

### Notes

- Pagination is handled via `offset` and `limit`, with `limit` capped at 100 listings per page; pass `next_offset` to fetch subsequent pages.
- Sort options depend on `status`: live auctions support options like `ending_soon` and `no_reserve`, while closed auctions accept options like `recently_ended` and `highest_price`.
- Use `auctions[].id` to retrieve comprehensive vehicle details via [carsandbids/auction](auction.md) or discussion threads via [carsandbids/auction-comments](auction-comments.md).
- Pass `seller_username` to [carsandbids/user-profile](user-profile.md) to look up account details and seller history.
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/search-auctions.json`](../../../catalog/models/carsandbids/search-auctions.json) · Store page: https://www.sandbase.ai/model/carsandbids/search-auctions
