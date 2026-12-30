# Christie's Search Lots API: pricing, parameters and code examples

`christies/search-lots` · data API · Christie's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/christie-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=christies%2Fsearch-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find lots by artist, title or keyword across all Christie's sales; refine with the `filter_groups` option ids.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fsearch-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=christies%2Fsearch-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "christies/search-lots", "query": "art"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('christies/search-lots', {'query': 'art'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("christies/search-lots", {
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
	result, err := c.Run(ctx, "christies/search-lots", sandbase.Params{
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

Same call via the path form: `POST /v1/api/christies/search-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass `next_page` from the previous result.  |
| `sort` | string |  | Sort order (`realized_*` applies to sold lots). The source has one chronological order per scope: `date_desc` (newest sale first) for `sold`, `date_asc` (soonest sale first) for `upcoming`; the opposite direction is an…  |
| `query` | string | yes | Keyword(s): artist, title, medium...  |
| `scope` | string |  | `sold`: past lots with prices realised; `upcoming`: lots in open or future sales.  |
| `filters` | array |  | Facet option ids from `filter_groups[].options[].id`, e.g. `CoaArtistValues{Pablo+Picasso}`.  |
| `language` | string |  | Site language for labels and formatted amounts (en verified with US context, fr with FR context).  |
| `estimate_low` | number |  | Minimum estimate (sale currency units).  |
| `estimate_high` | number |  | Maximum estimate.  |

## Details

This API searches Christie's online catalog of past and upcoming auction lots using keyword queries and facet filters. It returns matching lots with sale details, estimates, and realized prices alongside available facet aggregates. Use it to find specific works across sales or monitor upcoming lots by artist, title, or medium.

### Use cases

- Track historical hammer and realized prices for a specific artist across past Christie's auctions.
- Monitor upcoming lots matching specific keyword criteria to identify bidding opportunities.
- Filter auction inventory by estimate ranges and category facets to find pieces within a target budget.
- Retrieve Christie's internal object IDs and sale IDs to fetch deeper lot-level records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/christies/search-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "art"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `estimate_high` | number | No | Maximum estimate. |
| `estimate_low` | number | No | Minimum estimate (sale currency units). |
| `filters` | array<string> | No | Facet option ids from `filter_groups[].options[].id`, e.g. `CoaArtistValues{Pablo+Picasso}`. |
| `language` | string | No | Site language for labels and formatted amounts (en verified with US context, fr with FR context). |
| `page` | number | No | 1-based page; pass `next_page` from the previous result. |
| `query` | string | Yes | Keyword(s): artist, title, medium... |
| `scope` | string | No | `sold`: past lots with prices realised; `upcoming`: lots in open or future sales. |
| `sort` | string | No | Sort order (`realized_*` applies to sold lots). The source has one chronological order per scope: `date_desc` (newest sale first) for `sold`, `date_asc` (soonest sale first) for `upcoming`; the opposite direction is an `invalid_input` error. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "filter_groups": [
    {
      "count": null,
      "display": "checkbox",
      "high": 0,
      "id": "SaleType",
      "low": 0,
      "options": [
        {
          "coa_id": null,
          "count": 42570,
          "id": "SaleType{NormalSale%7cOnlineOnly}",
          "label": "Auction"
        }
      ],
      "title": "Ways to Buy"
    }
  ],
  "language": "en",
  "lots": [
    {
      "analytics_id": "2625.528",
      "consigner_information": null,
      "current_bid_text": null,
      "description_html": "Art & Language (Active since 1967) <BR>\nIndex: Incident in a Museum VI <BR>\nstamped with the artist's signature, signed and dated 'VI Art & LANGUAGE 1986 Mic...",
      "end_date": "2011-11-09T00:00:00",
      "estimate_high": null,
      "estimate_low": null,
      "estimate_on_request": false,
      "estimate_text": "USD 65,000 - 85,000",
      "estimate_visible": true,
      "event_type": "Sale",
      "image_url": "https://www.christies.com/img/lotimages/2011/NYR/2011_NYR_02625_0528_000(art_language_index_incident_in_a_museum_vi122007).jpg?mode=max",
      "is_auction_over": true,
      "is_in_progress": false,
      "lot_number": "528",
      "lot_withdrawn": false,
      "object_id": "5503194",
      "price_on_request": false,
      "price_realised": null,
      "price_realised_text": "USD 110,500",
      "sale": {
        "location": "New York",
        "sale_id": "23611",
        "sale_number": "2625",
        "type": "NormalSale"
      },
      "sale_number": "2625",
      "start_date": "2011-11-09T00:00:00",
      "title_primary": "Art & Language (Active since 1967)",
      "title_secondary": "Index: Incident in a Museum VI",
      "title_tertiary": null,
      "url": "https://www.christies.com/en/lot/lot-5503194"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474404612,
  "page": 1,
  "query": "art",
  "scope": "sold",
  "sort": "relevance",
  "total_pages": 500,
  "total_results": 42570
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of lot items returned in the current page response, up to 20. |
| `total_results` | Total number of lots matching the search query and filter criteria across all pages. |
| `filter_groups[].options[].id` | The facet identifier string to pass into the request filters array to narrow search results. |
| `lots[].object_id` | Unique string identifier for the lot item, used to look up full lot records. |
| `lots[].lot_number` | The lot catalog number assigned within its respective auction. |
| `lots[].price_realised_text` | Formatted final hammer/realized price string including the sale currency code. |
| `lots[].estimate_text` | Formatted low and high pre-sale estimate range string including currency code. |
| `lots[].sale.sale_id` | Unique identifier for the auction sale containing this lot. |
| `next_page` | The 1-based page number to request for the next set of 20 results, or null if on the last page. |

### Notes

- Pagination advances 20 lots per page; pass the integer from `next_page` into the `page` request parameter.
- Chronological sorting depends on scope: use `date_desc` for `sold` lots and `date_asc` for `upcoming` lots; swapping the sort directions produces an `invalid_input` error.
- Archive coverage extends back to approximately 1995; sales held earlier or only listed in printed catalogs return a `total_results` of 0.
- To retrieve complete information for a specific lot discovered in search results, pass `lots[].object_id` to christies/get-lot.
- Data comes from Christie's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/christies/search-lots.json`](../../../catalog/models/christies/search-lots.json) · Store page: https://www.sandbase.ai/model/christies/search-lots
