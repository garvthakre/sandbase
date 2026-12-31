# RIVM NEVO-online Food Details API: pricing, parameters and code examples

`nevo-online-rivm-nl/get-food` · data API · RIVM NEVO-online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rivm-nevo-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nevo-online-rivm-nl%2Fget-food#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_foods returned a NEVO code, or when the code is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Fget-food#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Fget-food#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nevo-online-rivm-nl/get-food", "nevo_code": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nevo-online-rivm-nl/get-food', {'nevo_code': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nevo-online-rivm-nl/get-food", {
  "nevo_code": 10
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
	result, err := c.Run(ctx, "nevo-online-rivm-nl/get-food", sandbase.Params{
		"nevo_code": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nevo-online-rivm-nl/get-food` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Label language for the food name, nutrient groups and nutrient names.  |
| `nevo_code` | number | yes | NEVO food code, for example 513.  |

## Details

This API returns the full nutritional profile and metadata for a single food item identified by its NEVO code. It provides names, reference quantities, fortification markers, recipe components, and an itemized breakdown of all recorded nutrients with their units, values, and calculation sources. Requests require a numeric NEVO code and support an optional language code for translated labels.

### Use cases

- Retrieving complete macro- and micronutrient breakdowns for foods selected via search.
- Normalizing dietary intake calculations against standard per-100g or per-100ml reference quantities.
- Checking source references and calculation formulas used to determine specific nutrient values.
- Inspecting recipe constituent ingredients when analyzing composite food items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nevo-online-rivm-nl/get-food" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nevo_code": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Label language for the food name, nutrient groups and nutrient names. |
| `nevo_code` | number | Yes | NEVO food code, for example 513. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "NEVO-online versie 2025/9.0, RIVM, Bilthoven",
  "fortified_with": [],
  "lang": "nl",
  "name": "Aubergine rauw",
  "nevo_code": 10,
  "nevo_version": "NEVO-Online 2025 9.0",
  "nutrient_count": 126,
  "nutrients": [
    {
      "flag": null,
      "group": "Energie en macronutriënten",
      "level": 0,
      "name": "Energie kJ",
      "reference": "Berekend obv andere voedingsstoffen mbv een formule: kJ = 17 kJ/g eiwit + 17 kJ/g koolhydraten (excl voedingsvezel en polyolen) + 8 kJ/g voedingsvezel + 37 k...",
      "source_code": "MI0114",
      "unit": "kJ",
      "value": 84
    }
  ],
  "observed_at_ms": 1798475742256,
  "quantity": "per 100g",
  "recipe": null,
  "remark": null,
  "source_url": "https://nevo-online.rivm.nl/Home/GetProductsDetailsByNevoCode?nevoCode=10&langSetting=nl",
  "synonym": null,
  "traces_of": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The primary name of the food item in the selected language. |
| `nevo_code` | The unique numeric identifier of the food product in the NEVO database. |
| `quantity` | The reference portion size applied to all nutrient values, typically 'per 100g' or 'per 100ml'. |
| `nutrient_count` | The total number of individual nutrient measurements provided in the nutrients array. |
| `nutrients[].name` | The name of the nutrient or energy measurement. |
| `nutrients[].group` | The broad category classification of the nutrient, such as macronutrients or vitamins. |
| `nutrients[].value` | The numeric quantity of the nutrient present per reference portion. |
| `nutrients[].unit` | The measurement unit for the nutrient value, such as 'g', 'kJ', or 'kcal'. |
| `nutrients[].source_code` | The internal reference code denoting the literature or laboratory source for the measurement. |
| `recipe` | A list of constituent ingredient components if the food is a compound recipe, or null for base foods. |

### Notes

- Locate valid food identifiers beforehand using [nevo-online-rivm-nl/search-foods](search-foods.md).
- The `lang` parameter determines the output language for food names, nutrient group names, and nutrient labels.
- All values in the `nutrients` array are normalized to the portion stated in `quantity` rather than a variable serving size.
- Data comes from RIVM NEVO-online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nevo-online-rivm-nl/get-food.json`](../../../catalog/models/nevo-online-rivm-nl/get-food.json) · Store page: https://www.sandbase.ai/model/nevo-online-rivm-nl/get-food
