# FINN.no Search Goods API: pricing, parameters and code examples

`finn-no/search-goods` · data API · FINN.no · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finn-no.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finn-no%2Fsearch-goods#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used goods in Norway: electronics, furniture, sports gear, clothes, collectibles, parts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-goods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finn-no%2Fsearch-goods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finn-no/search-goods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finn-no/search-goods', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finn-no/search-goods", {});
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
	result, err := c.Run(ctx, "finn-no/search-goods", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finn-no/search-goods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further.  |
| `sort` | string |  | Default relevance. closest needs a radius.  |
| `query` | string |  | Keywords as typed into FINN's search box, normally in Norwegian, e.g. tastatur. Put place, price and category in their own fields.  |
| `brands` | array |  | FINN brand ids from filter_values, e.g. 630 for Acer. Many sellers leave the brand blank, so a brand name in query finds more.  |
| `category` | string |  | One FINN category code: 0.76 Antiques and art, 0.77 Animals and equipment, 0.93 Electronics and appliances, 0.68 Parents and children, 0.86 Leisure, hobby and entertainment, 0.67 Garden, renovation and house, 0.71…  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `shipping` | boolean |  | true keeps only items that can be sent with Fiks ferdig.  |
| `locations` | array |  | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012…  |
| `longitude` | number |  | Centre of a radius search, e.g. 10.75.  |
| `max_price` | number |  | NOK, inclusive.  |
| `min_price` | number |  | NOK, inclusive.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `conditions` | array |  | FINN's five grades: new unopened, like new, good, visibly used, needs repair.  |
| `trade_type` | string |  | Default: all three.  |
| `seller_type` | string |  | Seller type.  |
| `published_today` | boolean |  | true keeps only listings published today.  |

## Details

This API searches second-hand items and merchandise on FINN Torget in Norway. It accepts filters for keywords, categories, locations or coordinates, price ranges in NOK, condition, and seller type. Each request returns paginated listings with prices, locations, image links, and seller details.

### Use cases

- Track second-hand market prices for consumer electronics like phones and laptops in Norway.
- Monitor newly posted furniture or home decor listings within specific Norwegian counties.
- Alert buyers to newly listed sports equipment that supports Fiks ferdig shipping.
- Find replacement parts for boats, cars, or motorcycles offered by private sellers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finn-no/search-goods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brands` | array<string> | No | FINN brand ids from filter_values, e.g. 630 for Acer. Many sellers leave the brand blank, so a brand name in query finds more. |
| `category` | string | No | One FINN category code: 0.76 Antiques and art, 0.77 Animals and equipment, 0.93 Electronics and appliances, 0.68 Parents and children, 0.86 Leisure, hobby and entertainment, 0.67 Garden, renovation and house, 0.71 Clothes, cosmetics and accessories, 0.78 Furniture and interior, 0.91 Business equipment, 0.69 Sports and outdoors, 0.90 Car, boat and motorcycle parts. Narrower codes such as 1.93.3215 (Data, computers) come from filter_values. |
| `conditions` | array<string> | No | FINN's five grades: new unopened, like new, good, visibly used, needs repair. |
| `latitude` | number | No | Centre of a radius search; needs longitude and radius_km. |
| `locations` | array<string> | No | FINN place codes, up to 10; results match any of them. Counties: 0.22042 Agder, 0.20003 Akershus, 0.20007 Buskerud, 0.20020 Finnmark, 0.22034 Innlandet, 0.20015 Møre og Romsdal, 0.20018 Nordland, 0.20061 Oslo, 0.20012 Rogaland, 0.20506 Svalbard, 0.20009 Telemark, 0.20019 Troms, 0.20016 Trøndelag, 0.20008 Vestfold, 0.22046 Vestland, 0.20002 Østfold. Municipalities and districts (e.g. 1.20061.20507 for Bygdøy - Frogner) come from filter_values. Not combinable with a radius. |
| `longitude` | number | No | Centre of a radius search, e.g. 10.75. |
| `max_price` | number | No | NOK, inclusive. |
| `min_price` | number | No | NOK, inclusive. |
| `page` | number | No | 1-based. FINN serves at most 50 pages per search; narrow the filters to go further. |
| `published_today` | boolean | No | true keeps only listings published today. |
| `query` | string | No | Keywords as typed into FINN's search box, normally in Norwegian, e.g. tastatur. Put place, price and category in their own fields. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `seller_type` | string | No | Seller type. |
| `shipping` | boolean | No | true keeps only items that can be sent with Fiks ferdig. |
| `sort` | string | No | Default relevance. closest needs a radius. |
| `trade_type` | string | No | Default: all three. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 53,
  "currency": "NOK",
  "next_page": 2,
  "observed_at_ms": 1798436929737,
  "page": 1,
  "page_count": 50,
  "results": [
    {
      "brand": "Apple",
      "buy_now": false,
      "labels": [
        "Privat"
      ],
      "listed_at_ms": 1798436718000,
      "listing_id": 483429332,
      "location": "Oslo",
      "photos": [
        "https://images.finncdn.no/dynamic/default/item/483429332/188bb22b-2987-4345-901e-851734080848"
      ],
      "price_nok": 2000,
      "seller_name": null,
      "seller_type": "private",
      "shipping": false,
      "title": "iPhone 12 PRO MAX",
      "trade_type": "Til salgs",
      "url": "https://www.finn.no/recommerce/forsale/item/483429332"
    }
  ],
  "total_count": 6201111
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of listing items returned in the current response page. |
| `total_count` | The total number of listings matching the search criteria across all pages. |
| `page` | The current 1-based page number. |
| `next_page` | The page number for the next set of results, or null if on the last page. |
| `results[].listing_id` | The unique numerical identifier for the listing on FINN. |
| `results[].price_nok` | The asking price of the item in Norwegian Krone (NOK). |
| `results[].listed_at_ms` | The Unix timestamp in milliseconds when the listing was published. |
| `results[].shipping` | A boolean indicating whether the item supports shipping via Fiks ferdig. |
| `results[].photos[]` | Direct URLs to image photos of the listed item hosted on FINN's CDN. |
| `results[].url` | The canonical web URL to view the full listing page on FINN.no. |

### Notes

- FINN serves a maximum of 50 pages per search query; apply narrower filters such as price or category to access deeper inventory.
- Invalid category, location, or brand codes return an error instead of an empty result set; valid identifiers can be discovered using [FINN.no Filter Values](filter-values.md).
- Geographic location filters cannot be combined with radius searches, which require latitude, longitude, and radius_km.
- Listing descriptions are not included in search results and must be retrieved individually via [FINN.no Listing](listing.md).
- Data comes from FINN.no and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finn-no/search-goods.json`](../../../catalog/models/finn-no/search-goods.json) · Store page: https://www.sandbase.ai/model/finn-no/search-goods
