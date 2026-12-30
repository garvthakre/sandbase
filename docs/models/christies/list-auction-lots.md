# Christie's List Auction Lots API: pricing, parameters and code examples

`christies/list-auction-lots` · data API · Christie's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/christie-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=christies%2Flist-auction-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full catalogue or results of a sale whose sale_id, sale_number and sale_room_code you have (get_auction returns all three).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=christies%2Flist-auction-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=christies%2Flist-auction-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "christies/list-auction-lots", "sale_id": "31033", "sale_number": "24264", "sale_room_code": "NYR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('christies/list-auction-lots', {'sale_id': '31033', 'sale_number': '24264', 'sale_room_code': 'NYR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("christies/list-auction-lots", {
  "sale_id": "31033",
  "sale_number": "24264",
  "sale_room_code": "NYR"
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
	result, err := c.Run(ctx, "christies/list-auction-lots", sandbase.Params{
		"sale_id": "31033",
		"sale_number": "24264",
		"sale_room_code": "NYR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/christies/list-auction-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass `next_page` from the previous result.  |
| `sort` | string |  | Sort.  |
| `sale_id` | string | yes | Pattern: ^[0-9]{1,10}$.  |
| `language` | string |  | Site language for labels and formatted amounts (en verified with US context, fr with FR context).  |
| `sale_number` | string | yes | Pattern: ^[0-9]{1,10}$.  |
| `estimate_low` | number |  | Estimate low.  |
| `estimate_high` | number |  | Estimate high.  |
| `search_phrase` | string |  | Keyword within the sale.  |
| `sale_room_code` | string | yes | Pattern: ^[A-Z]{2,4}$.  |

## Details

Returns a paginated list of lots from a specific Christie's auction, including estimates, realized prices, lot descriptions, and imagery. The request requires the sale's sale_id, sale_number, and sale_room_code. Results can be filtered by estimate ranges or in-sale keywords and sorted by lot number or price.

### Use cases

- Retrieve the complete item catalogue for an upcoming auction sale.
- Extract realized hammer prices across an entire sale to analyze auction performance.
- Filter lots within a specific sale by keyword to find works by a particular artist.
- Monitor active lot statuses and withdrawals for a specific saleroom event.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/christies/list-auction-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sale_id": "31033", "sale_number": "24264", "sale_room_code": "NYR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `estimate_high` | number | No | Estimate high. |
| `estimate_low` | number | No | Estimate low. |
| `language` | string | No | Site language for labels and formatted amounts (en verified with US context, fr with FR context). |
| `page` | number | No | 1-based page; pass `next_page` from the previous result. |
| `sale_id` | string | Yes | Pattern: ^[0-9]{1,10}$. |
| `sale_number` | string | Yes | Pattern: ^[0-9]{1,10}$. |
| `sale_room_code` | string | Yes | Pattern: ^[A-Z]{2,4}$. |
| `search_phrase` | string | No | Keyword within the sale. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 84,
  "lots": [
    {
      "analytics_id": "24264.101",
      "consigner_information": "Everything Becomes Abstract: Works from an Esteemed Private Collection",
      "current_bid_text": null,
      "description_html": "ANNI ALBERS (1899-1994)<br> <i>Study for B</i><br> signed with the artist's initials 'AA' (lower left)<br> gouache, graphite and diazotype on graph paper mou...",
      "end_date": "2026-10-01T04:00Z",
      "estimate_high": 60000,
      "estimate_low": 40000,
      "estimate_on_request": false,
      "estimate_text": "USD 40,000 - 60,000",
      "estimate_visible": true,
      "event_type": "Sale",
      "image_url": "https://www.christies.com/img/lotimages/2026/NYR/2026_NYR_24264_0101_000(anni_albers_study_for_b011309).jpg?mode=max",
      "is_auction_over": true,
      "is_in_progress": false,
      "lot_number": "101",
      "lot_withdrawn": false,
      "object_id": "6605267",
      "price_on_request": false,
      "price_realised": 166400,
      "price_realised_text": "USD 166,400",
      "sale_number": "24264",
      "start_date": "2026-10-01T00:00Z",
      "title_primary": "ANNI ALBERS (1899-1994)",
      "title_secondary": "Study for B",
      "title_tertiary": null,
      "url": "https://www.christies.com/en/lot/lot-6605267?ldp_breadcrumb=back"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474402720,
  "page": 1,
  "page_size": 84,
  "sale_id": "31033",
  "sale_number": "24264",
  "sale_room_code": "NYR",
  "sort": "lotnumber",
  "total_lots": 230
}
```

### Response fields

| Field | Meaning |
|---|---|
| `lots[].object_id` | Unique identifier for the specific lot item. |
| `lots[].lot_number` | Catalogue lot number as a string. |
| `lots[].title_primary` | Primary title for the lot, typically identifying the artist or creator and their lifespan. |
| `lots[].estimate_low` | Low estimate for the lot in the sale's primary currency as a number. |
| `lots[].estimate_high` | High estimate for the lot in the sale's primary currency as a number. |
| `lots[].price_realised` | Final realized sale price including premium, or null if unsold or unavailable. |
| `lots[].is_auction_over` | Boolean indicating whether the auction event has concluded. |
| `lots[].image_url` | Direct URL to the main photograph of the lot. |
| `page` | Current 1-based page number of the returned result set. |
| `total_lots` | Total count of lots in the sale matching the query criteria. |

### Notes

- To obtain the required `sale_id`, `sale_number`, and `sale_room_code`, query [christies/get-auction](get-auction.md).
- Each page yields up to 84 lots; use the `next_page` value in the subsequent request to fetch the next page.
- Individual lot items can be examined in full detail using their `object_id` via christies/get-lot.
- Data comes from Christie's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/christies/list-auction-lots.json`](../../../catalog/models/christies/list-auction-lots.json) · Store page: https://www.sandbase.ai/model/christies/list-auction-lots
