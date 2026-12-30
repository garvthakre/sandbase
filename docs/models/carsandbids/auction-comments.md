# Cars & Bids Auction Comments API: pricing, parameters and code examples

`carsandbids/auction-comments` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fauction-comments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Bid history (`filter: bids`) or the discussion for an auction id from `search_auctions` or `auction`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fauction-comments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fauction-comments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/auction-comments", "auction_id": "K1N4Qwxx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/auction-comments', {'auction_id': 'K1N4Qwxx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/auction-comments", {
  "auction_id": "K1N4Qwxx"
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
	result, err := c.Run(ctx, "carsandbids/auction-comments", sandbase.Params{
		"auction_id": "K1N4Qwxx",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsandbids/auction-comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Items per page.  |
| `filter` | string |  | all = comments and bids newest first (site filter 1), top = most upvoted (2), seller = seller comments (3), bids = bid history only (4).  |
| `after_id` | string |  | Cursor: `next_after_id` from the previous page (the id of its last item). Pattern: ^[A-Za-z0-9]{8}$.  |
| `auction_id` | string | yes | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$.  |

## Details

This API retrieves comments and bid records for a specific Cars & Bids auction listing. It requires an 8-character `auction_id` and supports filtering by all activity, top upvoted comments, seller comments, or bid history. Results are ordered newest first and use cursor-based pagination.

### Use cases

- Track bidding progression and price increments over the duration of an auction.
- Extract seller responses to questions regarding vehicle condition and history.
- Monitor community discussion and sentiment on high-interest collector vehicle listings.
- Identify verified bidders and frequent community participants by username and reputation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/auction-comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "K1N4Qwxx", "filter": "bids"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `after_id` | string | No | Cursor: `next_after_id` from the previous page (the id of its last item). Pattern: ^[A-Za-z0-9]{8}$. |
| `auction_id` | string | Yes | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$. |
| `filter` | string | No | all = comments and bids newest first (site filter 1), top = most upvoted (2), seller = seller comments (3), bids = bid history only (4). |
| `limit` | number | No | Items per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "K1N4Qwxx",
  "count": 20,
  "currency": "USD",
  "filter": "bids",
  "items": [
    {
      "amount": 93500,
      "attachments": [],
      "deleted_at": null,
      "edited_at": null,
      "flags": null,
      "id": "3gpM7nRK",
      "is_bidder": null,
      "is_seller": null,
      "is_staff": false,
      "pinned": false,
      "reply_to": null,
      "reputation": 13,
      "text": null,
      "timestamp": "2026-10-12T17:29:04.526+00:00",
      "type": "bid",
      "upvotes": 2,
      "user_id": "3oxbggxa",
      "username": "dm_dm_dm",
      "verified": true
    }
  ],
  "next_after_id": "KDnRzpp9",
  "observed_at_ms": 1798477443383
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | The 8-character identifier of the auction being queried. |
| `count` | The number of items returned in the current response page. |
| `currency` | The ISO currency code for all bid amounts in the auction, typically USD. |
| `filter` | The active filter applied to the results, such as 'bids', 'all', 'top', or 'seller'. |
| `items[].id` | An 8-character unique identifier for the comment or bid entry. |
| `items[].type` | The kind of record represented, such as 'bid' or comment. |
| `items[].amount` | The monetary value of the bid in whole currency units, or null for standard comments. |
| `items[].timestamp` | The ISO 8601 UTC timestamp recording when the comment or bid was submitted. |
| `items[].username` | The Cars & Bids display username of the author or bidder. |
| `next_after_id` | The cursor string to provide as `after_id` in subsequent requests to fetch the next page. |

### Notes

- Auction IDs can be retrieved from search results using [carsandbids/search-auctions](search-auctions.md) or from individual listing data via [carsandbids/auction](auction.md).
- Pagination is handled via cursors by passing the `next_after_id` value from the response into the `after_id` parameter of the next request.
- When `filter` is set to `bids`, the `amount` field contains the numeric offer and `text` is returned as null.
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/auction-comments.json`](../../../catalog/models/carsandbids/auction-comments.json) · Store page: https://www.sandbase.ai/model/carsandbids/auction-comments
