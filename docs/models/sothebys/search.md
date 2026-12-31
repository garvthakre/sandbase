# Sotheby's Catalog Search API: pricing, parameters and code examples

`sothebys/search` · data API · Sotheby's · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sotheby-s.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sothebys%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here for any free-text question (artist, title, sale number, auction name).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sothebys%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sothebys/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sothebys/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sothebys/search", {});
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
	result, err := c.Run(ctx, "sothebys/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sothebys/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page; pass next_page from the previous call.  |
| `type` | string |  | Restrict to one record type (Algolia `type` facet).  |
| `query` | string |  | Free text; empty or omitted browses the index with the filters alone.  |
| `location` | string |  | Sale location as the site names it (facet `locations`), e.g. New York, London, Paris, Hong Kong.  |
| `available` | boolean |  | true: only records still open for bidding or buy; false: only closed ones. Lots and Buy Now items carry the index's available flag; Auction records do not (open sales have no value), so with type Auction the flag is…  |
| `department` | string |  | Department as the site names it (facet `departments`), e.g. Prints, Contemporary Art.  |
| `hits_per_page` | number |  | Hits per page.  |

## Details

The Sotheby's Search API queries the complete site index across approximately 1.9 million lots, auctions, Buy Now items, artists, and articles. It accepts optional free-text search queries alongside filters for record type, department, location, and availability status. Responses include matching item summaries, auction details, price estimates, and aggregated facet counts.

### Use cases

- Search for specific artwork lots or historical hammer prices by artist name and title.
- Retrieve upcoming live and online auction events filtered by location and department.
- Locate available fixed-price inventory items in the Buy Now marketplace.
- Track lots within a specific sale using its unique sale number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sothebys/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `available` | boolean | No | true: only records still open for bidding or buy; false: only closed ones. Lots and Buy Now items carry the index's available flag; Auction records do not (open sales have no value), so with type Auction the flag is derived from the sale's end date (true: ends in the future, i.e. the live calendar; false: already ended). Without type, available:true covers lots and Buy Now items only. |
| `department` | string | No | Department as the site names it (facet `departments`), e.g. Prints, Contemporary Art. |
| `hits_per_page` | number | No | Hits per page. |
| `location` | string | No | Sale location as the site names it (facet `locations`), e.g. New York, London, Paris, Hong Kong. |
| `page` | number | No | Zero-based page; pass next_page from the previous call. |
| `query` | string | No | Free text; empty or omitted browses the index with the filters alone. |
| `type` | string | No | Restrict to one record type (Algolia `type` facet). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "facets": [
    {
      "name": "auctionType",
      "values": [
        {
          "count": 1196788,
          "value": "Legacy Auction"
        }
      ]
    }
  ],
  "hit_count": 1978208,
  "hit_count_exhaustive": true,
  "hits": [
    {
      "artists": [
        "Netherlandish School, early 17th century"
      ],
      "auction_details": "4 February 2027 | 10:00 AM EST | New York",
      "auction_title": "Expanding Horizons: Master Paintings from the Hedreen Collection",
      "auction_type": "Main Sales",
      "available": true,
      "concise_heading": " Netherlandish School, early 17th century, Still Life of an Illuminated Manuscript",
      "departments": [
        "Old Master Paintings"
      ],
      "details": "Estimate: 800,000 – 1,200,000 USD",
      "end_date": "2027-02-04T15:00:00Z",
      "estimate": {
        "currency": "USD",
        "high": 1200000,
        "low": 800000,
        "upon_request": false
      },
      "guarantee_line": "Still Life of an Illuminated Manuscript",
      "hammer_price": null,
      "id": "ffd18696-1e77-4b37-b1e2-dcd9ee29b4a1",
      "image": "https://sothebys-com.brightspotcdn.com/dims4/default/165d764/2147483647/strip/false/crop/1859x2000+0+0/resize/391x421!/quality/90/?url=https%3A%2F%2Fsothebys...",
      "item_id": "D8SM8",
      "list_price": null,
      "locations": [
        "New York"
      ],
      "lot_number": "201",
      "sale_number": "N12658",
      "sale_price": null,
      "sku": null,
      "sold_status": "UNSOLD",
      "start_date": "2027-02-04T15:00:00Z",
      "title": "still life of an illuminated manuscript",
      "type": "Lot",
      "url": "https://www.sothebys.com/en/buy/auction/2027/expanding-horizons-master-paintings-from-the-hedreen-collection/still-life-of-an-illuminated-manuscript"
    }
  ],
  "hits_per_page": 20,
  "next_page": 1,
  "observed_at_ms": 1798474464640,
  "page": 0,
  "page_count": 50,
  "query": "",
  "type": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hit_count` | Total number of records matching the query and filter criteria across the entire index. |
| `page` | Zero-based index of the current results page. |
| `next_page` | Zero-based page index to pass into the subsequent request for pagination. |
| `facets[].name` | Name of the aggregated attribute, such as auctionType, available, or departments. |
| `facets[].values[].count` | Number of matching index records associated with this specific facet value. |
| `hits[].id` | Unique UUID for the record, matching the lot_id or auction_id used in downstream detail endpoints. |
| `hits[].type` | Category of the record, such as Lot, Auction, Buy Now, Artist, or Article. |
| `hits[].estimate.currency` | Three-letter ISO currency code used for the lot's valuation estimate, such as USD. |
| `hits[].estimate.high` | Upper bound of the estimated selling price in the specified currency. |
| `hits[].sold_status` | Auction outcome status for the lot, such as UNSOLD or SOLD. |

### Notes

- The underlying search index caps results at 1,000 hits per query; apply filters like `type`, `department`, or `location` to narrow results when searching deep history.
- Use the returned `hits[].id` to look up individual items using [sothebys/lot](lot.md) for lots, or [sothebys/auction](auction.md) and [sothebys/auction-lots](auction-lots.md) for auctions.
- The `available` parameter evaluates active bidding or purchasing on lots and items; for auctions, setting it to `true` isolates sales with end dates in the future.
- Data comes from Sotheby's and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sothebys/search.json`](../../../catalog/models/sothebys/search.json) · Store page: https://www.sandbase.ai/model/sothebys/search
