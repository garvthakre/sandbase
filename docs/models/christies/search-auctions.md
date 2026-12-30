# Christie's Search Auctions API: pricing, parameters and code examples

`christies/search-auctions` · data API · Christie's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/christie-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=christies%2Fsearch-auctions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a sale by name, collection or keyword; then get_auction with the returned `url` for its header and lot count.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fsearch-auctions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fsearch-auctions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "christies/search-auctions", "query": "art"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('christies/search-auctions', {'query': 'art'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("christies/search-auctions", {
  "query": "art"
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
	result, err := c.Run(ctx, "christies/search-auctions", sandbase.Params{
		"query": "art",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/christies/search-auctions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass `next_page` from the previous result.  |
| `sort` | string |  | Sort.  |
| `query` | string | yes | Query.  |
| `language` | string |  | Site language for labels and formatted amounts (en verified with US context, fr with FR context).  |

## Details

This API performs a keyword search over Christie's upcoming and in-progress auctions. It requires a search query and accepts optional parameters for language, sort order, and page number. It returns auction titles, schedules, physical viewing details, and URLs for matching sales.

### Use cases

- Find scheduled auctions by searching for an artist, category, or collection name.
- Obtain auction page URLs to fetch lot catalogs using the auction details endpoint.
- Look up in-person exhibition dates and physical showroom addresses for upcoming sales.
- Track forthcoming live and online auctions across specific cities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/christies/search-auctions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "art"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Site language for labels and formatted amounts (en verified with US context, fr with FR context). |
| `page` | number | No | 1-based page; pass `next_page` from the previous result. |
| `query` | string | Yes | Query. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "auctions": [
    {
      "cta_text": "Preview",
      "date_display": "9 June",
      "end_date": "2027-06-09T00:00:00",
      "image_url": "https://www.christies.com/img/SaleImages/PAR-25266-06092027-1.jpg",
      "is_active": true,
      "is_on_view": true,
      "location": "Paris",
      "month_group": "June 2027",
      "sale_number": "25266",
      "sale_total_text": null,
      "start_date": "2027-06-09T00:00:00",
      "status_text": null,
      "subtitle": "Live Auction 25266",
      "title": "Art d'Asie",
      "url": "https://www.christies.com/en/auction/art-d-asie-25266-par/",
      "viewings": [
        {
          "address": "9 Avenue Matignon Paris 75008",
          "viewing_times": [
            {
              "date": "5 Jun",
              "time": "10AM - 6PM"
            }
          ]
        }
      ]
    }
  ],
  "count": 20,
  "filter_groups": [
    {
      "count": 2,
      "display": "radio",
      "high": null,
      "id": "Availability",
      "low": null,
      "options": [
        {
          "coa_id": null,
          "count": 23,
          "id": "UpcomingSale",
          "label": "Upcoming"
        }
      ],
      "title": "Date"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474402535,
  "page": 1,
  "query": "art",
  "sort": "end_date_desc",
  "total_pages": 2,
  "total_results": 23
}
```

### Response fields

| Field | Meaning |
|---|---|
| `auctions[].title` | The official title or name of the auction sale. |
| `auctions[].sale_number` | The unique numerical identifier assigned to the sale by Christie's. |
| `auctions[].start_date` | The start timestamp of the auction formatted as ISO 8601. |
| `auctions[].end_date` | The closing timestamp of the auction formatted as ISO 8601. |
| `auctions[].location` | The city hosting the live auction or organizing the online sale. |
| `auctions[].url` | The canonical Christie's webpage URL for the auction. |
| `auctions[].viewings[].address` | The street address where auction lots can be viewed in person prior to the sale. |
| `next_page` | The 1-based index of the next page of results, or null when on the final page. |
| `total_results` | The total count of matching auctions found across all pages. |

### Notes

- This endpoint only lists upcoming and active auctions; past sales are excluded even though historical counts appear in the Availability filter. To find past sales and hammer prices, use [christies/search-lots](search-lots.md).
- Pagination uses 1-based numbering via the `page` query parameter; pass the value returned in `next_page` to fetch subsequent batches.
- Use the returned `auctions[].url` with [christies/get-auction](get-auction.md) to fetch complete auction headers and total lot counts.
- Data comes from Christie's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/christies/search-auctions.json`](../../../catalog/models/christies/search-auctions.json) · Store page: https://www.sandbase.ai/model/christies/search-auctions
