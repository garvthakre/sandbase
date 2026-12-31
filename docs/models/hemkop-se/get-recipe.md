# Hemköp Recipe Details API: pricing, parameters and code examples

`hemkop-se/get-recipe` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Fget-recipe#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full recipe from a search_recipes id or a hemkop.se/recept/ URL slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-recipe#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Fget-recipe#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/get-recipe", "recipe_id": "laxpasta-med-kallrokt-lax"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/get-recipe', {'recipe_id': 'laxpasta-med-kallrokt-lax'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/get-recipe", {
  "recipe_id": "laxpasta-med-kallrokt-lax"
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
	result, err := c.Run(ctx, "hemkop-se/get-recipe", sandbase.Params{
		"recipe_id": "laxpasta-med-kallrokt-lax",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/get-recipe` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `recipe_id` | string | yes | Recipe slug such as laxpasta-med-kallrokt-lax. Pattern: ^[a-z0-9-]{1,200}$.  |

## Details

The Hemköp Get Recipe API returns comprehensive recipe details, including structured ingredients, instructions, cooking duration, allergens, and estimated total costs. It requires a recipe slug identifier, which can be extracted from search results or Hemköp recipe URLs. The response also lists specific Hemköp grocery items mapped to the recipe's ingredients with current itemized pricing and active promotions.

### Use cases

- Display cooking instructions and structured ingredient lists in a meal-planning application.
- Calculate estimated meal budgets and shopping lists using current Swedish grocery prices.
- Screen recipes automatically for dietary restrictions using the listed allergen identifiers.
- Enable automated grocery ordering by matching recipe ingredients to direct store product codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/get-recipe" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"recipe_id": "laxpasta-med-kallrokt-lax"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `recipe_id` | string | Yes | Recipe slug such as laxpasta-med-kallrokt-lax. Pattern: ^[a-z0-9-]{1,200}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allergens": [
    "gluten"
  ],
  "cooking_time_minutes": 30,
  "country": "SE",
  "currency": "SEK",
  "estimated_price": {
    "currency": "SEK",
    "formatted": "178,17 kr",
    "value": 178.17
  },
  "id": "laxpasta-med-kallrokt-lax",
  "image_url_template": "https://res.cloudinary.com/hemkop-eu/image/upload/c_fill,g_auto:custom_no_override,h_{h},q_auto,w_{w}/v1/recipeImages/16889079398430",
  "ingredients_html": "<p>300 g pasta</p>\n<p>300 g kallrökt lax</p>\n<p>1 st citron</p>\n<p>3 msk kapris</p>\n<p>2 dl crème fraiche</p>\n<p>1 tsk dijonsenap</p>\n<p>0,5 dl gräslök</p>\n<...",
  "instructions_html": "<ol>\n\t<li>Koka pastan i lättsaltat vatten enligt anvisning på förpackningen.</li>\n\t<li>Skär laxen i småbitar.</li>\n\t<li>Riv det yttersta skalet av citronen o...",
  "keywords": [
    "Middag"
  ],
  "language": "sv",
  "max_portions": 20,
  "min_portions": 1,
  "name": "Laxpasta med kallrökt lax",
  "number_of_ingredients": 8,
  "observed_at_ms": 1798474473051,
  "portions": 4,
  "products_to_buy": [
    {
      "basket_type": "ST",
      "category_path": "skafferi/kryddor-och-smaksattare/saser",
      "code": "101548685_ST",
      "compare_price": "18,88 kr",
      "compare_price_unit": "kg",
      "deposit_price": null,
      "display_volume": "1kg",
      "image_url": "https://assets.axfood.se/image/upload/f_auto,t_200/07311043008322_C1N1_s01",
      "labels": [],
      "lowest_historical_price": null,
      "manufacturer": "Garant",
      "name": "Spaghetti",
      "online": true,
      "out_of_stock": false,
      "price": "18,88 kr",
      "price_unit": "kr/st",
      "price_value": 18.88,
      "promotions": [],
      "savings_amount": null,
      "url": "https://www.hemkop.se/produkt/spaghetti-101548685_ST"
    }
  ],
  "sections": [
    {
      "header": null,
      "ingredients": [
        {
          "amount": 300,
          "name": "pasta",
          "unit": "g"
        }
      ]
    }
  ],
  "short_description_html": "<p>I den här laxpastan är krämigt nyckelordet! Och vi kan garantera att den blir poppis hos alla i familjen, kanske tack vare kaprisen och den färska gräslök...",
  "url": "https://www.hemkop.se/recept/laxpasta-med-kallrokt-lax"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique identifier and URL slug for the recipe. |
| `cooking_time_minutes` | Estimated total time required to prepare and cook the recipe, in minutes. |
| `allergens[]` | Specific allergen tags associated with the recipe's ingredients, such as gluten or dairy. |
| `estimated_price.value` | The estimated total ingredient cost as a floating-point numeric value in Swedish Krona (SEK). |
| `sections[].ingredients[].amount` | Numeric quantity of the ingredient needed for the default portion count. |
| `sections[].ingredients[].unit` | Measurement unit for the ingredient amount, such as grams (g) or pieces (st). |
| `products_to_buy[].code` | Store product identifier for the grocery item recommended to fulfill an ingredient. |
| `products_to_buy[].price_value` | Current unit price of the recommended product as a decimal value in SEK. |
| `products_to_buy[].promotions[].cart_label` | Promotional deal text applied to the item, such as bundle pricing conditions. |

### Notes

- The `recipe_id` parameter must match the pattern `^[a-z0-9-]{1,200}$` and corresponds to the slug at the end of a `hemkop.se/recept/` URL.
- Recipe identifiers can be retrieved in bulk by querying [hemkop-se/search-recipes](search-recipes.md).
- Product identifiers found in `products_to_buy[].code` can be looked up individually via [hemkop-se/get-product](get-product.md) for additional nutritional and stock metadata.
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/get-recipe.json`](../../../catalog/models/hemkop-se/get-recipe.json) · Store page: https://www.sandbase.ai/model/hemkop-se/get-recipe
