# MyFoodData Get Food Nutrition API: pricing, parameters and code examples

`myfooddata/get-food-nutrition` · data API · MyFoodData · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/myfooddata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfooddata%2Fget-food-nutrition#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Get the full nutrition profile and serving-weight table for a known USDA FDC ID (from search_foods, rank_foods_by_nutrient, or lookup_barcode) or a MyFoodData nutrition-facts URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Fget-food-nutrition#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Fget-food-nutrition#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfooddata/get-food-nutrition", "fdc_id": "171705"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfooddata/get-food-nutrition', {'fdc_id': '171705'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfooddata/get-food-nutrition", {
  "fdc_id": "171705"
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
	result, err := c.Run(ctx, "myfooddata/get-food-nutrition", sandbase.Params{
		"fdc_id": "171705",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfooddata/get-food-nutrition` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tools.myfooddata.com/nutrition-facts/<fdc_id>/... URL.  |
| `fdc_id` | string |  | USDA FoodData Central ID (e.g. '171705'). Pattern: ^[0-9]+$.  |

## Details

The MyFoodData Get Food Nutrition API returns complete nutritional information, serving weights, and identity metadata for a specified food item. It accepts either a numeric USDA FoodData Central ID (FDC ID) or a full MyFoodData nutrition facts URL. The returned data includes standard serving units alongside normalized per-100g measurements for macronutrients, vitamins, and minerals.

### Use cases

- Displaying detailed nutrition facts labels and micronutrient breakdowns for individual ingredients.
- Converting recipe ingredient quantities into precise gram weights and calorie counts using the serving size options.
- Retrieving the full nutrient breakdown of a packaged product after identifying its FDC ID through a barcode scan.
- Tracking net carbs, PRAL scores, and individual fatty acid profiles in dietary management applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfooddata/get-food-nutrition" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fdc_id": "171705"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `fdc_id` | string | No | USDA FoodData Central ID (e.g. '171705'). Pattern: ^[0-9]+$. |
| `url` | string | No | A tools.myfooddata.com/nutrition-facts/<fdc_id>/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand_owner": null,
  "data_type": "sr_legacy_food",
  "database_name": "Standard Release (Common)",
  "default_serving": {
    "description": "1 avocado, ns as to florida or california",
    "key": "wt4",
    "weight_g": 201
  },
  "fdc_id": 171705,
  "gtin_upc": null,
  "ingredients": null,
  "minerals_per_100g": {
    "calcium_mg": 12,
    "copper_mg": 0.19,
    "iron_mg": 0.55,
    "magnesium_mg": 29,
    "manganese_mg": 0.142,
    "phosphorus_mg": 52,
    "potassium_mg": 485,
    "selenium_mcg": 0.4,
    "sodium_mg": 7,
    "zinc_mg": 0.64
  },
  "name": "Avocados, raw, all commercial varieties",
  "ndb_number": 171705,
  "nutrients_per_100g": {
    "added_sugar_g": null,
    "alcohol_g": 0,
    "caffeine_mg": 0,
    "calories_kcal": 160,
    "carbohydrates_g": 8.53,
    "cholesterol_mg": 0,
    "fat_g": 14.66,
    "fiber_g": 6.7,
    "monounsaturated_fat_g": 9.799,
    "net_carbs_g": 1.83,
    "omega3_g": 0.125,
    "omega6_g": 1.674,
    "polyunsaturated_fat_g": 1.816,
    "pral_score": -8.248,
    "protein_g": 2,
    "saturated_fat_g": 2.126,
    "starch_g": 0.11,
    "sugar_g": 0.66,
    "trans_fat_g": 0,
    "water_g": 73.23
  },
  "serving_sizes": [
    {
      "description": "100 grams",
      "key": "100g",
      "weight_g": 100
    }
  ],
  "short_name": "Avocados",
  "url": "https://tools.myfooddata.com/nutrition-facts/171705/wt4/1",
  "vitamins_per_100g": {
    "choline_mg": 14.2,
    "folate_dfe_mcg": 81,
    "niacin_b3_mg": 1.738,
    "pantothenic_acid_b5_mg": 1.389,
    "riboflavin_b2_mg": 0.13,
    "thiamin_b1_mg": 0.067,
    "vitamin_a_rae_mcg": 7,
    "vitamin_b12_mcg": 0,
    "vitamin_b6_mg": 0.257,
    "vitamin_c_mg": 10,
    "vitamin_d_mcg": 0,
    "vitamin_e_mg": 2.07,
    "vitamin_k_mcg": 21
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fdc_id` | The numeric USDA FoodData Central identifier for the food record. |
| `name` | The full descriptive name of the food item in the source database. |
| `default_serving.weight_g` | The weight in grams associated with the food item's primary default serving portion. |
| `serving_sizes[].weight_g` | The weight in grams for a specific household measure or alternative serving portion. |
| `nutrients_per_100g.calories_kcal` | Total energy content measured in kilocalories per 100 grams of food. |
| `nutrients_per_100g.net_carbs_g` | Calculated net carbohydrates (total carbohydrates minus dietary fiber) in grams per 100 grams. |
| `minerals_per_100g.potassium_mg` | Amount of potassium present, measured in milligrams per 100 grams. |
| `vitamins_per_100g.vitamin_c_mg` | Amount of vitamin C present, measured in milligrams per 100 grams. |

### Notes

- Requests accept either a numeric `fdc_id` string matching `^[0-9]+$` or a full `tools.myfooddata.com/nutrition-facts/` URL.
- All nutrient, mineral, and vitamin values are normalized to a standard 100-gram serving; use `serving_sizes[].weight_g` to calculate totals for specific portions.
- You can discover valid FDC IDs using the [myfooddata/search-foods](search-foods.md) or [myfooddata/lookup-barcode](lookup-barcode.md) endpoints.
- Data comes from MyFoodData and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfooddata/get-food-nutrition.json`](../../../catalog/models/myfooddata/get-food-nutrition.json) · Store page: https://www.sandbase.ai/model/myfooddata/get-food-nutrition
