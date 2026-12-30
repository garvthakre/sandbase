# Zara Product API: pricing, parameters and code examples

`zara/product` · data API · Zara · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zara.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zara%2Fproduct#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Price, colours, sizes, fabric or online availability of a product whose reference or address is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zara%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zara%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zara/product", "country": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zara/product', {'country': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zara/product", {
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
	result, err := c.Run(ctx, "zara/product", sandbase.Params{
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

Same call via the path form: `POST /v1/api/zara/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Product address, e.g. https://www.zara.com/us/en/satin-lace-dress-p09671581.html. Its v1 picks the colour. Its country must equal country.  |
| `country` | string | yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu…  |
| `language` | string |  | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it.  |
| `reference` | string |  | Label reference such as 9671/581, or the number after -p in the address such as 09671581. No colour part. Give this or url.  |

## Details

The Zara Product API retrieves complete product details from a specific country's Zara website, including prices, all color options, image galleries, and fabric compositions. It requires a target country code along with either a product reference code or a direct Zara product URL. The endpoint also provides size-level details, including online home-delivery stock availability.

### Use cases

- Monitor active and promotional prices for specific items across different country stores.
- Track home-delivery stock availability across all sizes and color variations of an item.
- Collect high-resolution product photography and descriptions for catalog enrichment.
- Inspect fabric and material percentages by garment section for product classification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zara/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "us", "reference": "0686/767"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | Zara country site, as in its addresses: ad ae al am ao ar at au az ba be bg bh br by ca ch cl co cr cy cz de dk do dz ec ee eg es fi fr ge gr gt hk hn hr hu ic (Canary Islands) id ie il in is it jo jp kr kw kz lb lt lu lv ma mc me mk mo mt mx my ni nl no nz om pa pe ph pl pr pt py qa ro rs sa se sg si sk sv th tn tr tw ua uk (not gb) us uy ve vn xe (Abu Dhabi and other emirates) xk za. Prices, range and stock differ by country. |
| `language` | string | No | Language of names and fabrics, e.g. en, de, pl. Default en, which every site offers; with url, the language in it. |
| `reference` | string | No | Label reference such as 9671/581, or the number after -p in the address such as 09671581. No colour part. Give this or url. |
| `url` | string | No | Product address, e.g. https://www.zara.com/us/en/satin-lace-dress-p09671581.html. Its v1 picks the colour. Its country must equal country. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "colours": [
    {
      "announced_price": null,
      "colour_code": "500",
      "colour_id": 605260205,
      "description": "Baby muslin cloths made of cotton with small contrasting dots. The set includes 3 pieces.",
      "discount_percent": null,
      "hex": "#D5D5CF",
      "images": [
        "https://static.zara.net/assets/public/5ddd/8e87/075545558553/6e675e716507/1688021047507/1688021047507.jpg?ts=1693935164722"
      ],
      "name": "Green",
      "old_price": null,
      "original_price": null,
      "price": 22.9,
      "sizes": [
        {
          "name": "21.5 x 21.5 \"",
          "old_price": null,
          "online_availability": "in_stock",
          "orderable_online": true,
          "price": 22.9,
          "sku": 605253009
        }
      ],
      "url": "https://www.zara.com/us/en/multicolored-baby-muslin-cloths--pack-of-3--p40686767.html?v1=605260205"
    }
  ],
  "composition": [
    {
      "area": null,
      "materials": [
        {
          "material": "cotton",
          "percentage": "100%"
        }
      ],
      "part": "OUTER SHELL"
    }
  ],
  "country": "us",
  "currency": "USD",
  "family": "TOWEL",
  "language": "en",
  "name": "MULTICOLORED BABY MUSLIN CLOTHS (PACK OF 3)",
  "observed_at_ms": 1798477265325,
  "product_code": "40686767",
  "reference": "0686/767",
  "section": "HOME",
  "selected_colour_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Full product title as displayed on the specified country site in the chosen language. |
| `reference` | Product reference string matching the label identifier without color codes, formatted like 0686/767. |
| `currency` | Three-letter ISO currency code used for prices on the selected country site. |
| `colours[].colour_id` | Unique numeric identifier for the color option, matching the v1 query parameter in Zara URLs. |
| `colours[].price` | Current selling price for this color variant as a float. |
| `colours[].images[]` | Direct URLs pointing to high-resolution product images on Zara's CDN. |
| `colours[].sizes[].online_availability` | Online stock status for home delivery, such as 'in_stock'. |
| `colours[].sizes[].sku` | Unique numeric stock keeping unit identifier for the specific size. |
| `composition[].materials[]` | Array containing material names and their proportion strings (e.g., '100%') for a garment part. |

### Notes

- You must provide either 'reference' (without color suffix) or 'url'; when providing 'url', its country must match the 'country' parameter.
- Online availability only reflects stock for home delivery and does not indicate physical in-store inventory.
- Garment measurements and individual store stocks are not available from any Zara endpoint.
- To discover valid product references or URLs to pass to this endpoint, browse via [zara/categories](categories.md) and [zara/listing](listing.md).
- Data comes from Zara and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zara/product.json`](../../../catalog/models/zara/product.json) · Store page: https://www.sandbase.ai/model/zara/product
