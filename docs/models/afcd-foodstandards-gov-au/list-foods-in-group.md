# Australian Food Composition Database List Foods In Group API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/list-foods-in-group` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Flist-foods-in-group#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List all food items and metadata in an AFCD sub food group by providing a food group ID and sub food group ID, with pagination options.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-foods-in-group#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-foods-in-group#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/list-foods-in-group", "food_group_id": 2, "sub_food_group_id": 11}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/list-foods-in-group', {'food_group_id': 2, 'sub_food_group_id': 11})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/list-foods-in-group", {
  "food_group_id": 2,
  "sub_food_group_id": 11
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/list-foods-in-group", sandbase.Params{
		"food_group_id": 2,
		"sub_food_group_id": 11,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/list-foods-in-group` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the client-side paginated result (the API returns the whole list).  |
| `page_size` | number |  | Rows per page (1-200).  |
| `food_group_id` | number | yes | AFCD food group id (1-22).  |
| `sub_food_group_id` | number | yes | AFCD sub food group id belonging to that group.  |

## Details

This API returns all food items classified under a specific Australian Food Composition Database (AFCD) sub food group, including classifications, descriptions, sampling details, and calculation factors. It requires a `food_group_id` and a `sub_food_group_id`, with optional parameters to control pagination. The response provides food item metadata but does not include nutrient values.

### Use cases

- Enumerate all food entries within a specific category, such as commercial yeast spreads or breakfast cereals.
- Collect food primary keys (`pfk`) to fetch complete nutrient profiles from the food detail endpoint.
- Inspect sample provenance, collection years, and derivation methods across an entire food category.
- Extract category-specific conversion factors like nitrogen and fat factors for nutrition analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/list-foods-in-group" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"food_group_id": 2, "sub_food_group_id": 11}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `food_group_id` | number | Yes | AFCD food group id (1-22). |
| `page` | number | No | 1-based page of the client-side paginated result (the API returns the whole list). |
| `page_size` | number | No | Rows per page (1-200). |
| `sub_food_group_id` | number | Yes | AFCD sub food group id belonging to that group. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "food_group_id": 2,
  "foods": [
    {
      "analysed_portion": "100%",
      "classification_id": 31102,
      "classification_name": "Yeast extracts",
      "derivation": "Analysed",
      "description": "Commercial thick, dark brown concentrated yeast extract spread. Contains added salt, and vitamins B1, B2 and B3.",
      "fat_factor": 0.8,
      "food_group": "Miscellaneous",
      "food_group_id": 2,
      "inclusions": null,
      "name": "Spread, yeast, marmite",
      "nitrogen_factor": 5.7,
      "pfk": "F008783",
      "sampling_details": "The majority of nutrient data were from Sanitarium industry data (2008). Other nutrient data were derived from a composite of 6 samples of Sanitarium Marmite...",
      "scientific_name": null,
      "specific_gravity": 0,
      "sub_food_group": "Yeast, and yeast vegetable or meat extracts",
      "sub_food_group_id": 11,
      "unanalysed_portion": "0%",
      "url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F008783"
    }
  ],
  "name": "Yeast, and yeast vegetable or meat extracts",
  "observed_at_ms": 1798478231210,
  "page": 1,
  "page_size": 50,
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/food-groups/2/11",
  "sub_food_group_id": 11,
  "total_foods": 3,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `food_group_id` | Numeric identifier for the parent AFCD food group (1-22). |
| `sub_food_group_id` | Numeric identifier for the specific AFCD sub food group. |
| `total_foods` | Total number of foods available under the specified sub food group. |
| `foods[].pfk` | Unique alphanumeric identifier for the food item. |
| `foods[].name` | Official name of the food item in the AFCD. |
| `foods[].description` | Textual description detailing the product's physical characteristics, ingredients, and processing. |
| `foods[].derivation` | Method used to generate the composition values, such as 'Analysed' or 'Imputed'. |
| `foods[].sampling_details` | Notes describing sample sources, brands, purchase locations, composite counts, and reference years. |
| `foods[].nitrogen_factor` | Factor used to calculate protein content from total nitrogen. |
| `foods[].fat_factor` | Factor used to calculate total fatty acids from total fat content. |

### Notes

- Valid `food_group_id` and `sub_food_group_id` pairs can be found using [afcd-foodstandards-gov-au/list-food-groups](list-food-groups.md).
- To retrieve individual nutrient quantities, pass the returned `pfk` identifier to [afcd-foodstandards-gov-au/get-food](get-food.md).
- Results support client-side pagination via the 1-based `page` parameter and `page_size` (1 to 200).
- An existing sub food group with no entries returns an empty `foods` array, while an invalid group and sub-group combination returns `not_found`.
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/list-foods-in-group.json`](../../../catalog/models/afcd-foodstandards-gov-au/list-foods-in-group.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/list-foods-in-group
