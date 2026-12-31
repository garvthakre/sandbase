# MercadoCar Brazil Product Details API: pricing, parameters and code examples

`mercadocar-com-br/get-product` · data API · MercadoCar Brazil · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercadocar-brazil.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadocar-com-br%2Fget-product#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving manufacturer, part number (MPN), BRL price, installment options, stock availability, vehicle compatibility, and categories for a specific mercadocar.com.br product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadocar-com-br%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadocar-com-br%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadocar-com-br/get-product", "slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadocar-com-br/get-product', {'slug': 'filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadocar-com-br/get-product", {
  "slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001"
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
	result, err := c.Run(ctx, "mercadocar-com-br/get-product", sandbase.Params{
		"slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadocar-com-br/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full mercadocar.com.br product URL.  |
| `slug` | string |  | Product URL slug (e.g. filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001).  |

## Details

The MercadoCar Brazil Get Product API returns detailed information for automotive parts listed on mercadocar.com.br, including pricing, stock status, vehicle applications, and specifications. It requires either the product URL slug or the full product URL as an input identifier.

### Use cases

- Checking current stock availability and BRL retail prices for automotive replacement parts.
- Matching vehicle models and years against part reference numbers and compatibility notes in product descriptions.
- Extracting manufacturer names and part numbers (MPNs) to catalog inventory across vendors.
- Displaying payment installment conditions and product imagery in an automotive parts aggregation portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadocar-com-br/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Product URL slug (e.g. filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001). |
| `url` | string | No | Full mercadocar.com.br product URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "availability": "Estoque Disponível",
  "categories": [
    "Motor"
  ],
  "description": "Aplicável ao(s) veículo(s): DAF CF85 (2015 - 2020) DAF XF105 (2013 - 2020) Códigos de referência: DAF: 1922496 MANN HUMMEL: ZR905Z MERCADOCAR: 0362.0312.5025...",
  "image_url": "https://stgecomm.blob.core.windows.net/imagesprod2/0576913_filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001_450.jpeg",
  "installments": "3x R$ 76,63 sem juros",
  "manufacturer": "WEGA MOTORS",
  "name": "Filtro Rotattivo DAF CF85/XF105 - WEGA MOTORS WOR5001",
  "part_number": "WOR5001",
  "price_brl": 229.9,
  "price_display": "R$ 229,90",
  "product_id": "2873481",
  "slug": "filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001",
  "source_url": "https://www.mercadocar.com.br/filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001",
  "url": "https://www.mercadocar.com.br/filtro-rotattivo-daf-cf85xf105-wega-motors-wor5001"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `availability` | Stock availability status as displayed on the store, such as 'Estoque Disponível'. |
| `categories[]` | Breadcrumb navigation category names categorizing the part, from general system to specific component. |
| `description` | Full text description including vehicle applications, supported model years, and cross-reference codes. |
| `image_url` | Direct URL pointing to the primary product image asset. |
| `installments` | Installment payment terms showing installment count, monthly value in BRL, and interest conditions. |
| `manufacturer` | Brand or manufacturer of the automotive component. |
| `part_number` | Manufacturer part number (MPN) for the component. |
| `price_brl` | Numeric price of the item in Brazilian Reais (BRL). |
| `product_id` | Unique internal identifier assigned by MercadoCar as a string. |
| `slug` | URL slug identifying the product path on the site. |

### Notes

- Requests accept either the 'slug' string or the complete 'url' pointing to the product page.
- Product descriptions typically embed reference codes for OEMs and third-party manufacturers alongside vehicle model years.
- To find product slugs by keyword or category, query the [mercadocar-com-br/search-products](search-products.md) endpoint first.
- Data comes from MercadoCar Brazil and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadocar-com-br/get-product.json`](../../../catalog/models/mercadocar-com-br/get-product.json) · Store page: https://www.sandbase.ai/model/mercadocar-com-br/get-product
