# Canadian Nutrient File, Health Canada Search Foods API: pricing, parameters and code examples

`food-nutrition-canada-ca/search-foods` · data API · Canadian Nutrient File, Health Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-nutrient-file-health-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=food-nutrition-canada-ca%2Fsearch-foods#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find CNF food codes by name, in English or French; then call `get_food` for nutrients and measures.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fsearch-foods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Fsearch-foods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "food-nutrition-canada-ca/search-foods", "query": "vitamin d"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('food-nutrition-canada-ca/search-foods', {'query': 'vitamin d'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("food-nutrition-canada-ca/search-foods", {
  "query": "vitamin d"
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
	result, err := c.Run(ctx, "food-nutrition-canada-ca/search-foods", sandbase.Params{
		"query": "vitamin d",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/food-nutrition-canada-ca/search-foods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language of the food descriptions searched and returned.  |
| `limit` | number |  | Rows per page.  |
| `query` | string | yes | Words to find in the food description (all must match, any order, accents and case ignored), or a food code.  |
| `offset` | number |  | Rows to skip; the page's `next_offset` / continuation cursor.  |

## Details

This API searches the Canadian Nutrient File (CNF) food catalog by name or food code in English or French. It takes a search query string along with optional language and pagination parameters, returning matching foods with their identifiers and descriptions. Use this endpoint to look up food codes before retrieving detailed nutritional profiles.

### Use cases

- Find the unique food code for an ingredient by searching terms in its description.
- Look up a specific food item directly using its numeric CNF food code.
- Search for French-language food entries by setting the language parameter to 'fr'.
- Resolve food names to their official Health Canada serving-portion reference URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/food-nutrition-canada-ca/search-foods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "vitamin d"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language of the food descriptions searched and returned. |
| `limit` | number | No | Rows per page. |
| `offset` | number | No | Rows to skip; the page's `next_offset` / continuation cursor. |
| `query` | string | Yes | Words to find in the food description (all must match, any order, accents and case ignored), or a food code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Canadian Nutrient File, Health Canada. Open Government Licence - Canada.",
  "count": 50,
  "foods": [
    {
      "food_code": 1576,
      "food_description": "Grape juice, canned or bottled, without added vitamin C",
      "url": "https://food-nutrition.canada.ca/cnf-fce/serving-portion?id=1576"
    }
  ],
  "lang": "en",
  "limit": 50,
  "next_offset": 50,
  "observed_at_ms": 1798475767396,
  "offset": 0,
  "query": "vitamin d",
  "source_url": "https://food-nutrition.canada.ca/api/canadian-nutrient-file/food/?lang=en&type=json",
  "total_foods": 5690,
  "total_matches": 69
}
```

### Response fields

| Field | Meaning |
|---|---|
| `foods[].food_code` | Unique integer identifier assigned to the food item in the Canadian Nutrient File. |
| `foods[].food_description` | Official text name and preparation details of the food item in the selected language. |
| `foods[].url` | Web link to Health Canada's official serving-size and portion page for this food item. |
| `count` | Number of food items returned in the current response page. |
| `total_matches` | Total number of foods matching the search query across the entire database. |
| `total_foods` | Total count of all food records available in the Canadian Nutrient File database. |
| `limit` | Maximum number of rows requested per page. |
| `offset` | Number of matching rows skipped before producing the current page. |
| `next_offset` | Continuation offset value to pass into the next request to fetch the subsequent page of results. |

### Notes

- Searches are case- and accent-insensitive; all terms in the query must match within the food description in any order, while an all-digit query matches exact food codes.
- Use `limit` and `offset` to paginate through results, referencing `next_offset` to retrieve the next page.
- When a query yields no results, the API returns an empty `foods` array with `total_matches` set to 0.
- Pass the returned `food_code` to [food-nutrition-canada-ca/get-food](get-food.md) to inspect detailed nutrient values and portion measures.
- Data comes from Canadian Nutrient File, Health Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/food-nutrition-canada-ca/search-foods.json`](../../../catalog/models/food-nutrition-canada-ca/search-foods.json) · Store page: https://www.sandbase.ai/model/food-nutrition-canada-ca/search-foods
