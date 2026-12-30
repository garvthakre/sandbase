# MercadoCar Brazil Search Products API: pricing, parameters and code examples

`mercadocar-com-br/search-products` · data API · MercadoCar Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercadocar-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadocar-com-br%2Fsearch-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding auto parts, filters, brakes, and accessories on mercadocar.com.br with BRL prices and product links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadocar-com-br%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadocar-com-br%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadocar-com-br/search-products", "query": "filtro"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadocar-com-br/search-products', {'query': 'filtro'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadocar-com-br/search-products", {
  "query": "filtro"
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
	result, err := c.Run(ctx, "mercadocar-com-br/search-products", sandbase.Params{
		"query": "filtro",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadocar-com-br/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | One-based page number (default 1).  |
| `limit` | number |  | Maximum items to return from the page (default 24, max 24).  |
| `query` | string | yes | Search keyword or part code (e.g. filtro, pastilha de freio, WOR5001).  |

## Details

This API searches automotive parts, accessories, and maintenance components on MercadoCar Brazil using keywords or part codes. It returns product listings with catalog identifiers, direct product links, image URLs, and pricing in Brazilian Real. Requests require a search query, with optional parameters to handle pagination and page limits.

### Use cases

- Looking up automotive replacement parts by manufacturer part codes like WOR5001 or FCG3000.
- Monitoring Brazilian Real (BRL) retail prices and stock availability across MercadoCar catalog categories.
- Enriching an auto repair shop estimation tool with part names, image links, and store URLs.
- Gathering product IDs and slugs to fetch complete specifications from individual item pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadocar-com-br/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "filtro"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return from the page (default 24, max 24). |
| `page` | number | No | One-based page number (default 1). |
| `query` | string | Yes | Search keyword or part code (e.g. filtro, pastilha de freio, WOR5001). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "next_page": 2
  },
  "item_count": 24,
  "items": [
    {
      "image_url": "https://stgecomm.blob.core.windows.net/imagesprod2/0576913_filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001_360.jpeg",
      "name": "Filtro Rotattivo DAF CF85/XF105 - WEGA MOTORS WOR5001",
      "price_brl": 229.9,
      "price_display": "R$ 229,90",
      "product_id": "2873481",
      "slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001",
      "url": "https://www.mercadocar.com.br/filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001"
    }
  ],
  "page": 1,
  "query": "filtro",
  "source_url": "https://www.mercadocar.com.br/search?q=filtro&pagenumber=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.next_page` | The page number to supply in the next request to retrieve the subsequent batch of results. |
| `item_count` | The number of product items returned in the current page response. |
| `items[].product_id` | The unique internal catalog identifier assigned to the product. |
| `items[].name` | The complete title of the product, typically including vehicle compatibility, brand, and part code. |
| `items[].price_brl` | The current selling price formatted as a floating-point number in Brazilian Real. |
| `items[].slug` | The URL-friendly product identifier string used in site navigation. |
| `items[].url` | The direct web address to the product's detail page on mercadocar.com.br. |
| `items[].image_url` | The hosted image URL for the product's primary catalog photo. |
| `source_url` | The public search page URL corresponding to the submitted query and page number. |

### Notes

- Pagination uses 1-based indexing via the `page` parameter, with results advancing based on `continuation.next_page`.
- The `limit` parameter accepts a maximum of 24 items per page, which is also the default page size.
- To view extended item specifications, pass the retrieved product slug or identifier to [mercadocar-com-br/get-product](get-product.md).
- Data comes from MercadoCar Brazil and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadocar-com-br/search-products.json`](../../../catalog/models/mercadocar-com-br/search-products.json) · Store page: https://www.sandbase.ai/model/mercadocar-com-br/search-products
