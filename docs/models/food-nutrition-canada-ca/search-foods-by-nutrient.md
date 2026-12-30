# Canadian Nutrient File, Health Canada Search Foods by Nutrient API: pricing, parameters and code examples

`food-nutrition-canada-ca/search-foods-by-nutrient` · data API · Canadian Nutrient File, Health Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-nutrient-file-health-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=food-nutrition-canada-ca%2Fsearch-foods-by-nutrient#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare foods on one nutrient ('protein across cheeses': nutrient 203, food group 1), or to list the foods of a food group ranked by a nutrient.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fsearch-foods-by-nutrient#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fsearch-foods-by-nutrient#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "food-nutrition-canada-ca/search-foods-by-nutrient", "nutrient_id": 339}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('food-nutrition-canada-ca/search-foods-by-nutrient', {'nutrient_id': 339})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("food-nutrition-canada-ca/search-foods-by-nutrient", {
  "nutrient_id": 339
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
	result, err := c.Run(ctx, "food-nutrition-canada-ca/search-foods-by-nutrient", sandbase.Params{
		"nutrient_id": 339,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/food-nutrition-canada-ca/search-foods-by-nutrient` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by nutrient amount.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `nutrient_id` | number | yes | CNF `nutrient_name_id` (e.g. 203 Protein, 339 Vitamin D µg, 301 Calcium).  |
| `food_group_id` | number |  | CNF food group id from `list_food_groups`; 0 (default) searches all food groups.  |
| `include_trace` | boolean |  | Also list foods whose recorded amount is zero (by default only foods with a positive amount are listed).  |

## Details

This API returns Canadian Nutrient File (CNF) foods ranked by the amount of a single selected nutrient, optionally filtered by a specific food group. It requires a valid `nutrient_id` and accepts optional parameters for food group filtering, sorting order, zero-amount inclusions, and pagination offsets. Each result provides the nutrient amount measured against a reference portion size and gram weight.

### Use cases

- Identify which foods contain the highest concentration of vitamin D across all food categories.
- Rank dairy and cheese products by protein content to compare nutritional profiles within a single food group.
- Find foods with the lowest sodium or sugar content by sorting results in ascending order.
- Retrieve food codes to look up comprehensive nutritional breakdowns for top-ranking items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/food-nutrition-canada-ca/search-foods-by-nutrient" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nutrient_id": 339}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `food_group_id` | number | No | CNF food group id from `list_food_groups`; 0 (default) searches all food groups. |
| `include_trace` | boolean | No | Also list foods whose recorded amount is zero (by default only foods with a positive amount are listed). |
| `limit` | number | No | Limit. |
| `nutrient_id` | number | Yes | CNF `nutrient_name_id` (e.g. 203 Protein, 339 Vitamin D µg, 301 Calcium). |
| `offset` | number | No | Offset. |
| `sort` | string | No | Order by nutrient amount. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Canadian Nutrient File, Health Canada. Open Government Licence - Canada.",
  "count": 50,
  "food_group": {
    "food_group_id": 0,
    "name": "All Food Groups"
  },
  "foods": [
    {
      "amount": 397.4,
      "amount_text": "397.4",
      "food_code": 5850,
      "food_name": "Fish, burbot (loche), Indigenous, liver, raw",
      "measure_id": 505791,
      "portion": "125 g, raw",
      "report_url": null,
      "url": "https://food-nutrition.canada.ca/cnf-fce/serving-portion?id=5850",
      "weight_g": 125
    }
  ],
  "include_trace": false,
  "limit": 50,
  "next_offset": 50,
  "nutrient": {
    "name": "Vitamins: Vitamin D",
    "nutrient_id": 339,
    "unit": "µg"
  },
  "observed_at_ms": 1798478261866,
  "offset": 0,
  "sort": "desc",
  "source_url": "https://health-infobase.canada.ca/api/cnf/query?q=SELECT+a.Food_Code%2C+f.Food_Description_EN%2C+a.Nutrient_Amount%2C+m.Measure_Code%2C+m.Measure_Weight_Conv...",
  "total_records": 1902
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_records` | Total number of foods in the database matching the nutrient and food group filter. |
| `nutrient.nutrient_id` | The CNF numeric identifier for the queried nutrient. |
| `nutrient.unit` | The unit of measurement for the reported nutrient amounts, such as µg or g. |
| `food_group.food_group_id` | Numeric ID of the filtered CNF food group, where 0 represents all groups. |
| `foods[].food_code` | Unique CNF food identifier used to query full food profiles. |
| `foods[].food_name` | Full English description of the food item. |
| `foods[].portion` | Description of the reference serving size evaluated for the nutrient amount. |
| `foods[].weight_g` | Weight of the reference portion expressed in grams. |
| `foods[].amount` | Calculated nutrient quantity present in the specified portion weight, measured in the nutrient's unit. |
| `next_offset` | Offset value to pass in the next request to retrieve the subsequent page of results. |

### Notes

- Valid `nutrient_id` values can be retrieved using [food-nutrition-canada-ca/list-nutrients](list-nutrients.md), and valid `food_group_id` values from [food-nutrition-canada-ca/list-food-groups](list-food-groups.md).
- Results default to descending sort by `amount` with ties broken by `food_code`; set `sort` to 'asc' to reverse the order.
- By default, foods with an amount of zero are excluded unless `include_trace` is set to `true`.
- Nutrient amounts reflect the CNF 2026 data edition and may vary slightly from [food-nutrition-canada-ca/get-food](get-food.md), which uses the 2015 edition.
- Data comes from Canadian Nutrient File, Health Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/food-nutrition-canada-ca/search-foods-by-nutrient.json`](../../../catalog/models/food-nutrition-canada-ca/search-foods-by-nutrient.json) · Store page: https://www.sandbase.ai/model/food-nutrition-canada-ca/search-foods-by-nutrient
