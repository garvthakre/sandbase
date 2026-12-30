# Cars & Bids Similar Auctions API: pricing, parameters and code examples

`carsandbids/similar-auctions` · data API · Cars & Bids · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cars-bids.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsandbids%2Fsimilar-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Comparable listings and recent results for an auction id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsimilar-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsandbids%2Fsimilar-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsandbids/similar-auctions", "auction_id": "K1N4Qwxx"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsandbids/similar-auctions', {'auction_id': 'K1N4Qwxx'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsandbids/similar-auctions", {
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
	result, err := c.Run(ctx, "carsandbids/similar-auctions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/carsandbids/similar-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `auction_id` | string | yes | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$.  |

## Details

This API returns auction listings that Cars & Bids identifies as similar to a specified vehicle listing. It requires a single 8-character Cars & Bids auction ID as input.

### Use cases

- Display comparable vehicle listings alongside an active vehicle detail page.
- Estimate the market value of a car by checking current bids on similar active models.
- Track competitor inventory and recent sales results for specific sports car models.
- Recommend related enthusiast vehicle listings to users browsing a specific auction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsandbids/similar-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"auction_id": "K1N4Qwxx"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `auction_id` | string | Yes | 8-character Cars & Bids auction id, e.g. `K1N4Qwxx` (the segment after /auctions/ in a listing URL, and `id` in search results). Pattern: ^[A-Za-z0-9]{8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_id": "K1N4Qwxx",
  "auctions": [
    {
      "auction_end": "2026-12-28T19:21:00.000+00:00",
      "current_bid": 45000,
      "featured": false,
      "featured_sub_title": null,
      "has_inspection": false,
      "id": "rGaNApOd",
      "is_notable": false,
      "location": "Land O' Lakes, FL 33558",
      "main_photo_url": "https://media.carsandbids.com/cdn-cgi/image/width=768,quality=70/ee7f173e46ec801a48d1673c50f9cebaa1bf2854/photos/exterior/rGgG1DON-wqwIFK7/edit/XtvzB.jpg?t=1...",
      "mileage": "85,000 Miles",
      "no_reserve": false,
      "sale_amount": null,
      "seller_username": "slovelad",
      "status": "live",
      "sub_title": "3.4L Flat-6, BC Forged Wheels, Sharkwerks Exhaust",
      "title": "2016 Porsche 911 Carrera Coupe Black Edition",
      "transmission": "automatic",
      "transmission_code": 1,
      "url": "https://carsandbids.com/auctions/rGaNApOd/2016-porsche-911-carrera-coupe-black-edition"
    }
  ],
  "count": 10,
  "currency": "USD",
  "observed_at_ms": 1798474333315
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auction_id` | The 8-character identifier of the reference auction used in the request. |
| `auctions[].id` | The unique 8-character identifier for the similar auction listing. |
| `auctions[].title` | The year, make, model, and trim name of the listed vehicle. |
| `auctions[].current_bid` | The current highest bid amount in USD for an active auction. |
| `auctions[].sale_amount` | The final sale price in USD once completed, or null if the auction is still live or did not sell. |
| `auctions[].status` | The current state of the auction, such as live or closed. |
| `auctions[].auction_end` | The scheduled completion timestamp for the auction in ISO 8601 UTC format. |
| `auctions[].mileage` | The odometer reading formatted as a display string with units, such as 85,000 Miles. |
| `count` | The total number of similar auction items returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was recorded. |

### Notes

- The `auction_id` parameter must be an 8-character alphanumeric string found directly after `/auctions/` in a listing URL.
- Each auction item shares the same card structure returned by [carsandbids/search-auctions](search-auctions.md).
- Full details for any returned listing can be fetched using its `id` via [carsandbids/auction](auction.md).
- Data comes from Cars & Bids and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsandbids/similar-auctions.json`](../../../catalog/models/carsandbids/similar-auctions.json) · Store page: https://www.sandbase.ai/model/carsandbids/similar-auctions
