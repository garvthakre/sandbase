# RIVM NEVO-online Search Foods API: pricing, parameters and code examples

`nevo-online-rivm-nl/search-foods` · data API · RIVM NEVO-online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rivm-nevo-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nevo-online-rivm-nl%2Fsearch-foods#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a NEVO code by food name or to list the foods of a group; pass the code to get_food for the full nutrient table or several codes to compare_foods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Fsearch-foods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Fsearch-foods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nevo-online-rivm-nl/search-foods", "query": "Goudse"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nevo-online-rivm-nl/search-foods', {'query': 'Goudse'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nevo-online-rivm-nl/search-foods", {
  "query": "Goudse"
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
	result, err := c.Run(ctx, "nevo-online-rivm-nl/search-foods", sandbase.Params{
		"query": "Goudse",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nevo-online-rivm-nl/search-foods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Label language for food group names and nutrient labels; the data is the same in both.  |
| `limit` | number |  | Foods per page.  |
| `query` | string |  | Free text matched case-insensitively against the Dutch name, the English name, the synonym and the NEVO code; every whitespace-separated word must match. Omit it to list a whole food group.  |
| `nutrients` | array |  | Nutrient column tags to return per food instead of the default energy and macronutrient set, for example ['SUGAR_g', 'NA_mg', 'VITC_mg']; see list_nutrients. Matching is case-insensitive and 'ug' may stand for 'µg'.  |
| `food_group` | string |  | Exact food group name in the requested language, as returned by list_food_groups (for example 'Kaas' in nl, 'Cheese' in en). Case-insensitive.  |
| `continuation` | string |  | Cursor from a previous page's meta.page.next_cursor.  |

## Details

This API searches the Dutch NEVO food composition database by food name, synonym, or NEVO code, with optional filtering by food group. It returns paginated food items with their multilingual names, classifications, and nutrient values per 100 grams. A search query or a food group name is required to retrieve matching entries.

### Use cases

- Look up the unique NEVO code for a food item by typing its common Dutch or English name.
- List all food items classified under a specific food group such as dairy or bread.
- Retrieve baseline macronutrient and energy values per 100g for multiple matching food products.
- Find specific fortified foods or trace ingredient markers across a category of items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nevo-online-rivm-nl/search-foods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Goudse"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous page's meta.page.next_cursor. |
| `food_group` | string | No | Exact food group name in the requested language, as returned by list_food_groups (for example 'Kaas' in nl, 'Cheese' in en). Case-insensitive. |
| `lang` | string | No | Label language for food group names and nutrient labels; the data is the same in both. |
| `limit` | number | No | Foods per page. |
| `nutrients` | array<string> | No | Nutrient column tags to return per food instead of the default energy and macronutrient set, for example ['SUGAR_g', 'NA_mg', 'VITC_mg']; see list_nutrients. Matching is case-insensitive and 'ug' may stand for 'µg'. |
| `query` | string | No | Free text matched case-insensitively against the Dutch name, the English name, the synonym and the NEVO code; every whitespace-separated word must match. Omit it to list a whole food group. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "NEVO-online versie 2025/9.0, RIVM, Bilthoven",
  "count": 7,
  "food_group": null,
  "foods": [
    {
      "food_group": "Kaas",
      "fortified_with": [],
      "name": "Kaas Goudse 48+ gem",
      "name_en": "Cheese Gouda 48+ av",
      "name_nl": "Kaas Goudse 48+ gem",
      "nevo_code": 513,
      "nevo_version": "NEVO-Online 2025 9.0",
      "nutrients": [
        {
          "label": "kJ (kJ)",
          "tag": "ENERCJ_kJ",
          "unit": "kJ",
          "value": 1534
        }
      ],
      "quantity": "per 100g",
      "remark": null,
      "synonym": "Kaas 48+ Beemster e.d.",
      "traces_of": []
    }
  ],
  "lang": "nl",
  "nevo_version": "NEVO-Online 2025 9.0",
  "observed_at_ms": 1798478227514,
  "offset": 0,
  "query": "Goudse",
  "source_url": "https://nevo-online.rivm.nl/Home/GetJsonData?langSetting=nl",
  "total_matches": 7
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of food items returned in the current response page. |
| `total_matches` | Total number of food records matching the search criteria across all pages. |
| `foods[].nevo_code` | Unique integer identifier for the food item in the NEVO database. |
| `foods[].name` | Food item name in the requested language. |
| `foods[].name_en` | English name of the food item. |
| `foods[].food_group` | Name of the food group classification the item belongs to. |
| `foods[].quantity` | Portion reference used for all nutrient values, typically 'per 100g'. |
| `foods[].nutrients[].tag` | Standard nutrient identifier tag indicating the specific nutrient measured. |
| `foods[].nutrients[].value` | Numeric quantity of the nutrient present per standard portion. |
| `foods[].nutrients[].unit` | Unit of measurement for the nutrient value, such as 'kJ', 'kcal', or 'g'. |

### Notes

- When providing a multi-word `query`, every whitespace-separated word must match the entry's Dutch name, English name, synonym, or code.
- You can pass specific nutrient tags in the `nutrients` parameter found via [nevo-online-rivm-nl/list-nutrients](list-nutrients.md), or filter by food groups retrieved with [nevo-online-rivm-nl/list-food-groups](list-food-groups.md).
- Pagination uses the `continuation` cursor and `limit` parameter, with results indexed starting at `offset` 0.
- To retrieve the complete nutrient profile for a discovered food item, pass its `nevo_code` to [nevo-online-rivm-nl/get-food](get-food.md).
- Data comes from RIVM NEVO-online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nevo-online-rivm-nl/search-foods.json`](../../../catalog/models/nevo-online-rivm-nl/search-foods.json) · Store page: https://www.sandbase.ai/model/nevo-online-rivm-nl/search-foods
