# Marktplaats Item Search API: pricing, parameters and code examples

`marktplaats-nl/search` · data API · Marktplaats · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marktplaats.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marktplaats-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding second-hand or new items for sale in the Netherlands: call with a query, then narrow with category_id/subcategory_id from categories, filters from filters, min_price/max_price, postcode/distance_km, condition…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marktplaats-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marktplaats-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marktplaats-nl/search", "query": "fiets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marktplaats-nl/search', {'query': 'fiets'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marktplaats-nl/search", {
  "query": "fiets"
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
	result, err := c.Run(ctx, "marktplaats-nl/search", sandbase.Params{
		"query": "fiets",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marktplaats-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 30 listings per page; pass next_page from the previous result. The site serves at most max_page pages.  |
| `sort` | string |  | Result order from the site's sort menu: relevance (default), newest or oldest listing date, price low to high, price high to low.  |
| `query` | string |  | Search keywords as typed in the Marktplaats search box, e.g. 'fiets' or 'iphone 15'. Optional when category_id is given.  |
| `filters` | object |  | Chosen filters as key/value pairs: keys are a returned filter's key, values one of its values[].value (or an array of them for multi_select filters). Example: {"delivery": "Verzenden", "offeredSince": "Een week",…  |
| `postcode` | string |  | Dutch postcode, e.g. '1012 AB'. Results then carry their distance from it. Pattern: ^[1-9][0-9]{3} ?[A-Za-z]{2}$.  |
| `condition` | array |  | Item condition (Nieuw, Zo goed als nieuw, Gebruikt, Refurbished, Niet werkend); several values match any of them. Same as filters {"condition": [...]}.  |
| `max_price` | number |  | Highest price in EUR.  |
| `min_price` | number |  | Lowest price in EUR.  |
| `category_id` | number |  | Top-level category id from a previous result's categories (an entry with parent_id null), e.g. 445 Fietsen en Brommers.  |
| `distance_km` | number |  | Only listings within this many km of postcode; needs postcode.  |
| `subcategory_id` | number |  | Subcategory id from categories (an entry whose parent_id is category_id); needs category_id.  |

## Details

The Marktplaats Search API retrieves classified listings from Marktplaats.nl along with applicable category trees and search filters. It accepts search keywords, category IDs, geographic boundaries, price limits, and condition filters, returning up to 30 listings per page.

### Use cases

- Monitor newly posted second-hand vehicles or electronics matching specific keywords in the Netherlands.
- Aggregate local listings within a defined kilometer radius of a Dutch postal code.
- Track market clearing prices for used goods across fixed-price and auction formats.
- Extract category facets and dynamic filter options to build nested search interfaces for Marktplaats data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marktplaats-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "fiets"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Top-level category id from a previous result's categories (an entry with parent_id null), e.g. 445 Fietsen en Brommers. |
| `condition` | array<string> | No | Item condition (Nieuw, Zo goed als nieuw, Gebruikt, Refurbished, Niet werkend); several values match any of them. Same as filters {"condition": [...]}. |
| `distance_km` | number | No | Only listings within this many km of postcode; needs postcode. |
| `filters` | object | No | Chosen filters as key/value pairs: keys are a returned filter's key, values one of its values[].value (or an array of them for multi_select filters). Example: {"delivery": "Verzenden", "offeredSince": "Een week", "storage": ["128 GB", "256 GB"]}. A key or value the search does not offer is rejected as invalid_input. |
| `max_price` | number | No | Highest price in EUR. |
| `min_price` | number | No | Lowest price in EUR. |
| `page` | number | No | Result page, 30 listings per page; pass next_page from the previous result. The site serves at most max_page pages. |
| `postcode` | string | No | Dutch postcode, e.g. '1012 AB'. Results then carry their distance from it. Pattern: ^[1-9][0-9]{3} ?[A-Za-z]{2}$. |
| `query` | string | No | Search keywords as typed in the Marktplaats search box, e.g. 'fiets' or 'iphone 15'. Optional when category_id is given. |
| `sort` | string | No | Result order from the site's sort menu: relevance (default), newest or oldest listing date, price low to high, price high to low. |
| `subcategory_id` | number | No | Subcategory id from categories (an entry whose parent_id is category_id); needs category_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "count": null,
      "id": 445,
      "name": "Fietsen en Brommers",
      "parent_id": null,
      "selected": false
    }
  ],
  "category_id": null,
  "count": 30,
  "country": "NL",
  "currency": "EUR",
  "filters": [
    {
      "key": "condition",
      "label": "Conditie",
      "multi_select": true,
      "values": [
        {
          "count": 42819,
          "label": "Nieuw",
          "selected": false,
          "value": "Nieuw"
        }
      ]
    }
  ],
  "has_more": true,
  "max_page": 167,
  "next_page": 2,
  "observed_at_ms": 1798442053590,
  "page": 1,
  "page_size": 30,
  "query": "fiets",
  "results": [
    {
      "category": "Fietsen | Dames | Damesfietsen",
      "category_id": 447,
      "condition": null,
      "date": "2026-12-28",
      "date_label": "Vandaag",
      "description": "Wij hebben nieuwe voorraad 2e hands fietsen!!! Terugtraprem fietsen versnellings fietsen transport fietsen oma fietsen dames fietsen heren fietsen zeer grote...",
      "listing_id": "m1904947957",
      "location": {
        "city": "Utrecht",
        "distance_km": null,
        "latitude": 52.0930557714375,
        "longitude": 5.12346112523438
      },
      "price": null,
      "price_type": "see_description",
      "price_type_raw": "SEE_DESCRIPTION",
      "reserved": false,
      "seller": {
        "id": 39689712,
        "name": "030 fietsen",
        "type": null,
        "verified": false
      },
      "shipping": {
        "method": "Ophalen of Verzenden",
        "offered": true
      },
      "sponsored": false,
      "thumbnail_url": "https://images.marktplaats.com/api/v1/hz-mp-pro-listing/images/6a/6a31c511-4b82-46b3-a97f-e4215d031ed4?rule=ecg_mp_eps$_82.jpg",
      "title": "Oma fiets dames fiets heren fiets terugtraprem fietsen",
      "url": "https://www.marktplaats.nl/v/fietsen-en-brommers/fietsen-dames-damesfietsen/m1904947957-oma-fiets-dames-fiets-heren-fiets-terugtraprem-fietsen"
    }
  ],
  "subcategory_id": null,
  "suggested_query": null,
  "total_count": 202461,
  "url": "https://www.marktplaats.nl/lrp/api/search?query=fiets&limit=30&offset=0&viewOptions=list-view"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique identifier for the listing, used to look up full item details. |
| `results[].title` | The title of the advertisement as published by the seller. |
| `results[].price` | The asking or current bid price as a numeric value in EUR, or null if unstated or on request. |
| `results[].price_type` | Pricing model indicator, such as 'fixed', 'bidding', or 'see_description'. |
| `results[].location.city` | City or municipality where the item is located. |
| `results[].location.distance_km` | Distance in kilometers between the item location and the query's postal code, if specified. |
| `results[].shipping.offered` | Boolean flag indicating whether the seller provides shipping for the item. |
| `categories[].id` | Numeric category identifier to pass into category_id or subcategory_id in subsequent queries. |
| `filters[].key` | Identifier key for an available search filter to pass inside the filters request object. |
| `next_page` | The integer page number to supply in the next request, or null when reaching max_page. |

### Notes

- Pagination is handled by passing the integer from next_page into the page parameter, up to the value defined in max_page (30 listings per page).
- Postcode filters require a valid Dutch format matching the pattern ^[1-9][0-9]{3} ?[A-Za-z]{2}$ (for example, '1012 AB'), and distance_km only takes effect when a postcode is provided.
- The filters object accepts key-value pairs matching keys and values returned in the filters array; unsupported options result in an invalid_input error.
- Pass results[].listing_id into [marktplaats-nl/listing](listing.md) to retrieve complete item descriptions, full image sets, and seller profiles.
- Data comes from Marktplaats and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marktplaats-nl/search.json`](../../../catalog/models/marktplaats-nl/search.json) · Store page: https://www.sandbase.ai/model/marktplaats-nl/search
