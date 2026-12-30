# MyFoodData Search Foods API: pricing, parameters and code examples

`myfooddata/search-foods` · data API · MyFoodData · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/myfooddata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfooddata%2Fsearch-foods#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search USDA food databases by query with optional pagination. Get matching food items with FoodData Central IDs, names, serving sizes, and calories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Fsearch-foods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfooddata%2Fsearch-foods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfooddata/search-foods", "query": "avocado"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfooddata/search-foods', {'query': 'avocado'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfooddata/search-foods", {
  "query": "avocado"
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
	result, err := c.Run(ctx, "myfooddata/search-foods", sandbase.Params{
		"query": "avocado",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfooddata/search-foods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results to return from the page (1 to 35; default 20).  |
| `query` | string | yes | Food name, ingredient, or brand search query (e.g. 'avocado', 'salmon', 'oat milk').  |
| `continuation` | string |  | Page cursor from a previous call.  |

## Details

Searches USDA food databases including Standard Release, FNDDS, and Branded items by keyword. Accepts a search query string with optional result limits and pagination cursors. Returns a list of matching food items with their USDA FoodData Central IDs, names, serving sizes, and calorie counts.

### Use cases

- Search ingredients or branded products by name to obtain their USDA FDC IDs for subsequent lookups.
- Power typeahead search inputs in food logging and recipe calculation interfaces.
- Retrieve baseline calorie counts and default serving descriptions for common foods.
- Map consumer-facing food names to standardized USDA nutritional entries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfooddata/search-foods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "avocado"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Page cursor from a previous call. |
| `limit` | number | No | Maximum results to return from the page (1 to 35; default 20). |
| `query` | string | Yes | Food name, ingredient, or brand search query (e.g. 'avocado', 'salmon', 'oat milk'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2",
  "page": 1,
  "query": "avocado",
  "results": [
    {
      "calories_per_serving": 322,
      "database_flag": 1,
      "fdc_id": 171705,
      "name": "Avocados",
      "serving_description": "1 avocado, ns as to florida or california",
      "url": "https://tools.myfooddata.com/nutrition-facts/171705/100g/1"
    }
  ],
  "total_found": 4392,
  "total_indexed": 2451609
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The keyword string used to perform the search. |
| `page` | The current page number of the search results. |
| `continuation` | The cursor string to pass into subsequent requests to retrieve the next page of results. |
| `total_found` | Total number of food records matching the search query. |
| `total_indexed` | Total count of all food entries available in the underlying database. |
| `results[].fdc_id` | Unique numeric USDA FoodData Central identifier for the food item. |
| `results[].name` | Full descriptive name of the food item or branded product. |
| `results[].calories_per_serving` | Estimated energy content per default serving, expressed in calories. |
| `results[].serving_description` | Text description of the default serving portion used for calorie calculations. |
| `results[].url` | Web URL pointing to the full MyFoodData nutrition facts breakdown for the item. |

### Notes

- The `limit` parameter controls the number of results returned per page, accepting values from 1 to 35 (defaults to 20).
- Paginate through matching items by passing the returned `continuation` token as a parameter in the next request.
- To retrieve comprehensive micronutrient and macronutrient profiles, pass the `results[].fdc_id` to [myfooddata/get-food-nutrition](get-food-nutrition.md).
- Data comes from MyFoodData and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfooddata/search-foods.json`](../../../catalog/models/myfooddata/search-foods.json) · Store page: https://www.sandbase.ai/model/myfooddata/search-foods
