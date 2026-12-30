# Australian Food Composition Database Get Food API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/get-food` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Fget-food#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_foods, list_foods_in_group or foods_by_nutrient returned a pfk, or when the user pastes an AFCD food URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Fget-food#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Fget-food#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/get-food", "pfk": "F008785"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/get-food', {'pfk': 'F008785'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/get-food", {
  "pfk": "F008785"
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/get-food", sandbase.Params{
		"pfk": "F008785",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/get-food` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pfk` | string |  | Public Food Key such as F008785 (Vegemite); case-insensitive. Give either pfk or url. Pattern: ^[Ff][0-9]{6}$.  |
| `url` | string |  | An AFCD food page URL (https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F008785) or legacy link (https://afcd.foodstandards.gov.au/foodDetails.aspx?PFKID=F008785).  |

## Details

This API retrieves the complete Australian Food Composition Database (AFCD) record for an individual food item. It returns identity details, AUSNUT classifications, derivation notes, sampling information, and full nutrient breakdowns per 100 g. Requests require either a case-insensitive Public Food Key (PFK) or an AFCD food page URL.

### Use cases

- Look up the complete nutrient profile of a food item identified via search_foods.
- Retrieve official Australian nutrient reference values for specific branded or generic foods.
- Parse legacy AFCD URLs directly to extract structured food composition data.
- Audit the derivation methods, nitrogen factors, and scientific references used for food analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/get-food" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pfk": "F008785"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `pfk` | string | No | Public Food Key such as F008785 (Vegemite); case-insensitive. Give either pfk or url. Pattern: ^[Ff][0-9]{6}$. |
| `url` | string | No | An AFCD food page URL (https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F008785) or legacy link (https://afcd.foodstandards.gov.au/foodDetails.aspx?PFKID=F008785). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "analysed_portion": "100%",
  "classification_id": 31102,
  "classification_name": "Yeast extracts",
  "derivation": "Analysed",
  "description": "Commercial, thick dark brown, salty concentrated yeast extract spread made by treating yeast with acid. Contains added salt, and vitamins B1, B2 and B3.",
  "fat_factor": 0.8,
  "food_group": "Miscellaneous",
  "food_group_id": 2,
  "inclusions": null,
  "measurements": [
    {
      "amount": 100,
      "measurement": "100 g"
    }
  ],
  "name": "Spread, yeast, vegemite",
  "nitrogen_factor": 5.7,
  "nutrient_count": 131,
  "nutrients": [
    {
      "category": "Proximates",
      "decimal_places": 0,
      "name": "Energy, without dietary fibre",
      "nutrient_id": "ENERGY-04",
      "units": "kJ",
      "value_per_100": 631
    }
  ],
  "observed_at_ms": 1798478225498,
  "pfk": "F008785",
  "references": [
    {
      "reference_desc": "Australian Government Analytical Laboratory. (1991) Analysis of Breakfast Cereals. Unpublished, commissioned laboratory report to National Food Authority.",
      "reference_id": 46,
      "reference_key": "1990 Cereals and cereal products"
    }
  ],
  "sampling_details": "The majority of nutrient data were derived from individual and composite samples of 8 purchases of Kraft Vegemite purchased nationally in each state and terr...",
  "scientific_name": null,
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/foods/F008785",
  "specific_gravity": 0,
  "sub_food_group": "Yeast, and yeast vegetable or meat extracts",
  "sub_food_group_id": 11,
  "unanalysed_portion": "0%",
  "url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F008785"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pfk` | The unique Public Food Key identifying the food item, formatted as an F followed by six digits. |
| `name` | The standard common name of the food item in the database. |
| `description` | A detailed description of the food, including processing methods and added ingredients. |
| `food_group` | The broad food classification category name, such as Miscellaneous. |
| `nutrient_count` | Total count of individual nutrient measurements available for this food item. |
| `nutrients[].category` | The broad grouping for the nutrient, such as Proximates, Minerals, or Vitamins. |
| `nutrients[].units` | The specific unit of measurement for the nutrient value, such as kJ or g. |
| `nutrients[].value_per_100` | The quantity of the nutrient per 100 grams of the food item. |
| `sampling_details` | Text describing the laboratory sampling methods, sample sources, and geographical coverage. |
| `references[].reference_desc` | The citation or derivation description for the underlying nutrient determination. |

### Notes

- You must supply either `pfk` (matching the pattern `^[Ff][0-9]{6}$`) or a valid AFCD `url` in the request.
- If the provided key or URL does not match an existing database entry, the API returns `not_found`.
- Public Food Keys can be discovered using [afcd-foodstandards-gov-au/search-foods](search-foods.md) or [afcd-foodstandards-gov-au/list-foods-in-group](list-foods-in-group.md).
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/get-food.json`](../../../catalog/models/afcd-foodstandards-gov-au/get-food.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/get-food
