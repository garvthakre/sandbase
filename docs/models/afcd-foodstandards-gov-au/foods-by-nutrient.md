# Australian Food Composition Database Foods by Nutrient API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/foods-by-nutrient` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Ffoods-by-nutrient#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get food nutrient concentrations per 100g from the AFCD by nutrient ID. Filter results by food group, sub-group, or keyword, and sort by value or name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Ffoods-by-nutrient#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Ffoods-by-nutrient#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/foods-by-nutrient", "nutrient_id": "FE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/foods-by-nutrient', {'nutrient_id': 'FE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/foods-by-nutrient", {
  "nutrient_id": "FE"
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/foods-by-nutrient", sandbase.Params{
		"nutrient_id": "FE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/foods-by-nutrient` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the client-side paginated result (the API returns the whole list).  |
| `sort` | string |  | Row order: value_desc (default), value_asc or name (AFCD alphabetical).  |
| `query` | string |  | Case-insensitive substring matched against the food name and inclusions.  |
| `page_size` | number |  | Rows per page (1-200).  |
| `nutrient_id` | string | yes | AFCD nutrient code from list_nutrients (e.g. FE, NA, PROT, ENERGY-04, 'ENERGY - AHS'); case-insensitive.  |
| `food_group_id` | number |  | Restrict to one AFCD food group (see list_food_groups); joins the food catalogue.  |
| `sub_food_group_id` | number |  | Restrict to one AFCD sub food group (see list_food_groups); joins the food catalogue.  |
| `include_food_groups` | boolean |  | Fill the food group fields of every row by joining the food catalogue even without a group filter (one extra request).  |

## Details

This API returns nutrient concentrations per 100 grams across all items in the Australian Food Composition Database (AFCD) along with metadata for the selected nutrient. It requires a valid `nutrient_id` and can be filtered by food group, sub-group, or name substring. Results can be sorted by value or name and are paginated.

### Use cases

- Ranking foods from highest to lowest concentration for a target nutrient like protein or dietary fiber.
- Comparing sodium content across items within a single category by filtering with `sub_food_group_id`.
- Searching for high-iron foods matching a specific search keyword such as "cereal" or "spinach".
- Extracting standardized nutrient values per 100 g across the full database for recipe analysis or dietary modeling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/foods-by-nutrient" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nutrient_id": "FE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `food_group_id` | number | No | Restrict to one AFCD food group (see list_food_groups); joins the food catalogue. |
| `include_food_groups` | boolean | No | Fill the food group fields of every row by joining the food catalogue even without a group filter (one extra request). |
| `nutrient_id` | string | Yes | AFCD nutrient code from list_nutrients (e.g. FE, NA, PROT, ENERGY-04, 'ENERGY - AHS'); case-insensitive. |
| `page` | number | No | 1-based page of the client-side paginated result (the API returns the whole list). |
| `page_size` | number | No | Rows per page (1-200). |
| `query` | string | No | Case-insensitive substring matched against the food name and inclusions. |
| `sort` | string | No | Row order: value_desc (default), value_asc or name (AFCD alphabetical). |
| `sub_food_group_id` | number | No | Restrict to one AFCD sub food group (see list_food_groups); joins the food catalogue. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalogue_size": 1588,
  "food_group_id": null,
  "foods": [
    {
      "food_group": null,
      "food_group_id": null,
      "inclusions": null,
      "name": "Thyme, dried, ground",
      "pfk": "F009160",
      "sub_food_group": null,
      "sub_food_group_id": null,
      "units": "mg",
      "url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F009160",
      "value_per_100": 123.6
    }
  ],
  "nutrient": {
    "decimal_places": 2,
    "definition": "Determined largely by using inductively coupled plasma mass spectrometry (ICP-MS).",
    "name": "Iron (Fe)",
    "nutrient_id": "FE",
    "order_by": 60,
    "units": "mg"
  },
  "observed_at_ms": 1798475796636,
  "page": 1,
  "page_size": 50,
  "query": null,
  "sort": "value_desc",
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/nutrients/FE",
  "sub_food_group_id": null,
  "total_matches": 1588,
  "total_pages": 32
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalogue_size` | Total count of food items present in the entire AFCD database. |
| `total_matches` | Number of food items matching the query and category filter criteria. |
| `foods[].pfk` | Unique primary food key assigned to the food item by the AFCD. |
| `foods[].name` | Full descriptive name of the food item. |
| `foods[].value_per_100` | Amount of the nutrient present per 100 grams of the edible portion. |
| `foods[].units` | Unit of measurement for the nutrient value, such as "mg" or "g". |
| `foods[].url` | Web link to the official public AFCD entry for this specific food. |
| `nutrient.name` | Display name of the queried nutrient, including common abbreviations or chemical symbols. |
| `nutrient.definition` | Analytical or calculation method used to derive the nutrient values. |

### Notes

- Nutrient codes are case-insensitive and can be discovered using [afcd-foodstandards-gov-au/list-nutrients](list-nutrients.md).
- Filter parameters `food_group_id` and `sub_food_group_id` accept IDs available from [afcd-foodstandards-gov-au/list-food-groups](list-food-groups.md).
- By default, results are ordered by `value_desc`; other accepted sort options are `value_asc` and `name`.
- The `page_size` parameter accepts values between 1 and 200, and group name strings remain null unless a category filter is applied or `include_food_groups` is set to true.
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/foods-by-nutrient.json`](../../../catalog/models/afcd-foodstandards-gov-au/foods-by-nutrient.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/foods-by-nutrient
