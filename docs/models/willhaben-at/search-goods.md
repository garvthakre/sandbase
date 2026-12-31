# willhaben Goods Search API: pricing, parameters and code examples

`willhaben-at/search-goods` · data API · willhaben · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/willhaben.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=willhaben-at%2Fsearch-goods#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used goods in Austria: electronics, furniture, clothing, sports gear and so on.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-goods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=willhaben-at%2Fsearch-goods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "willhaben-at/search-goods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('willhaben-at/search-goods', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("willhaben-at/search-goods", {});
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
	result, err := c.Run(ctx, "willhaben-at/search-goods", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/willhaben-at/search-goods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further.  |
| `sort` | string |  | Default newest. Promoted ads stay on top.  |
| `query` | string |  | Free text, e.g. thinkpad t14. Put places, makes and prices in their own fields.  |
| `category` | string |  | willhaben category code, e.g. 5831 Notebooks. Look codes up with filter_values, filter goods_categories.  |
| `delivery` | string |  | Keep listings that offer this.  |
| `locations` | array |  | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria.…  |
| `max_price` | number |  | EUR, inclusive; max_price 0 lists things given away.  |
| `min_price` | number |  | EUR, inclusive; max_price 0 lists things given away.  |
| `attributes` | array |  | willhaben attribute codes, e.g. 5784 for the notebook brand Lenovo or 7294 for a 14-inch display. Look them up with filter_values, filter goods_attributes. Values of one attribute widen the search, different attributes…  |
| `conditions` | array |  | Results match any.  |
| `seller_type` | string |  | Who is selling.  |
| `last_48_hours` | boolean |  | true keeps only listings from the last 48 hours.  |
| `buyer_protection` | boolean |  | true keeps only listings with PayLivery, willhaben's payment and shipping service.  |

## Details

This API searches second-hand goods listed on the Austrian marketplace willhaben. It returns up to 30 listings per page along with matching subcategory breakdowns, item details, location, delivery options, and pricing in EUR. Searches can be filtered by free-text queries, willhaben category and attribute codes, price limits, condition, location, and seller type.

### Use cases

- Monitor market prices for used consumer electronics like laptops, phones, or gaming consoles across Austria.
- Track new listings of vintage furniture or collectibles posted within the last 48 hours.
- Identify items given away for free by filtering for a maximum price of 0 EUR in specific postal codes.
- Filter for private listings offering shipping and PayLivery buyer protection across specific Austrian states.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/willhaben-at/search-goods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `attributes` | array<string> | No | willhaben attribute codes, e.g. 5784 for the notebook brand Lenovo or 7294 for a 14-inch display. Look them up with filter_values, filter goods_attributes. Values of one attribute widen the search, different attributes narrow it. |
| `buyer_protection` | boolean | No | true keeps only listings with PayLivery, willhaben's payment and shipping service. |
| `category` | string | No | willhaben category code, e.g. 5831 Notebooks. Look codes up with filter_values, filter goods_categories. |
| `conditions` | array<string> | No | Results match any. |
| `delivery` | string | No | Keep listings that offer this. |
| `last_48_hours` | boolean | No | true keeps only listings from the last 48 hours. |
| `locations` | array<string> | No | willhaben place codes, up to 10; results match any of them. States: 1 Burgenland, 2 Kärnten, 3 Niederösterreich, 4 Oberösterreich, 5 Salzburg, 6 Steiermark, 7 Tirol, 8 Vorarlberg, 900 Wien, 22000 outside Austria. District codes (e.g. 317 Mödling, 401 Linz) come from filter_values. A state together with a district inside it is refused. |
| `max_price` | number | No | EUR, inclusive; max_price 0 lists things given away. |
| `min_price` | number | No | EUR, inclusive; max_price 0 lists things given away. |
| `page` | number | No | 1-based, 30 listings each. At most 600 pages can be read; narrow the filters to go further. |
| `query` | string | No | Free text, e.g. thinkpad t14. Put places, makes and prices in their own fields. |
| `seller_type` | string | No | Who is selling. |
| `sort` | string | No | Default newest. Promoted ads stay on top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "currency": "EUR",
  "next_page": 2,
  "observed_at_ms": 1798473060089,
  "page": 1,
  "page_count": 600,
  "results": [
    {
      "category_code": "5499",
      "condition": "used",
      "delivery": [
        "pickup"
      ],
      "image_url": "https://cache.willhaben.at/mmo/2/799/657/892_1227771950.jpg",
      "listing_id": 799657892,
      "location": {
        "country": "Österreich",
        "place": "Lauterach",
        "postal_code": "6923",
        "state": "Vorarlberg"
      },
      "photo_count": 8,
      "previous_price_eur": null,
      "price_eur": 75,
      "price_text": "€ 75",
      "promoted": false,
      "published_at": "2026-12-28T15:50:33Z",
      "seller_name": null,
      "seller_type": "private",
      "status": "active",
      "summary": "Ensemble von 3 versilberten VALENTI-Kannen für Kaffee, Tee, Milch, Made in Spain. Verpackungs- und Versandkosten Österreich EUR 10,--, Fixpreis. Da es sich u...",
      "title": "KANNEN SET VALENTI SPANIEN",
      "url": "https://www.willhaben.at/iad/object?adId=799657892"
    }
  ],
  "subcategories": [
    {
      "code": "6941",
      "listings": 1385977,
      "name": "Antiquitäten / Kunst"
    }
  ],
  "total_count": 13472891
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique integer identifier for the willhaben advertisement. |
| `results[].title` | Title of the listing as provided by the seller. |
| `results[].price_eur` | Current listing price as an integer in EUR, or 0 for free items. |
| `results[].status` | Listing availability status, such as active or reserved. |
| `results[].condition` | Item condition state, such as used or like_new, or null if unspecified. |
| `results[].delivery[]` | Available fulfillment options for the item, such as pickup or shipping. |
| `results[].location.postal_code` | Four-digit Austrian postal code of the seller or item location. |
| `results[].seller_type` | Type of seller posting the listing, either private or business. |
| `subcategories[].code` | willhaben category code for a matching subcategory. |
| `total_count` | Total number of listings matching the search criteria across all pages. |

### Notes

- Category, attribute, and district codes must be looked up using [willhaben-at/filter-values](filter-values.md); supplying an invalid or unsupported filter code returns an error.
- Pagination uses 1-based indexing with a hard limit of 600 pages (up to 18,000 items); search filters must be narrowed to reach deeper listings.
- Location filters accept up to 10 location codes, but passing a state code alongside a district located inside that same state is rejected.
- This endpoint covers general goods; vehicle searches belong in [willhaben-at/search-vehicles](search-vehicles.md) and real estate in [willhaben-at/search-homes](search-homes.md).
- Data comes from willhaben and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/willhaben-at/search-goods.json`](../../../catalog/models/willhaben-at/search-goods.json) · Store page: https://www.sandbase.ai/model/willhaben-at/search-goods
