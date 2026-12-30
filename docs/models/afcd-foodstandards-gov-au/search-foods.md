# Australian Food Composition Database Search Foods API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/search-foods` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Fsearch-foods#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Australian foods by query text, letter, or food group ID. Get matching food records with Public Food Keys and classification codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Fsearch-foods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Fsearch-foods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/search-foods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/search-foods', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/search-foods", {});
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/search-foods", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/search-foods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the client-side paginated result (the API returns the whole list).  |
| `query` | string |  | Case-insensitive substring matched against the food name and inclusions (e.g. 'vegemite', 'breakfast cereal'). Optional when a group or letter is given.  |
| `letter` | string |  | Browse foods whose name starts with this letter (A-Z); switches to the per-letter endpoint. Pattern: ^[A-Za-z]$.  |
| `page_size` | number |  | Rows per page (1-200).  |
| `food_group_id` | number |  | Restrict to one AFCD food group (see list_food_groups).  |
| `sub_food_group_id` | number |  | Restrict to one AFCD sub food group (see list_food_groups).  |

## Details

This API searches the Australian Food Composition Database (AFCD) for foods by name, category, or starting letter. It returns matching food records with their Public Food Key (PFK), classification codes, and food group hierarchy. You can query with search text, filter by food group IDs, or specify an alphabetical letter.

### Use cases

- Look up the Public Food Key (PFK) for specific Australian brand names or generic foods.
- Browse catalog entries starting with a specific letter of the alphabet.
- Retrieve all foods belonging to a specific AFCD food group or sub-food group.
- Map Australian food descriptions to AUSNUT classification IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/search-foods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `food_group_id` | number | No | Restrict to one AFCD food group (see list_food_groups). |
| `letter` | string | No | Browse foods whose name starts with this letter (A-Z); switches to the per-letter endpoint. Pattern: ^[A-Za-z]$. |
| `page` | number | No | 1-based page of the client-side paginated result (the API returns the whole list). |
| `page_size` | number | No | Rows per page (1-200). |
| `query` | string | No | Case-insensitive substring matched against the food name and inclusions (e.g. 'vegemite', 'breakfast cereal'). Optional when a group or letter is given. |
| `sub_food_group_id` | number | No | Restrict to one AFCD sub food group (see list_food_groups). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalogue_size": 1588,
  "food_group_id": null,
  "foods": [
    {
      "classification_id": 15202,
      "derivation": "Analysed",
      "food_group": "Fish and seafood products and dishes",
      "food_group_id": 14,
      "inclusions": null,
      "name": "Abalone, black lip, aquacultured, raw",
      "pfk": "F000002",
      "sub_food_group": "Crustacea and molluscs (excluding commercially sterile)",
      "sub_food_group_id": 60,
      "url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/food/F000002"
    }
  ],
  "letter": null,
  "observed_at_ms": 1798475798377,
  "page": 1,
  "page_size": 50,
  "query": null,
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/foods/alphabetical",
  "sub_food_group_id": null,
  "total_matches": 1588,
  "total_pages": 32
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalogue_size` | The total number of food items available across the entire database catalog. |
| `total_matches` | The number of foods matching the specified query and filter parameters. |
| `total_pages` | The total number of pages available based on total matches and page size. |
| `foods[].pfk` | The Public Food Key, a unique identifier prefixed with 'F' used to look up detailed food profiles. |
| `foods[].name` | The standard descriptive name of the food item. |
| `foods[].classification_id` | The AUSNUT classification code assigned to the food item. |
| `foods[].food_group_id` | The numeric identifier for the top-level AFCD food group. |
| `foods[].sub_food_group_id` | The numeric identifier for the AFCD sub-food group. |
| `foods[].derivation` | The method used to establish the nutrient data, such as 'Analysed'. |
| `foods[].url` | The official Food Standards Australia New Zealand web page URL for this food record. |

### Notes

- Search terms passed to `query` perform a case-insensitive substring match against both the food name and alternative names (`inclusions`).
- Pagination is 1-based using `page` and supports a `page_size` between 1 and 200.
- Valid `food_group_id` and `sub_food_group_id` values can be discovered using [afcd-foodstandards-gov-au/list-food-groups](list-food-groups.md).
- Use the returned `pfk` identifier with [afcd-foodstandards-gov-au/get-food](get-food.md) to fetch complete nutrient breakdown profiles.
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/search-foods.json`](../../../catalog/models/afcd-foodstandards-gov-au/search-foods.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/search-foods
