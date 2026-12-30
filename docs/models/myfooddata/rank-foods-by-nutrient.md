# MyFoodData Rank Foods by Nutrient API: pricing, parameters and code examples

`myfooddata/rank-foods-by-nutrient` · data API · MyFoodData · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/myfooddata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfooddata%2Frank-foods-by-nutrient#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Answer dietary ranking questions like 'fruits highest in vitamin C', 'vegetables highest in iron per 100g', or 'low-sodium beans and lentils'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Frank-foods-by-nutrient#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Frank-foods-by-nutrient#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfooddata/rank-foods-by-nutrient", "food_group": "fruits", "nutrient": "vitamin-c", "order": "highest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfooddata/rank-foods-by-nutrient', {'food_group': 'fruits', 'nutrient': 'vitamin-c', 'order': 'highest'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfooddata/rank-foods-by-nutrient", {
  "food_group": "fruits",
  "nutrient": "vitamin-c",
  "order": "highest"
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
	result, err := c.Run(ctx, "myfooddata/rank-foods-by-nutrient", sandbase.Params{
		"food_group": "fruits",
		"nutrient": "vitamin-c",
		"order": "highest",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfooddata/rank-foods-by-nutrient` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A tools.myfooddata.com/nutrient-ranking-tool/<nutrient>/<food_group>/<order>/... URL.  |
| `limit` | number |  | Number of ranked foods to return (1 to 100; default 20).  |
| `order` | string |  | Sort direction: 'highest' (default) or 'lowest'.  |
| `serving` | string |  | Serving size basis: 'grams' (per 100g, default), 'household', 'calories' (per 200 kcal), or 'ounces'.  |
| `database` | string |  | USDA database filter: 'common' (default), 'sr' (Standard Release), 'fndds', or 'branded'.  |
| `nutrient` | string |  | Nutrient slug, e.g. 'protein', 'vitamin-c', 'iron', 'potassium', 'fiber', 'calcium', 'magnesium', 'vitamin-d', 'vitamin-b12', 'omega-3', 'calories', 'sodium', 'sugar'. Pattern: ^[a-z0-9-]+$.  |
| `food_group` | string |  | Food group slug (default 'all'), e.g. 'all', 'fruits', 'vegetables', 'meats', 'fish', 'dairy-and-egg-products', 'beans-and-lentils', 'nuts-and-seeds', 'grains-and-pasta', 'spices-and-herbs', 'beverages'. Pattern:…  |
| `continuation` | string |  | Offset cursor from a previous call.  |

## Details

This API returns ranked lists of foods sorted by their concentration of a specific nutrient, such as protein, fiber, or vitamin C. It requires a target nutrient slug or a ranking tool URL, and optionally accepts filters for food groups, serving size metrics, and USDA database sources.

### Use cases

- Identify fruits with the highest vitamin C concentration per 100 grams.
- List low-sodium beans and lentils for heart-healthy meal planning.
- Find top vegetable sources for iron to support plant-based dietary requirements.
- Rank foods by protein density relative to a 200-calorie serving.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfooddata/rank-foods-by-nutrient" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"food_group": "fruits", "nutrient": "vitamin-c", "order": "highest"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Offset cursor from a previous call. |
| `database` | string | No | USDA database filter: 'common' (default), 'sr' (Standard Release), 'fndds', or 'branded'. |
| `food_group` | string | No | Food group slug (default 'all'), e.g. 'all', 'fruits', 'vegetables', 'meats', 'fish', 'dairy-and-egg-products', 'beans-and-lentils', 'nuts-and-seeds', 'grains-and-pasta', 'spices-and-herbs', 'beverages'. Pattern: ^[a-z0-9-]+$. |
| `limit` | number | No | Number of ranked foods to return (1 to 100; default 20). |
| `nutrient` | string | No | Nutrient slug, e.g. 'protein', 'vitamin-c', 'iron', 'potassium', 'fiber', 'calcium', 'magnesium', 'vitamin-d', 'vitamin-b12', 'omega-3', 'calories', 'sodium', 'sugar'. Pattern: ^[a-z0-9-]+$. |
| `order` | string | No | Sort direction: 'highest' (default) or 'lowest'. |
| `serving` | string | No | Serving size basis: 'grams' (per 100g, default), 'household', 'calories' (per 200 kcal), or 'ounces'. |
| `url` | string | No | A tools.myfooddata.com/nutrient-ranking-tool/<nutrient>/<food_group>/<order>/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://tools.myfooddata.com/nutrient-ranking-tool/vitamin-c/fruits/highest",
  "continuation": "20",
  "database": "common",
  "food_group": "fruits",
  "nutrient": "vitamin-c",
  "offset": 0,
  "order": "highest",
  "results": [
    {
      "brand_owner": null,
      "daily_value_pct": 1864,
      "database_name": "Standard Release (Common)",
      "fdc_id": 171686,
      "name": "Acerola, (west indian cherry), raw",
      "nutrient_label": "Vitamin C",
      "nutrient_unit": "mg",
      "nutrient_value": 1677.6,
      "rank": 1,
      "serving_description": "1 cup",
      "serving_weight_g": 98,
      "short_name": "Acerola, (west indian cherry), raw",
      "url": "https://tools.myfooddata.com/nutrition-facts/171686/wt1/1"
    }
  ],
  "serving": "grams",
  "title": "Fruits Highest in Vitamin C"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Human-readable summary describing the applied nutrient, food group, and ranking direction. |
| `continuation` | Cursor token passed into subsequent requests to retrieve the next page of results. |
| `results[].rank` | Integer position of the food item within the sorted ranking. |
| `results[].fdc_id` | FoodData Central unique identifier for the food item. |
| `results[].name` | Full descriptive name of the food item from the source database. |
| `results[].nutrient_value` | Amount of the target nutrient present in the specified serving size. |
| `results[].nutrient_unit` | Unit of measurement for the nutrient value, such as mg or g. |
| `results[].daily_value_pct` | Percentage of the recommended daily intake value provided by this serving. |
| `results[].serving_description` | Household or reference measure used for the serving, such as '1 cup' or '100 grams'. |
| `results[].serving_weight_g` | Total weight of the evaluated serving size expressed in grams. |

### Notes

- Results can be paged by passing the string returned in `continuation` as the continuation parameter in the next call.
- The `limit` parameter accepts integers between 1 and 100, defaulting to 20.
- Serving comparisons can be standardized using `grams` (per 100g), `calories` (per 200 kcal), `household`, or `ounces`.
- Use the `fdc_id` from the results with [myfooddata/get-food-nutrition](get-food-nutrition.md) to fetch a complete macro and micronutrient profile for any ranked item.
- Data comes from MyFoodData and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfooddata/rank-foods-by-nutrient.json`](../../../catalog/models/myfooddata/rank-foods-by-nutrient.json) · Store page: https://www.sandbase.ai/model/myfooddata/rank-foods-by-nutrient
