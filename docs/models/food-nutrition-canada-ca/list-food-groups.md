# Canadian Nutrient File, Health Canada List Food Groups API: pricing, parameters and code examples

`food-nutrition-canada-ca/list-food-groups` · data API · Canadian Nutrient File, Health Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-nutrient-file-health-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=food-nutrition-canada-ca%2Flist-food-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To pick a `food_group_id` before `search_foods_by_nutrient`, or to list the CNF food groups.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Flist-food-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Flist-food-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "food-nutrition-canada-ca/list-food-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('food-nutrition-canada-ca/list-food-groups', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("food-nutrition-canada-ca/list-food-groups", {});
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
	result, err := c.Run(ctx, "food-nutrition-canada-ca/list-food-groups", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/food-nutrition-canada-ca/list-food-groups` with the body above minus `model`.

## Details

This API returns the complete list of all 23 Canadian Nutrient File (CNF) food groups alongside their official category identifiers and English names. It takes no request parameters and requires an empty request body. You can use it to look up valid category codes prior to filtering nutrient-based searches.

### Use cases

- Populating category selection dropdowns in dietary tracking and nutrition analysis applications.
- Obtaining valid food_group_id values to filter queries in search-foods-by-nutrient.
- Mapping numeric food group identifiers stored in local databases to standard Health Canada category names.
- Displaying high-level food classification breakdowns for Canadian dietary records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/food-nutrition-canada-ca/list-food-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Canadian Nutrient File, Health Canada. Open Government Licence - Canada.",
  "count": 23,
  "food_groups": [
    {
      "food_group_id": 1,
      "name": "Dairy and Egg Products"
    }
  ],
  "observed_at_ms": 1798475767271,
  "source_url": "https://health-infobase.canada.ca/api/cnf/query?q=SELECT+CNF_Food_Group_Code%2C+CNF_Food_Group_Description_EN+FROM+cnf_food_group"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attribution` | Official data source and license attribution statement for the Canadian Nutrient File. |
| `count` | Total number of food groups returned in the response. |
| `food_groups[]` | Array containing individual food group records. |
| `food_groups[].food_group_id` | Unique integer identifier for the food group. |
| `food_groups[].name` | Official English name of the food group. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data snapshot was captured. |
| `source_url` | Upstream Health Canada query URL used to retrieve the food group table. |

### Notes

- This endpoint takes no parameters and returns all 23 standard food groups in a single response without pagination.
- Names are provided in English only.
- Use the returned `food_group_id` values to narrow searches in [food-nutrition-canada-ca/search-foods-by-nutrient](search-foods-by-nutrient.md).
- Data comes from Canadian Nutrient File, Health Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/food-nutrition-canada-ca/list-food-groups.json`](../../../catalog/models/food-nutrition-canada-ca/list-food-groups.json) · Store page: https://www.sandbase.ai/model/food-nutrition-canada-ca/list-food-groups
