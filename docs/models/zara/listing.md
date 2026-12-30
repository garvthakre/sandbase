# Zara Listing API: pricing, parameters and code examples

`zara/listing` · data API · Zara · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zara.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zara%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Browsing a category or sale on a country site, or collecting prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zara%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zara%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zara/listing", "country": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zara/listing', {'country': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zara/listing", {
  "country": "us"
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
	result, err := c.Run(ctx, "zara/listing", sandbase.Params{
		"country": "us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zara/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Category address, e.g. https://www.zara.com/us/en/s-woman-dresses-l8887.html?v1=2580270. Without v1 it is looked up in the site's menu and refused, with the choices, when several categories share it. Its country must…  |
| `page` | number |  | Page of 100, from 1.  |
| `country` | string | yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu…  |
| `language` | string |  | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it.  |
| `category_id` | number |  | v1 in a category address, e.g. 2580270; not the number after -l. The categories function gives it. Give this or url.  |
| `reduced_only` | boolean |  | true keeps only products with an old price. Default false.  |

## Details

The Zara Listing API returns products from a specific Zara category on a chosen country's website, paginated at 100 items per page. Requests require either a numeric category_id or a category url, alongside a two-letter country code.

### Use cases

- Scraping active product prices, names, and images across specific Zara country catalog categories.
- Monitoring markdown deals and discounted stock by setting reduced_only to true.
- Harvesting product codes and URLs to feed downstream individual product detail collectors.
- Auditing regional availability and catalog differences between Zara country storefronts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zara/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": 2420896, "country": "us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | v1 in a category address, e.g. 2580270; not the number after -l. The categories function gives it. Give this or url. |
| `country` | string | Yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu lv ma mc me mk mo mt mx my ni nl no nz om pa pe ph pl pr pt py qa ro rs sa se sg si sk sv th tn tr tw ua uk (not gb) us uy ve vn xe (Abu Dhabi and other emirates) xk za. Prices, range and stock differ by country. |
| `language` | string | No | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it. |
| `page` | number | No | Page of 100, from 1. |
| `reduced_only` | boolean | No | true keeps only products with an old price. Default false. |
| `url` | string | No | Category address, e.g. https://www.zara.com/us/en/s-woman-dresses-l8887.html?v1=2580270. Without v1 it is looked up in the site's menu and refused, with the choices, when several categories share it. Its country must equal country. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": 2420896,
  "count": 17,
  "country": "us",
  "currency": "USD",
  "language": "en",
  "looks_left_out": 1,
  "next_page": null,
  "observed_at_ms": 1798477259851,
  "page": 1,
  "products_in_category": 17,
  "results": [
    {
      "all_colours": [
        "Brown"
      ],
      "colour": "Brown",
      "colour_id": 609450166,
      "discount_percent": null,
      "family": "VESTIDO",
      "image": "https://static.zara.net/assets/public/a71b/17d4/3f364b119163/e84d489955a7/07889244700-p/07889244700-p.jpg?ts=1791296836903",
      "lowest_size_price": null,
      "name": "FAUX LEATHER MINI DRESS",
      "old_price": null,
      "online_availability": "in_stock",
      "price": 59.9,
      "product_code": "04764201",
      "reference": "4764/201",
      "section": "WOMAN",
      "url": "https://www.zara.com/us/en/faux-leather-mini-dress-p04764201.html?v1=609450166"
    }
  ],
  "total_count": 17
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The unique numeric identifier of the Zara category returned in the query. |
| `country` | The two-letter country storefront code targeted for the request, such as us or uk. |
| `currency` | The ISO currency code for all product prices in the response, such as USD. |
| `next_page` | The page index for the next set of 100 items, or null if no further pages exist. |
| `results[].product_code` | The internal Zara product catalog code string. |
| `results[].price` | The current selling price of the item expressed as a floating-point number in the local currency. |
| `results[].old_price` | The previous pre-discount price of the item, or null if the item is not reduced. |
| `results[].colour` | The primary color name displayed for the specific product listing variant. |
| `results[].online_availability` | The current web store inventory state, such as in_stock. |
| `results[].url` | The direct web address to the product page on Zara's country website. |

### Notes

- Category IDs correspond to the v1 parameter in Zara URLs; you can discover these using [zara/categories](categories.md).
- Results do not include garment measurements, material breakdown, or individual size stock; fetch these using [zara/product](product.md).
- Pagination is 1-indexed and delivers up to 100 items per page; a null next_page indicates the final page of results.
- Country codes match Zara URL slugs, including uk for the United Kingdom instead of gb.
- Data comes from Zara and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zara/listing.json`](../../../catalog/models/zara/listing.json) · Store page: https://www.sandbase.ai/model/zara/listing
