# Goldin Search Lots API: pricing, parameters and code examples

`goldin/search-lots` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Fsearch-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find lots and their identifiers (lot_id, meta_slug, auction_id).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fsearch-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fsearch-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/search-lots"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/search-lots', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/search-lots", {});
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
	result, err := c.Run(ctx, "goldin/search-lots", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/search-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted goldin.co/buy URL; its search, page, sort, number_of_lots, show_only, Auctions and auction_type parameters are read. Cannot be combined with the other properties.  |
| `page` | number |  | 1-based page. Default 1.  |
| `sort` | string |  | Result order (the site's queryType; the labels on goldin.co/buy): Featured = Lowest Lot #, Highest_Bids = Highest Price, Lowest_Bids = Lowest Price, Most_Bids, Least_Bids, Most_Recent_Bids = Recent Bids,…  |
| `keyword` | string |  | Free-text query (Algolia). Omit to browse every lot in the selected scope.  |
| `category` | array |  | Category facet values as the site spells them, e.g. ["Sport"].  |
| `page_size` | number |  | Lots per page, 1-240 (the site offers 24, 48, 96, 240). Default 24.  |
| `sold_only` | boolean |  | Only completed, sold lots (show_only=Sold); current_price is then the hammer price. Default false.  |
| `auction_id` | string |  | Restrict to one auction (auction_id from list_auctions/get_auction, or fixed_price_marketplace). Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `sub_category` | array |  | Sub-category facet values, e.g. ["Basketball"].  |
| `marketplace_only` | boolean |  | Only fixed-price marketplace items (auctionType=Fixed_Price). Default false.  |

## Details

This API queries Goldin auction lots, fixed-price marketplace listings, and past sales. It accepts optional filters such as keywords, auction IDs, categories, sort orders, and sale statuses, or a raw site URL. Responses contain a paginated list of lots with item identifiers, bidding metadata, and aggregated facet counts.

### Use cases

- Search for active and historical sports cards or memorabilia by keyword.
- Retrieve all lot identifiers and details for a specific auction catalog using an auction ID.
- Track realized hammer prices for completed sales by enabling the sold-only filter.
- Browse fixed-price marketplace inventory sorted by price or date listed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/search-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | No | Restrict to one auction (auction_id from list_auctions/get_auction, or fixed_price_marketplace). Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `category` | array<string> | No | Category facet values as the site spells them, e.g. ["Sport"]. |
| `keyword` | string | No | Free-text query (Algolia). Omit to browse every lot in the selected scope. |
| `marketplace_only` | boolean | No | Only fixed-price marketplace items (auctionType=Fixed_Price). Default false. |
| `page` | number | No | 1-based page. Default 1. |
| `page_size` | number | No | Lots per page, 1-240 (the site offers 24, 48, 96, 240). Default 24. |
| `sold_only` | boolean | No | Only completed, sold lots (show_only=Sold); current_price is then the hammer price. Default false. |
| `sort` | string | No | Result order (the site's queryType; the labels on goldin.co/buy): Featured = Lowest Lot #, Highest_Bids = Highest Price, Lowest_Bids = Lowest Price, Most_Bids, Least_Bids, Most_Recent_Bids = Recent Bids, Ending_Soonest, Recently_Started = Newest Listed, Highest_Lot_Number, Most_Views. Default Featured. |
| `sub_category` | array<string> | No | Sub-category facet values, e.g. ["Basketball"]. |
| `url` | string | No | A pasted goldin.co/buy URL; its search, page, sort, number_of_lots, show_only, Auctions and auction_type parameters are read. Cannot be combined with the other properties. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": null,
  "category": [],
  "count": 24,
  "currency": "USD",
  "facets": [
    {
      "buckets": [],
      "title": "Allow Offers"
    }
  ],
  "index_name": "lots-prod-lot_number_asc",
  "keyword": null,
  "lots": [
    {
      "allow_offers": null,
      "auction_id": "202603-0420-4318-1974c66e-efe2-4ff2-9c16-e0df44a37496",
      "auction_type": "Weekly",
      "buyer_premium_percent": 22,
      "current_price": 2260,
      "end_timestamp": "2026-12-29T03:00:00Z",
      "final_price": null,
      "image_url": "https://d2tt46f3mh26nl.cloudfront.net/public/Lots/202612-1501-5700-2c7d2bbf-f17e-4964-8a04-9ff93790a8ff/1f4b3f42-9655-4772-9a8e-4ae4fac1efc5@1x",
      "lot_id": "202612-1501-5700-2c7d2bbf-f17e-4964-8a04-9ff93790a8ff",
      "lot_number": 1000,
      "meta_slug": "2022-skybox-marvel-masterpieces-battle-spectrum-red-gems-psa-graded-cor6jzo",
      "min_bid_price": 10,
      "number_of_bids": 36,
      "reserve_amount": 0,
      "sold_at": null,
      "start_timestamp": "2026-12-15T22:00:00Z",
      "status": "Live",
      "title": "2022 SkyBox Marvel Masterpieces Battle Spectrum Red Gems (#/50) Sequentially PSA-Graded Complete Set (15) - Featuring Captain America vs Red Skull, Iron Man ...",
      "url": "https://goldin.co/item/2022-skybox-marvel-masterpieces-battle-spectrum-red-gems-psa-graded-cor6jzo"
    }
  ],
  "marketplace_only": false,
  "next_page": 2,
  "observed_at_ms": 1798474393412,
  "page": 1,
  "page_size": 24,
  "sold_only": false,
  "sort": "Featured",
  "sub_category": [],
  "total": 6489
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of lots matching the search criteria across all pages. |
| `next_page` | The page number for the next page of results, or null if no further pages exist. |
| `facets[].title` | The name of the filter facet, such as Category or Auctions. |
| `facets[].buckets[].count` | The number of matching items available under the given facet key. |
| `lots[].lot_id` | The unique string identifier for the individual lot. |
| `lots[].auction_id` | The unique identifier of the auction hosting the lot. |
| `lots[].current_price` | The active high bid or final hammer price as an integer in USD. |
| `lots[].number_of_bids` | The total count of bids placed on the lot. |
| `lots[].end_timestamp` | The scheduled closing time for the lot formatted as an ISO 8601 UTC timestamp. |
| `lots[].status` | The current listing state, such as 'Live' for active auctions. |

### Notes

- Pagination is 1-based using `page` and `page_size`, where `page_size` accepts values between 1 and 240 (default is 24).
- Passing a `url` parameter extracts query parameters from a goldin.co/buy URL and cannot be combined with other request parameters.
- Use identifiers like `lot_id` or `meta_slug` with [goldin/get-lot](get-lot.md) to retrieve full lot details, or obtain auction IDs via [goldin/list-auctions](list-auctions.md).
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/search-lots.json`](../../../catalog/models/goldin/search-lots.json) · Store page: https://www.sandbase.ai/model/goldin/search-lots
