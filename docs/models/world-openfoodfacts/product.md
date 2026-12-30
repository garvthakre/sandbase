# Open Food Facts Product API: pricing, parameters and code examples

`world-openfoodfacts/product` · data API · Open Food Facts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/open-food-facts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=world-openfoodfacts%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a barcode (or a world.openfoodfacts.org product URL) and want its nutrition facts, ingredients, allergens or scores.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=world-openfoodfacts%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=world-openfoodfacts%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "world-openfoodfacts/product", "barcode": "5449000000996"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('world-openfoodfacts/product', {'barcode': '5449000000996'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("world-openfoodfacts/product", {
  "barcode": "5449000000996"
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
	result, err := c.Run(ctx, "world-openfoodfacts/product", sandbase.Params{
		"barcode": "5449000000996",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/world-openfoodfacts/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A product page URL on any Open Food Facts country site, e.g. https://world.openfoodfacts.org/product/5449000000996/coca-cola or https://fr.openfoodfacts.org/produit/5449000000996. The barcode is taken from the path.  |
| `lang` | string |  | Two-letter language code (`lc`) for localised names; default `en`. Pattern: ^[a-z]{2}$.  |
| `barcode` | string |  | Product barcode: GTIN-8/12/13/14 (EAN, UPC) as digits, leading zeros kept. Open Food Facts normalises codes, so the returned `barcode` may carry extra leading zeros. Exactly one of `barcode` or `url`. Pattern:…  |
| `country` | string |  | Two-letter country code (`cc`) the site uses for country-dependent computations such as the Nutri-Score comparison country; default `us`. Pattern: ^[a-z]{2}$.  |

## Details

This API returns product details, nutrition tables, and ingredient breakdowns for a single packaged food item. It requires either a numeric barcode (GTIN-8, GTIN-12, GTIN-13, or GTIN-14) or an Open Food Facts product URL. You can optionally supply two-letter country and language codes to control localized names and comparison standards.

### Use cases

- Display nutritional facts and serving sizes when a user scans a food barcode in a mobile app.
- Screen packaged foods for declared allergens, traces, and specific food additives.
- Retrieve dietary classifications including Nutri-Score, Eco-Score, and NOVA processing group levels.
- Inspect parsed ingredient lists to estimate ingredient percentages and check vegan or vegetarian status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/world-openfoodfacts/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"barcode": "5449000000996"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `barcode` | string | No | Product barcode: GTIN-8/12/13/14 (EAN, UPC) as digits, leading zeros kept. Open Food Facts normalises codes, so the returned `barcode` may carry extra leading zeros. Exactly one of `barcode` or `url`. Pattern: ^[0-9]{8,14}$. |
| `country` | string | No | Two-letter country code (`cc`) the site uses for country-dependent computations such as the Nutri-Score comparison country; default `us`. Pattern: ^[a-z]{2}$. |
| `lang` | string | No | Two-letter language code (`lc`) for localised names; default `en`. Pattern: ^[a-z]{2}$. |
| `url` | string | No | A product page URL on any Open Food Facts country site, e.g. https://world.openfoodfacts.org/product/5449000000996/coca-cola or https://fr.openfoodfacts.org/produit/5449000000996. The barcode is taken from the path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additives_tags": [
    "en:e150d"
  ],
  "allergens_tags": [],
  "attribution": {
    "data_license": "ODbL 1.0",
    "images_license": "CC BY-SA 3.0",
    "source_url": "https://world.openfoodfacts.org/product/5449000000996",
    "text": "Data from Open Food Facts (https://world.openfoodfacts.org), licensed under the Open Database License (ODbL) with contents under the Database Contents Licens..."
  },
  "barcode": "5449000000996",
  "brands": "COCA-COLA SERVICES SA/NV",
  "brands_tags": [
    "COCA-COLA SERVICES SA/NV"
  ],
  "categories_tags": [
    "en:beverages-and-beverages-preparations"
  ],
  "completeness": 0.9,
  "countries_tags": [
    "en:albania"
  ],
  "created_t": 1339313745,
  "ecoscore_grade": "not-applicable",
  "generic_name": "Bebida refrescante aromatizada",
  "images": {
    "front": "https://images.openfoodfacts.org/images/products/544/900/000/0996/front_en.1129.400.jpg",
    "front_small": "https://images.openfoodfacts.org/images/products/544/900/000/0996/front_en.1129.200.jpg",
    "ingredients": "https://images.openfoodfacts.org/images/products/544/900/000/0996/ingredients_en.1172.400.jpg",
    "nutrition": "https://images.openfoodfacts.org/images/products/544/900/000/0996/nutrition_en.1173.400.jpg"
  },
  "ingredients": [
    {
      "id": "en:Agua carbonatada",
      "percent": null,
      "percent_estimate": 68.34,
      "sub_ingredient_count": 0,
      "text": "Agua carbonatada",
      "vegan": null,
      "vegetarian": null
    }
  ],
  "ingredients_analysis_tags": [
    "en:palm-oil-content-unknown"
  ],
  "ingredients_text": "Agua carbonatada, azúcar, colorante (E-150d), acidulante (ácido fosfórico), aromas naturales (contiene cafeína).",
  "labels_tags": [
    "fr:triman"
  ],
  "language": "en",
  "last_modified_t": 1797927592,
  "name": "Coca-Cola Original",
  "nova_group": 4,
  "nutrient_levels": {
    "fat": "low",
    "salt": "low",
    "saturated-fat": "low",
    "sugars": "high"
  },
  "nutriments": {
    "added-sugars": 10.9,
    "added-sugars_100g": 10.9,
    "added-sugars_serving": 36,
    "added-sugars_unit": "g",
    "added-sugars_value": 10.9,
    "carbohydrates": 10.9,
    "carbohydrates_100g": 10.9,
    "carbohydrates_serving": 36,
    "carbohydrates_unit": "g",
    "carbohydrates_value": 10.9,
    "energy": 185,
    "energy-kcal": 44,
    "energy-kcal_100g": 44,
    "energy-kcal_serving": 145,
    "energy-kcal_unit": "kcal",
    "energy-kcal_value": 44,
    "energy-kj": 185,
    "energy-kj_100g": 185,
    "energy-kj_serving": 610,
    "energy-kj_unit": "kJ",
    "energy-kj_value": 185,
    "energy_100g": 185,
    "energy_serving": 610,
    "energy_unit": "kJ",
    "energy_value": 185,
    "fat": 0,
    "fat_100g": 0,
    "fat_serving": 0,
    "fat_unit": "g",
    "fat_value": 0,
    "fruits-vegetables-legumes-estimate-from-ingredients_100g": 0,
    "fruits-vegetables-nuts-estimate-from-ingredients_100g": 0,
    "nova-group": 4,
    "nova-group_100g": 4,
    "nova-group_serving": 4,
    "nova-group_unit": "",
    "nova-group_value": 4,
    "proteins": 0,
    "proteins_100g": 0,
    "proteins_serving": 0
  },
  "nutriments_100g": {
    "carbohydrates": 10.9,
    "energy_kcal": 44,
    "energy_kj": 185,
    "fat": 0,
    "fiber": null,
    "proteins": 0,
    "salt": 0,
    "saturated_fat": 0,
    "sodium": 0,
    "sugars": 10.9
  },
  "nutriscore": {
    "grade": "e",
    "score": 12,
    "version": "2023"
  },
  "nutrition_data_per": "100g",
  "observed_at_ms": 1798478222008,
  "obsolete": false,
  "product_quantity": 330,
  "product_quantity_unit": "ml",
  "quantity": "330 ml",
  "serving_quantity": 330,
  "serving_quantity_unit": "ml",
  "serving_size": "1 portion (330 ml)",
  "stores_tags": [
    "Michus Supermercados"
  ],
  "traces_tags": [],
  "unique_scans_n": 570,
  "url": "https://world.openfoodfacts.org/product/5449000000996"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `barcode` | The normalized product barcode as an 8 to 14 digit string, potentially including prepended leading zeros. |
| `name` | The commercial name of the product in the requested language. |
| `nutriscore.grade` | The calculated Nutri-Score letter grade, typically ranging from 'a' to 'e'. |
| `nova_group` | The NOVA food processing classification number from 1 (unprocessed) to 4 (ultra-processed). |
| `nutrient_levels` | Categorical ratings ('low', 'moderate', or 'high') for key nutrients such as fat, saturated-fat, salt, and sugars. |
| `ingredients[].text` | The plain-text name of an individual parsed ingredient. |
| `ingredients[].percent_estimate` | The estimated percentage weight of the ingredient within the product. |
| `nutriments_100g` | A normalized object containing energy (in kcal and kJ), macronutrients, and minerals calculated per 100 grams. |
| `images.front` | URL to the primary front packaging image of the product. |
| `attribution.data_license` | The legal license governing the product data, such as ODbL 1.0. |

### Notes

- You must provide exactly one identifier: either a numeric `barcode` or a full product page `url`.
- Open Food Facts normalizes barcode identifiers, so the returned `barcode` field may include extra leading zeros not present in your request.
- If you do not have a barcode or URL and need to look up products by name or brand, use [world-openfoodfacts/search](search.md) first.
- Data comes from Open Food Facts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/world-openfoodfacts/product.json`](../../../catalog/models/world-openfoodfacts/product.json) · Store page: https://www.sandbase.ai/model/world-openfoodfacts/product
