# Goldin Auction Details API: pricing, parameters and code examples

`goldin/get-auction` · data API · Goldin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/goldin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=goldin%2Fget-auction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

With a pasted auction URL or a slug from list_auctions; then search_lots(auction_id=...) for the lots.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-auction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=goldin%2Fget-auction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "goldin/get-auction", "auction_slug": "weekly-auction-dec-2-dec-11nymoa"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('goldin/get-auction', {'auction_slug': 'weekly-auction-dec-2-dec-11nymoa'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("goldin/get-auction", {
  "auction_slug": "weekly-auction-dec-2-dec-11nymoa"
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
	result, err := c.Run(ctx, "goldin/get-auction", sandbase.Params{
		"auction_slug": "weekly-auction-dec-2-dec-11nymoa",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/goldin/get-auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A goldin.co/auction/{auction_slug} URL.  |
| `auction_slug` | string |  | e.g. 2026-weekly-auction-oct-6-oct-15pf3d4. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,250}$.  |

## Details

The Goldin Get Auction API returns metadata for a single auction event, including its internal ID, start and end timestamps, status, buyer premium, and total lot count. It accepts either an auction slug or a full goldin.co auction URL as the lookup identifier.

### Use cases

- Resolve a public auction URL into an internal auction_id to prepare queries for lot searches.
- Verify whether a specific auction has concluded or is actively in extended bidding.
- Retrieve buyer's premium rates to calculate true final costs on items within an auction event.
- Check the official start and end dates of a weekly or specialty catalog auction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/goldin/get-auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_slug": "weekly-auction-dec-2-dec-11nymoa"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_slug` | string | No | e.g. 2026-weekly-auction-oct-6-oct-15pf3d4. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,250}$. |
| `url` | string | No | A goldin.co/auction/{auction_slug} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "202412-0417-0001-a8ba7d0b-56b7-4a95-8efc-c8b2c7850068",
  "auction_slug": "weekly-auction-dec-2-dec-11nymoa",
  "auction_type": "Weekly",
  "buyer_premium_percent": 22,
  "description_html": null,
  "end_timestamp": "2025-12-12T03:00:00Z",
  "extended_bidding_duration": 30,
  "extended_bidding_status": "Not_Started",
  "image_url": "https://d2tt46f3mh26nl.cloudfront.net/public/Auctions/202412-0417-0001-a8ba7d0b-56b7-4a95-8efc-c8b2c7850068/WeeklyAuctionDec2__a12e417a-528e-457f-aac3-f7fa2c...",
  "lot_count": 0,
  "observed_at_ms": 1798477404210,
  "start_timestamp": "2025-12-02T22:00:00Z",
  "status": "Completed",
  "title": "Weekly Auction Dec 2 - Dec 11",
  "url": "https://goldin.co/auction/weekly-auction-dec-2-dec-11nymoa"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | Unique internal UUID string representing the auction event. |
| `auction_slug` | URL-friendly string identifier for the auction. |
| `auction_type` | Category or cadence of the auction event, such as 'Weekly'. |
| `buyer_premium_percent` | Additional fee charged to the buyer expressed as an integer percentage. |
| `end_timestamp` | Scheduled closing time of the auction in ISO 8601 UTC format. |
| `extended_bidding_duration` | Duration of extended bidding windows in minutes. |
| `lot_count` | Total number of lots included in the auction catalogue. |
| `status` | Current state of the auction event, such as 'Completed'. |
| `start_timestamp` | Scheduled opening time of the auction in ISO 8601 UTC format. |

### Notes

- Pass either `auction_slug` (up to 251 characters) or the full `url` parameter formatted as `https://goldin.co/auction/{auction_slug}`.
- Use the returned `auction_id` to query individual catalog items using [goldin/search-lots](search-lots.md).
- Auction slugs can be discovered in bulk using [goldin/list-auctions](list-auctions.md).
- Data comes from Goldin and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/goldin/get-auction.json`](../../../catalog/models/goldin/get-auction.json) · Store page: https://www.sandbase.ai/model/goldin/get-auction
