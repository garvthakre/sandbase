# Canadian Nutrient File, Health Canada Get Food API: pricing, parameters and code examples

`food-nutrition-canada-ca/get-food` · data API · Canadian Nutrient File, Health Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-nutrient-file-health-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=food-nutrition-canada-ca%2Fget-food#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search_foods` or `search_foods_by_nutrient` returned a food code, or when the user pastes a food-nutrition.canada.ca serving-portion or nutrientReport URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fget-food#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fget-food#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "food-nutrition-canada-ca/get-food", "food_code": 61}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('food-nutrition-canada-ca/get-food', {'food_code': 61})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("food-nutrition-canada-ca/get-food", {
  "food_code": 61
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
	result, err := c.Run(ctx, "food-nutrition-canada-ca/get-food", sandbase.Params{
		"food_code": 61,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/food-nutrition-canada-ca/get-food` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A CNF page URL carrying the food code: https://food-nutrition.canada.ca/cnf-fce/serving-portion?id={food_code} or .../nutrientReport-rapportAliment?food-aliment-id={food_code}&id=...  |
| `lang` | string |  | Language of the description, nutrient names, measure, refuse, yield and source texts.  |
| `measure` | string |  | One of the food's measure names as the CNF writes them (e.g. '250ml', '100ml diced', '1 slice'); spaces, commas and case are ignored. Adds `value_per_measure` to every nutrient row and sets `selected_measure`.  |
| `food_code` | number |  | CNF food code (e.g. 61 Milk, fluid, partly skimmed, 2% M.F.; 119 Cheese, cheddar). Give this or `url`.  |
| `nutrient_ids` | array |  | Return only these CNF nutrient ids (`nutrient_name_id` from `list_nutrients`). An id that is not in the CNF nutrient dictionary is invalid input; a known nutrient the CNF does not report for this food is simply absent.  |

## Details

This endpoint returns the complete Canadian Nutrient File (CNF) record for a single food item, including its nutritional composition per 100 grams, standard serving measures, refuse portions, and yields. It accepts either an integer food code or a CNF web page URL, with optional filters for language, specific nutrient IDs, and portion measure conversions. Unreported nutrients are omitted rather than zero-filled.

### Use cases

- Retrieve comprehensive macro- and micronutrient profiles for a food selected from search results.
- Convert nutrient quantities from per-100g baselines to standard household serving sizes like slices or millilitres.
- Parse food nutrition records directly from pasted CNF serving-portion or nutrientReport URLs.
- Calculate net edible weight by evaluating reported refuse percentages for whole ingredients.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/food-nutrition-canada-ca/get-food" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"food_code": 61}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `food_code` | number | No | CNF food code (e.g. 61 Milk, fluid, partly skimmed, 2% M.F.; 119 Cheese, cheddar). Give this or `url`. |
| `lang` | string | No | Language of the description, nutrient names, measure, refuse, yield and source texts. |
| `measure` | string | No | One of the food's measure names as the CNF writes them (e.g. '250ml', '100ml diced', '1 slice'); spaces, commas and case are ignored. Adds `value_per_measure` to every nutrient row and sets `selected_measure`. |
| `nutrient_ids` | array<number> | No | Return only these CNF nutrient ids (`nutrient_name_id` from `list_nutrients`). An id that is not in the CNF nutrient dictionary is invalid input; a known nutrient the CNF does not report for this food is simply absent. |
| `url` | string | No | A CNF page URL carrying the food code: https://food-nutrition.canada.ca/cnf-fce/serving-portion?id={food_code} or .../nutrientReport-rapportAliment?food-aliment-id={food_code}&id=... |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Canadian Nutrient File, Health Canada. Open Government Licence - Canada.",
  "data_version": "CNF 2015 (online publication; Health Canada states it will not be updated while a CNF 2026 dataset is prepared)",
  "description": "Milk, fluid, partly skimmed, 2% M.F.",
  "food_code": 61,
  "lang": "en",
  "measures": [
    {
      "conversion_factor": 1.03128,
      "grams": 103.128,
      "measure_name": "100ml"
    }
  ],
  "nutrient_count": 123,
  "nutrients": [
    {
      "decimals": 2,
      "group_id": 1,
      "group_name": "Proximates",
      "name": "MOISTURE",
      "number_observation": 17,
      "nutrient_name_id": 255,
      "source_description": "No change from USDA",
      "source_id": 0,
      "standard_error": 0,
      "symbol": "H2O",
      "tagname": "WATER",
      "unit": "g",
      "value_per_100g": 89.21,
      "value_per_measure": null,
      "web_name": "Moisture"
    }
  ],
  "observed_at_ms": 1798478255386,
  "refuse": [
    {
      "refuse_amount": 0,
      "refuse_name": "total refuse"
    }
  ],
  "selected_measure": null,
  "source_url": "https://food-nutrition.canada.ca/api/canadian-nutrient-file/nutrientamount/?lang=en&id=61&type=json",
  "url": "https://food-nutrition.canada.ca/cnf-fce/serving-portion?id=61",
  "yields": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `food_code` | The unique Canadian Nutrient File identifier for the food item. |
| `description` | The official descriptive name of the food item in the requested language. |
| `measures[]` | List of standard serving measures for the food, including gram weights and conversion factors relative to 100 grams. |
| `measures[].measure_name` | The label of the household measure, such as '100ml' or '250ml'. |
| `measures[].grams` | The weight of the serving measure in grams. |
| `nutrients[].nutrient_name_id` | The unique numeric identifier for the specific nutrient. |
| `nutrients[].unit` | The measurement unit for the nutrient value, such as 'g', 'mg', 'µg', or 'kcal'. |
| `nutrients[].value_per_100g` | The quantity of the nutrient present per 100 grams of edible portion. |
| `nutrients[].value_per_measure` | The quantity of the nutrient calculated for the measure specified in the request parameter, or null if no measure was requested. |
| `refuse[]` | The percentage and description of inedible refuse associated with the food. |

### Notes

- You must provide either `food_code` or `url`; food codes can be discovered using [search-foods](search-foods.md) or [search-foods-by-nutrient](search-foods-by-nutrient.md).
- Setting the optional `measure` parameter populates `value_per_measure` for each nutrient entry and sets `selected_measure` in the response.
- You can restrict returned nutrients by passing valid IDs to `nutrient_ids`, which can be cross-referenced via [list-nutrients](list-nutrients.md); invalid nutrient IDs will return an error, while unreported nutrients are omitted.
- If the provided food code does not exist in the CNF database, the endpoint responds with an empty list or not-found status.
- Data comes from Canadian Nutrient File, Health Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/food-nutrition-canada-ca/get-food.json`](../../../catalog/models/food-nutrition-canada-ca/get-food.json) · Store page: https://www.sandbase.ai/model/food-nutrition-canada-ca/get-food
