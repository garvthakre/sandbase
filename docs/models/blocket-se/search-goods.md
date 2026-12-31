# Blocket Goods Search API: pricing, parameters and code examples

`blocket-se/search-goods` · data API · Blocket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/blocket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=blocket-se%2Fsearch-goods#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding or pricing used goods in Sweden: computers, electronics, furniture, wheels and car parts, sports gear, clothes, collectibles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Fsearch-goods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=blocket-se%2Fsearch-goods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "blocket-se/search-goods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('blocket-se/search-goods', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("blocket-se/search-goods", {});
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
	result, err := c.Run(ctx, "blocket-se/search-goods", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/blocket-se/search-goods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based. Blocket serves at most 50 pages per search; narrow the filters to go further.  |
| `sort` | string |  | Default relevance. closest needs a radius.  |
| `query` | string |  | Keywords as typed into Blocket's search box, normally in Swedish, e.g. tangentbord. Put place, price and category in their own fields.  |
| `brands` | array |  | Blocket brand ids from filter_values, e.g. 650 for Lenovo. Many sellers leave the brand blank, so a brand name in query finds more.  |
| `category` | string |  | One Blocket category code: 0.91 Business equipment, 0.67 Building and garden, 0.77 Animals and accessories, 0.93 Electronics and appliances, 0.90 Vehicle parts and accessories, 0.68 Parents and children, 0.71 Clothes,…  |
| `latitude` | number |  | Centre of a radius search; needs longitude and radius_km.  |
| `shipping` | boolean |  | true keeps only items Blocket marks as shippable.  |
| `locations` | array |  | Blocket place codes, up to 10; results match any of them. Counties: 0.300010 Blekinge, 0.300020 Dalarna, 0.300009 Gotland, 0.300021 Gävleborg, 0.300013 Halland, 0.300023 Jämtland, 0.300006 Jönköping, 0.300008 Kalmar,…  |
| `longitude` | number |  | Centre of a radius search, e.g. 18.07 for Stockholm.  |
| `max_price` | number |  | SEK, inclusive.  |
| `min_price` | number |  | SEK, inclusive.  |
| `radius_km` | number |  | Radius around latitude and longitude, in kilometres.  |
| `conditions` | array |  | Blocket's five grades: new, like new, good, visibly used, needs repair.  |
| `trade_type` | string |  | Default: all three.  |
| `seller_type` | string |  | Seller type.  |
| `published_today` | boolean |  | true keeps only listings published today.  |

## Details

This API searches second-hand goods listed on Blocket in Sweden, returning around 50 items per page with details including titles, prices in SEK, locations, and photo URLs. Searches can be customized using parameters like keywords, category codes, geographic coordinates or region codes, price ranges, and seller types. Supplying an unapplied filter or unknown code results in an error rather than an empty response.

### Use cases

- Track second-hand electronics and computer hardware prices across Sweden.
- Monitor newly published listings in specific regions for targeted furniture or appliance alerts.
- Compare asking prices for used sports equipment, clothing, and collectibles by brand.
- Identify available vehicle parts and accessories that offer shipping options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/blocket-se/search-goods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brands` | array<string> | No | Blocket brand ids from filter_values, e.g. 650 for Lenovo. Many sellers leave the brand blank, so a brand name in query finds more. |
| `category` | string | No | One Blocket category code: 0.91 Business equipment, 0.67 Building and garden, 0.77 Animals and accessories, 0.93 Electronics and appliances, 0.90 Vehicle parts and accessories, 0.68 Parents and children, 0.71 Clothes, cosmetics and accessories, 0.76 Art and antiques, 0.78 Furniture and interior, 0.69 Sports and outdoors, 0.86 Entertainment and hobby. Narrower codes such as 1.93.3215 (Datorer, computers) come from filter_values. |
| `conditions` | array<string> | No | Blocket's five grades: new, like new, good, visibly used, needs repair. |
| `latitude` | number | No | Centre of a radius search; needs longitude and radius_km. |
| `locations` | array<string> | No | Blocket place codes, up to 10; results match any of them. Counties: 0.300010 Blekinge, 0.300020 Dalarna, 0.300009 Gotland, 0.300021 Gävleborg, 0.300013 Halland, 0.300023 Jämtland, 0.300006 Jönköping, 0.300008 Kalmar, 0.300007 Kronoberg, 0.300025 Norrbotten, 0.300012 Skåne, 0.300001 Stockholm, 0.300004 Södermanland, 0.300003 Uppsala, 0.300017 Värmland, 0.300024 Västerbotten, 0.300022 Västernorrland, 0.300019 Västmanland, 0.300014 Västra Götaland, 0.300018 Örebro, 0.300005 Östergötland. Municipalities (e.g. 1.300010.311080 for Karlskrona) come from filter_values. Not combinable with a radius. |
| `longitude` | number | No | Centre of a radius search, e.g. 18.07 for Stockholm. |
| `max_price` | number | No | SEK, inclusive. |
| `min_price` | number | No | SEK, inclusive. |
| `page` | number | No | 1-based. Blocket serves at most 50 pages per search; narrow the filters to go further. |
| `published_today` | boolean | No | true keeps only listings published today. |
| `query` | string | No | Keywords as typed into Blocket's search box, normally in Swedish, e.g. tangentbord. Put place, price and category in their own fields. |
| `radius_km` | number | No | Radius around latitude and longitude, in kilometres. |
| `seller_type` | string | No | Seller type. |
| `shipping` | boolean | No | true keeps only items Blocket marks as shippable. |
| `sort` | string | No | Default relevance. closest needs a radius. |
| `trade_type` | string | No | Default: all three. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 53,
  "currency": "SEK",
  "next_page": 2,
  "observed_at_ms": 1798473085731,
  "page": 1,
  "page_count": 50,
  "results": [
    {
      "brand": "IKEA",
      "buy_now": false,
      "labels": [
        "Privat"
      ],
      "listed_at_ms": 1798473033000,
      "listing_id": 29244392,
      "location": "Norrköping",
      "photos": [
        "https://images.blocketcdn.se/dynamic/default/item/29244392/128372bb-445a-489d-9f8f-181fd37323af"
      ],
      "price_sek": 200,
      "seller_name": null,
      "seller_type": "private",
      "shipping": false,
      "title": "Ikea Robin byrå",
      "trade_type": "Säljes",
      "url": "https://www.blocket.se/recommerce/forsale/item/29244392"
    }
  ],
  "total_count": 1024727
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of listing items returned in the current page response. |
| `total_count` | The total number of listings matching the search query across all pages. |
| `page` | The current 1-based page number returned by the query. |
| `next_page` | The next page number available for pagination, or null if on the final page. |
| `results[].listing_id` | The unique numeric identifier for the Blocket listing. |
| `results[].title` | The headline title of the item listing. |
| `results[].price_sek` | The asking price of the item listed in Swedish Krona (SEK). |
| `results[].location` | The municipality or city where the listing is located. |
| `results[].shipping` | Boolean indicating whether the seller offers delivery or shipping through Blocket. |
| `results[].photos[]` | Direct URLs to photos uploaded by the seller for the item. |

### Notes

- Pagination is limited to a maximum of 50 pages; narrow price, location, or category filters to reach further results.
- Radius searches require `latitude`, `longitude`, and `radius_km` together and cannot be combined with the `locations` parameter.
- To obtain specific category, brand, or municipality codes, query [blocket-se/filter-values](filter-values.md).
- Detailed descriptions, exact item condition ratings, and shipping fees are not returned in search results and require fetching via [blocket-se/listing](listing.md).
- Data comes from Blocket and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/blocket-se/search-goods.json`](../../../catalog/models/blocket-se/search-goods.json) · Store page: https://www.sandbase.ai/model/blocket-se/search-goods
