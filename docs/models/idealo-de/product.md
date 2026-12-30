# idealo Germany Product API: pricing, parameters and code examples

`idealo-de/product` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for a product id from search_products.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/product", "product_id": "6086249"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/product', {'product_id': '6086249'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/product", {
  "product_id": "6086249"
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
	result, err := c.Run(ctx, "idealo-de/product", sandbase.Params{
		"product_id": "6086249",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `product_id` | string | yes | idealo product id, e.g. 200560478. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves comprehensive details for a specific product on idealo Germany using its numeric product ID. It returns product specifications, technical datasheets, review breakdowns, pros and cons, frequently asked questions, and the currently lowest available offer with associated merchant and shipping details.

### Use cases

- Enriching an internal product catalog with structured technical specifications and grouped attributes.
- Displaying the current lowest price, merchant name, and shipping fee for a tracked item.
- Aggregating customer sentiment using extracted pros, cons, and star rating distributions.
- Answering user inquiries on product pages with curated question-and-answer pairs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "6086249"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | Yes | idealo product id, e.g. 200560478. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cons": [
    "Mainstream-Duft"
  ],
  "country": "DE",
  "currency": "EUR",
  "datasheet": [
    {
      "attributes": [
        {
          "name": "Duftwirkung",
          "values": [
            "maskulin"
          ]
        }
      ],
      "group": "Duftbeschreibung"
    }
  ],
  "observed_at_ms": 1798473886316,
  "product": {
    "base_price_formatted": "799,90 €/Liter",
    "category_id": "8694",
    "characteristics": [
      "Eau de Parfum für Männer (EdP)"
    ],
    "delivery_information": null,
    "delivery_status": null,
    "id": "6086249",
    "image_url": "https://cdn.idealo.com/folder/Product/6086/2/6086249/s1_produktbild_mittelgross/dior-sauvage-eau-de-parfum-100ml.jpg",
    "last_updated": null,
    "main_product_id": "6029546",
    "offer_count": 11,
    "offer_key": "a42480c2675a5a353a39866977c0c75d",
    "price_amount": 79.99,
    "price_formatted": "79,99 €",
    "rating_percent": 90,
    "review_count": 100,
    "shipping_costs": "0,00 €",
    "shipping_free": false,
    "shop_id": "335019",
    "shop_name": "teorant.de",
    "shop_url": null,
    "subheading": null,
    "test_rating": null,
    "title": "Dior Sauvage Eau de Parfum (100ml)",
    "type": "PRODUCT",
    "url": "https://www.idealo.de/preisvergleich/OffersOfProduct/6086249_-sauvage-eau-de-parfum-100ml-dior.html",
    "used_only": false
  },
  "pros": [
    "für viele Situationen geeignet"
  ],
  "questions_and_answers": [
    {
      "answer": "Tonangebend in diesem Herrenduft sind spritzige Bergamotte und tief-warme Vanille. Durch würzige Nuancen von Pfeffer, Lavendel und Sternanis werden die beide...",
      "question": "Welche Duftnoten enthält das Dior Sauvage Eau de Parfum?"
    }
  ],
  "review_summary": {
    "average": 4.22,
    "distribution": {
      "1": 1,
      "4": 3,
      "5": 5
    },
    "total_count": 9
  },
  "test_reports": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product.id` | The unique numeric identifier of the product on idealo. |
| `product.title` | The full commercial name and variant description of the product. |
| `product.price_amount` | The current lowest available item price as a float in the response currency. |
| `product.shop_name` | The name of the merchant offering the lowest price listed in product.price_amount. |
| `product.offer_count` | The total number of merchant offers currently available for this product. |
| `datasheet[].attributes[]` | Technical and descriptive specifications split into name and array of string values. |
| `pros[]` | List of positive product characteristics summarized from editorial and customer reviews. |
| `cons[]` | List of negative points or drawbacks noted for the product. |
| `review_summary.average` | The mean customer review score on a 5-point scale. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the product details were fetched. |

### Notes

- The required product_id parameter must be a numeric string matching the pattern ^[0-9]{1,12}$, which can be discovered via [idealo-de/search-products](search-products.md).
- Only the single lowest offer is returned inside the product object; retrieve the full merchant price list using [idealo-de/product-offers](product-offers.md).
- Fields such as test_reports, delivery_information, or shop_url can return null when no relevant data or external reviews exist.
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/product.json`](../../../catalog/models/idealo-de/product.json) · Store page: https://www.sandbase.ai/model/idealo-de/product
