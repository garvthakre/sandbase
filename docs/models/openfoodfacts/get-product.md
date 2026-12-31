# Open Food Facts Product Details API: pricing, parameters and code examples

`openfoodfacts/get-product` · data API · Open Food Facts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-food-facts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openfoodfacts%2Fget-product#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Fetch nutrition facts, ingredients, allergens, or Nutri-Score for a known barcode or Open Food Facts product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openfoodfacts%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openfoodfacts%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openfoodfacts/get-product", "barcode": "3017620422003"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openfoodfacts/get-product', {'barcode': '3017620422003'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openfoodfacts/get-product", {
  "barcode": "3017620422003"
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
	result, err := c.Run(ctx, "openfoodfacts/get-product", sandbase.Params{
		"barcode": "3017620422003",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openfoodfacts/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An openfoodfacts.org product URL containing the barcode.  |
| `barcode` | string |  | Product barcode (EAN-13, UPC-A, etc.), e.g. 3017620422003.  |

## Details

This API returns detailed product information including nutritional values, ingredient lists, allergens, and quality scores like Nutri-Score and Eco-Score. It requires either a product barcode or an Open Food Facts product URL as input.

### Use cases

- Scan a food package barcode in a grocery app to display allergens and ingredient warnings.
- Log per-100g macronutrients and calories into a fitness or diet tracking application.
- Categorize pantry items by their NOVA processing classification and Nutri-Score grade.
- Populate product catalogs with packaging labels, brand names, and product images.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openfoodfacts/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"barcode": "3017620422003"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `barcode` | string | No | Product barcode (EAN-13, UPC-A, etc.), e.g. 3017620422003. |
| `url` | string | No | An openfoodfacts.org product URL containing the barcode. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allergens": "milk, nuts, soybeans",
  "brands": "Ferrero, Nutella",
  "categories": "Desserts, Cocoa and hazelnuts spreads, Confectionary based spreads",
  "code": "3017620422003",
  "countries": "Belgium, France, Germany, Luxembourg",
  "ecoscore_grade": "f",
  "image_url": "https://images.openfoodfacts.org/images/products/301/762/042/2003/front_en.879.400.jpg",
  "ingredients_text": "sugar, palm oil, HAZELNUTS (13%), skimmed MILK powder (8.7%), low-fat cocoa (7.4%), emulsifiers: lecithins (SOYA), vanillin.",
  "labels": "Vegetarian, No gluten, Triman",
  "nova_group": 4,
  "nutriments": {
    "carbohydrates_100g": 57.5,
    "energy_kcal_100g": 539,
    "fat_100g": 30.9,
    "fiber_100g": 0,
    "proteins_100g": 6.3,
    "salt_100g": 0.107,
    "saturated_fat_100g": 10.6,
    "sugars_100g": 56.3
  },
  "nutriscore_grade": "e",
  "product_name": "Nutella",
  "product_url": "https://world.openfoodfacts.org/product/3017620422003",
  "quantity": "400 g e",
  "serving_size": null,
  "source_url": "https://world.openfoodfacts.org/api/v2/product/3017620422003.json?fields=code,product_name,brands,categories,categories_tags,nutriscore_grade,ecoscore_grade,..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The product barcode string, such as an EAN-13 or UPC-A code. |
| `product_name` | The common commercial name of the product. |
| `allergens` | Comma-separated list of allergens declared on the product. |
| `ingredients_text` | The full ingredient list as printed on the packaging. |
| `nutriscore_grade` | The single-letter Nutri-Score rating from a to e. |
| `nova_group` | The NOVA food processing classification level as an integer from 1 to 4. |
| `ecoscore_grade` | The single-letter environmental impact score grade. |
| `nutriments.energy_kcal_100g` | Total energy content measured in kilocalories per 100 grams. |
| `nutriments.sugars_100g` | Total sugar content measured in grams per 100 grams. |

### Notes

- Requests accept either a standard numeric barcode or a full openfoodfacts.org product URL.
- Nutrient values inside the nutriments object are standardized to amounts per 100 grams.
- Fields such as serving_size can return null if not provided on the packaging or recorded in the dataset.
- If you need to discover barcodes by keyword or brand instead of looking up a known product, use [openfoodfacts/search-products](search-products.md).
- Data comes from Open Food Facts and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openfoodfacts/get-product.json`](../../../catalog/models/openfoodfacts/get-product.json) · Store page: https://www.sandbase.ai/model/openfoodfacts/get-product
