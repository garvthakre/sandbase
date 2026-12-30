# Hemköp Search Recipes API: pricing, parameters and code examples

`hemkop-se/search-recipes` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fsearch-recipes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a recipe id for get_recipe.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-recipes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fsearch-recipes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/search-recipes", "query": "mjölk"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/search-recipes', {'query': 'mjölk'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/search-recipes", {
  "query": "mjölk"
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
	result, err := c.Run(ctx, "hemkop-se/search-recipes", sandbase.Params{
		"query": "mjölk",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/search-recipes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index; default 0. Use next_page from the previous call.  |
| `size` | number |  | Results per page; default 30.  |
| `query` | string | yes | Free-text recipe search in Swedish.  |

## Details

This API searches Hemköp's recipe database using free-text queries in Swedish. It returns a paginated list of matching recipes with details such as titles, identifiers, cooking times, portion counts, and ingredient summaries. Requests require a query string and optionally accept pagination index and page size.

### Use cases

- Find recipe identifiers to retrieve complete instructions and ingredients using [hemkop-se/get-recipe](get-recipe.md).
- Filter recipes by keywords such as main ingredients or dish types in Swedish.
- Display recipe summary cards with preparation times, portion sizes, and image templates.
- Categorize search results using seasonal tags and high-level ingredient classifications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/search-recipes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "mjölk"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Zero-based page index; default 0. Use next_page from the previous call. |
| `query` | string | Yes | Free-text recipe search in Swedish. |
| `size` | number | No | Results per page; default 30. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "country": "SE",
  "currency": "SEK",
  "language": "sv",
  "next_page": 1,
  "observed_at_ms": 1798474475773,
  "page": 0,
  "page_size": 30,
  "query": "mjölk",
  "recipes": [
    {
      "cooking_time_minutes": 40,
      "id": "plattar",
      "image_url_template": "https://res.cloudinary.com/hemkop-eu/image/upload/c_fill,g_auto:custom_no_override,h_{h},q_auto,w_{w}/t_buy-recipe-splash-{device}/v1/recipeImages/1679273993...",
      "main_ingredients": [],
      "name": "Plättar – grundrecept",
      "number_of_ingredients": 5,
      "portions": 4,
      "short_description_html": "<p>Klassiska plättar är faktiskt lätt som en plätt att göra. Det är bara att följa grundreceptet nedan och sedan grädda smeten i en plättlagg. Smakliga plätt...",
      "tags": [],
      "url": "https://www.hemkop.se/recept/plattar"
    }
  ],
  "total_pages": 5,
  "total_results": 147
}
```

### Response fields

| Field | Meaning |
|---|---|
| `recipes[].id` | Unique string identifier for the recipe, used to retrieve full recipe details. |
| `recipes[].name` | Title of the recipe in Swedish. |
| `recipes[].cooking_time_minutes` | Estimated total preparation and cooking time in minutes. |
| `recipes[].portions` | Number of servings the recipe yields. |
| `recipes[].number_of_ingredients` | Total count of individual ingredients required by the recipe. |
| `recipes[].main_ingredients[]` | Broad ingredient categories or primary components, such as fish or pork. |
| `recipes[].tags[]` | Descriptive tags associated with the recipe, such as seasons or holidays. |
| `recipes[].image_url_template` | Cloudinary image URL containing placeholders for dimensions ({w}, {h}) and device type ({device}). |
| `next_page` | Zero-based index of the subsequent page of results, or null if no further pages exist. |
| `total_results` | Total number of recipes matching the search query across all pages. |

### Notes

- Search queries must be provided in Swedish (for example, 'mjölk', 'lax', or 'kyckling').
- Pagination is zero-based; pass the returned `next_page` value to the `page` parameter to fetch subsequent results.
- Recipe identifiers found in `recipes[].id` can be looked up directly in [hemkop-se/get-recipe](get-recipe.md) to fetch complete ingredient lists and step-by-step instructions.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/search-recipes.json`](../../../catalog/models/hemkop-se/search-recipes.json) · Store page: https://www.sandbase.ai/model/hemkop-se/search-recipes
