# Australian Food Composition Database List Food Groups API: pricing, parameters and code examples

`afcd-foodstandards-gov-au/list-food-groups` · data API · Australian Food Composition Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-food-composition-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=afcd-foodstandards-gov-au%2Flist-food-groups#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List all AFCD primary food groups and nested sub-groups with their identifiers, names, and total item counts. No query parameters are required.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-food-groups#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=afcd-foodstandards-gov-au%2Flist-food-groups#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "afcd-foodstandards-gov-au/list-food-groups"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('afcd-foodstandards-gov-au/list-food-groups', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("afcd-foodstandards-gov-au/list-food-groups", {});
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
	result, err := c.Run(ctx, "afcd-foodstandards-gov-au/list-food-groups", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/afcd-foodstandards-gov-au/list-food-groups` with the body above minus `model`.

## Details

This API retrieves the complete category hierarchy from the Australian Food Composition Database (AFCD), consisting of primary food groups and their nested sub-groups. It returns group and sub-group identifiers, names, and item counts across all categories. The endpoint requires no input parameters.

### Use cases

- Discover food group and sub-group IDs for category filtering in downstream endpoints.
- Build navigation menus and category dropdowns for dietary tracking applications.
- Map user-submitted foods to standardized AFCD classification categories.
- Audit the distribution and total number of food items across different nutritional groups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/afcd-foodstandards-gov-au/list-food-groups" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "food_count": 1588,
  "group_count": 22,
  "groups": [
    {
      "food_group_id": 1,
      "name": "Milk products and dishes",
      "sub_groups": [
        {
          "food_count": 21,
          "food_group_id": 1,
          "name": "Cheese",
          "sub_food_group_id": 1
        }
      ]
    }
  ],
  "observed_at_ms": 1798475796733,
  "source_url": "https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/search/api/food-groups/hierarchy",
  "sub_group_count": 97
}
```

### Response fields

| Field | Meaning |
|---|---|
| `food_count` | Total number of individual food items cataloged across all food groups in the database. |
| `group_count` | Total number of top-level food groups. |
| `sub_group_count` | Total number of nested sub-groups across all food groups. |
| `groups[].food_group_id` | Unique integer identifier for the primary food group. |
| `groups[].name` | Name of the primary food group. |
| `groups[].sub_groups[].food_group_id` | Identifier of the parent food group to which this sub-group belongs. |
| `groups[].sub_groups[].sub_food_group_id` | Unique integer identifier for the sub-group. |
| `groups[].sub_groups[].name` | Name of the sub-group. |
| `groups[].sub_groups[].food_count` | Number of food items classified under this specific sub-group. |
| `observed_at_ms` | Timestamp indicating when the data was retrieved, expressed in milliseconds since the Unix epoch. |

### Notes

- The request body is empty and the endpoint does not support query parameters or pagination.
- The returned `food_group_id` values can be passed to [afcd-foodstandards-gov-au/list-foods-in-group](list-foods-in-group.md) to retrieve foods in a specific category.
- Both `food_group_id` and `sub_food_group_id` serve as filter parameters for [afcd-foodstandards-gov-au/search-foods](search-foods.md) and [afcd-foodstandards-gov-au/foods-by-nutrient](foods-by-nutrient.md).
- Data comes from Australian Food Composition Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/afcd-foodstandards-gov-au/list-food-groups.json`](../../../catalog/models/afcd-foodstandards-gov-au/list-food-groups.json) · Store page: https://www.sandbase.ai/model/afcd-foodstandards-gov-au/list-food-groups
