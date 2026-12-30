# Australian Food Composition Database List Nutrients API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/list-nutrients` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Flist-nutrients#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List AFCD nutrient IDs, categories, measurement units, and analytical definitions. Filter the 266 tracked nutrients by category ID or search query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-nutrients#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-nutrients#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/list-nutrients"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/list-nutrients', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/list-nutrients", {});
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/list-nutrients", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/list-nutrients` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring matched against nutrient code and name (e.g. 'iron', 'FE', 'vitamin').  |
| `category_id` | string |  | Restrict to one category: PRO (Proximates), OA (Organic acids), MNS (Minerals), VIT (Vitamins), FA (Fatty acids), AA (Amino acids) or OTHER.  |

## Details

This endpoint returns the Australian Food Composition Database (AFCD) nutrient catalogue, including nutrient categories, IDs, units of measurement, and official analytical definitions. It accepts optional filter parameters to restrict results by category or search by nutrient name or code. When no parameters are provided, it returns all 266 tracked nutrients across 7 categories.

### Use cases

- Look up specific nutrient IDs (such as 'FE' for iron or 'NA' for sodium) to query [afcd-foodstandards-gov-au/foods-by-nutrient](foods-by-nutrient.md).
- Identify the reporting units and display decimal precision used for nutrients returned by [afcd-foodstandards-gov-au/get-food](get-food.md).
- List all available nutrients classified within a specific group, such as minerals (MNS) or vitamins (VIT).
- Retrieve the analytical definitions and measurement methodologies used by the AFCD for specific food nutrients.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/list-nutrients" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | Restrict to one category: PRO (Proximates), OA (Organic acids), MNS (Minerals), VIT (Vitamins), FA (Fatty acids), AA (Amino acids) or OTHER. |
| `query` | string | No | Case-insensitive substring matched against nutrient code and name (e.g. 'iron', 'FE', 'vitamin'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category": "Proximates",
      "category_id": "PRO",
      "description": "Proximates are nutrients that contribute energy to a food or beverage.",
      "nutrient_count": 37,
      "order_by": 1
    }
  ],
  "category_id": null,
  "count": 266,
  "nutrients": [
    {
      "category": "Proximates",
      "category_id": "PRO",
      "decimal_places": 0,
      "definition": "Energy content has been calculated by adding the contribution to energy from each of protein, available carbohydrate, fat, alcohol, sugar alcohols and organi...",
      "name": "Energy, without dietary fibre",
      "nutrient_id": "ENERGY-04",
      "order_by": 1,
      "units": "kJ"
    }
  ],
  "observed_at_ms": 1798475800406,
  "query": null,
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/nutrients",
  "total": 266
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of nutrient objects returned in the current response after applying filters. |
| `total` | The total number of available nutrients in the complete AFCD catalog (266). |
| `categories[].category_id` | Short code identifying the nutrient category, such as PRO, OA, or MNS. |
| `categories[].nutrient_count` | Total number of individual nutrients classified under this category. |
| `nutrients[].nutrient_id` | Unique identifier code for the nutrient used across AFCD endpoints, such as 'ENERGY-04' or 'MOIS'. |
| `nutrients[].name` | Common descriptive name of the nutrient. |
| `nutrients[].units` | Measurement unit for the nutrient's values in food records, such as 'kJ' or 'g'. |
| `nutrients[].decimal_places` | Standard number of decimal places used when displaying values for this nutrient. |
| `nutrients[].definition` | Description of the nutrient and the analytical or calculation methods used to determine it. |

### Notes

- The `query` parameter performs a case-insensitive substring match against both `nutrient_id` and `name`.
- The `category_id` parameter accepts one of seven category codes: PRO, OA, MNS, VIT, FA, AA, or OTHER.
- Supplying an unrecognized `category_id` returns a `not_found` error, whereas a query matching no items returns an empty `nutrients` list.
- Nutrient codes from `nutrients[].nutrient_id` correspond to the input required for [afcd-foodstandards-gov-au/foods-by-nutrient](foods-by-nutrient.md).
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/list-nutrients.json`](../../../catalog/models/afcd-foodstandards-gov-au/list-nutrients.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/list-nutrients
