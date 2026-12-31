# Christie's Auction Details API: pricing, parameters and code examples

`christies/get-auction` · data API · Christie's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/christie-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=christies%2Fget-auction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A known sale id (from search_lots `sale.sale_id`, get_lot `sale.sale_id`) or a christies.com/en/auction/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fget-auction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fget-auction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "christies/get-auction", "sale_id": "31033"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('christies/get-auction', {'sale_id': '31033'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("christies/get-auction", {
  "sale_id": "31033"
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
	result, err := c.Run(ctx, "christies/get-auction", sandbase.Params{
		"sale_id": "31033",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/christies/get-auction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A christies.com/<lang>/auction/... landing URL.  |
| `sale_id` | string |  | Numeric sale id of a live sale, e.g. 31033. Pattern: ^[0-9]{1,10}$.  |

## Details

This endpoint returns metadata for a single Christie's auction, including the sale dates, location, status, total lot count, and realized financial total for closed sales. It also returns available category facets and sort parameters for the sale. Requests require either a numeric sale ID or a Christie's auction landing URL.

### Use cases

- Checking the final realized total and completion status of a closed auction.
- Retrieving the saleroom code and scheduled start time for an upcoming live sale.
- Extracting available artist and category facet options before querying lots in the sale.
- Resolving a Christie's auction landing URL into a structured sale identifier and lot count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/christies/get-auction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sale_id": "31033"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `sale_id` | string | No | Numeric sale id of a live sale, e.g. 31033. Pattern: ^[0-9]{1,10}$. |
| `url` | string | No | A christies.com/<lang>/auction/... landing URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auction_total": {
    "amount": 28861568,
    "text": "USD 28,861,568"
  },
  "browse_url": "https://www.christies.com/en/auction/post-war-to-present-31033/browse-lots",
  "end_date": "2026-10-01T00:00Z",
  "event_type": "Sale",
  "event_type_label": "Live auction",
  "filter_groups": [
    {
      "count": 0,
      "display": "range",
      "high": 1856000,
      "id": "price",
      "low": 640,
      "options": [],
      "title": "Price"
    }
  ],
  "is_auction_over": true,
  "is_in_progress": false,
  "location": "NewYork",
  "lot_count": 230,
  "lots_on_christies_com": true,
  "observed_at_ms": 1798477411569,
  "sale_end_date_time": null,
  "sale_id": "31033",
  "sale_number": "24264",
  "sale_number_display": "24264",
  "sale_room_code": "NYR",
  "sale_start_date_time": "2026-10-01T10:00Z",
  "sessions": [],
  "sort_options": [
    {
      "id": "lotnumber",
      "label": "Lot number"
    }
  ],
  "start_date": "2026-10-01T00:00Z",
  "time_zone": "EDT",
  "title": "Post-War to Present",
  "url": "https://www.christies.com/en/auction/auction-31033"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The public title or theme of the auction sale. |
| `sale_id` | Unique numeric identifier for the auction as a string. |
| `is_auction_over` | Boolean indicating whether bidding has concluded for the auction. |
| `lot_count` | Total number of lots cataloged for the sale. |
| `sale_start_date_time` | Scheduled start date and time of the auction in ISO 8601 UTC format. |
| `sale_room_code` | Three-letter code for the saleroom location, such as NYR for New York. |
| `auction_total.amount` | Final total sales amount achieved across the auction as an integer. |
| `auction_total.text` | Formatted final sales total including the currency code and commas. |
| `filter_groups[].title` | Display title of an available facet group, such as Price or Item Category. |
| `sort_options[].id` | Identifier for a lot sorting mode, such as lotnumber or realisedprice_desc. |

### Notes

- Identify the sale by providing either a numeric `sale_id` (up to 10 digits) or a full Christie's `url`.
- This endpoint returns sale-level metadata only; use [christies/list-auction-lots](list-auction-lots.md) with the `sale_id` to fetch individual items.
- For auctions that have not completed, `auction_total` and `sale_end_date_time` may be null or omitted.
- Data comes from Christie's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/christies/get-auction.json`](../../../catalog/models/christies/get-auction.json) · Store page: https://www.sandbase.ai/model/christies/get-auction
