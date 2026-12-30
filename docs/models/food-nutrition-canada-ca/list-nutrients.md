# Canadian Nutrient File, Health Canada List Nutrients API: pricing, parameters and code examples

`food-nutrition-canada-ca/list-nutrients` · data API · Canadian Nutrient File, Health Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadian-nutrient-file-health-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=food-nutrition-canada-ca%2Flist-nutrients#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To pick `nutrient_ids` for `get_food` or the `nutrient_id` for `search_foods_by_nutrient`, or to decode unit, group and source codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Flist-nutrients#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=food-nutrition-canada-ca%2Flist-nutrients#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "food-nutrition-canada-ca/list-nutrients"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('food-nutrition-canada-ca/list-nutrients', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("food-nutrition-canada-ca/list-nutrients", {});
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
	result, err := c.Run(ctx, "food-nutrition-canada-ca/list-nutrients", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/food-nutrition-canada-ca/list-nutrients` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Lang.  |
| `query` | string |  | Substring to find in the nutrient name, display name, symbol or tagname (e.g. 'vitamin d', 'PROT', 'folate'). Omitted or empty returns all 152 nutrients (~40 KB).  |
| `group_id` | number |  | Keep only nutrients of this CNF nutrient group (1 Proximates, 2 Other Carbohydrates, 3 Minerals, 4 Vitamins, 5 Amino Acids, 6 Lipids, 7 Other components).  |

## Details

This API returns reference data from the Canadian Nutrient File, including the dictionary of 152 nutrients, high-level nutrient groups, and data source provenance codes. It takes optional parameters to filter nutrients by keyword or nutrient group, as well as a language code.

### Use cases

- Find the specific nutrient ID or code for a given nutrient name, symbol, or INFOODS tagname.
- Look up measurement units and standard decimal display rules for rendering nutrient values.
- Retrieve valid nutrient IDs to use as inputs for searching foods with search-foods-by-nutrient.
- Decode numeric source and provenance codes returned in food nutrient analysis reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/food-nutrition-canada-ca/list-nutrients" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group_id` | number | No | Keep only nutrients of this CNF nutrient group (1 Proximates, 2 Other Carbohydrates, 3 Minerals, 4 Vitamins, 5 Amino Acids, 6 Lipids, 7 Other components). |
| `lang` | string | No | Lang. |
| `query` | string | No | Substring to find in the nutrient name, display name, symbol or tagname (e.g. 'vitamin d', 'PROT', 'folate'). Omitted or empty returns all 152 nutrients (~40 KB). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Canadian Nutrient File, Health Canada. Open Government Licence - Canada.",
  "count": 152,
  "group_id": null,
  "groups": [
    {
      "name": "Proximates",
      "nutrient_group_id": 1,
      "order": 1
    }
  ],
  "lang": "en",
  "nutrients": [
    {
      "decimals": 0,
      "group_id": 7,
      "group_name": "Other components",
      "name": "ASPARTAME",
      "nutrient_code": 550,
      "nutrient_name_id": 550,
      "symbol": "ASPA",
      "tagname": null,
      "unit": "mg",
      "web_name": "Aspartame",
      "web_order": 15
    }
  ],
  "observed_at_ms": 1798475767150,
  "query": null,
  "source_url": "https://food-nutrition.canada.ca/api/canadian-nutrient-file/nutrientname/?lang=en&type=json",
  "sources": [
    {
      "description": "Imputed data that USDA has deleted",
      "nutrient_source_code": 18,
      "nutrient_source_id": 108
    }
  ],
  "total": 152
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of nutrient records returned in the current response matching any filters. |
| `groups[].nutrient_group_id` | Numeric identifier for the nutrient category, ranging from 1 to 7. |
| `groups[].name` | Descriptive name of the nutrient category, such as Proximates or Minerals. |
| `nutrients[].nutrient_name_id` | Unique numeric identifier for the specific nutrient definition. |
| `nutrients[].name` | Official uppercase name of the nutrient. |
| `nutrients[].web_name` | Formatted display name for public-facing web presentations. |
| `nutrients[].unit` | Standard measurement unit for the nutrient quantity, such as g, mg, or µg. |
| `nutrients[].symbol` | Short standardized text abbreviation for the nutrient. |
| `nutrients[].tagname` | INFOODS international component identifier tagname, or null if not assigned. |
| `sources[].description` | Explanation of how the nutrient value was derived, measured, or adjusted. |

### Notes

- Omitting both `query` and `group_id` returns the full dictionary of all 152 nutrients.
- The `groups` and `sources` reference arrays are always included in full regardless of filters applied to `nutrients`.
- Use the `nutrient_name_id` values from this endpoint when calling [search-foods-by-nutrient](search-foods-by-nutrient.md) or decoding values in [get-food](get-food.md).
- Data comes from Canadian Nutrient File, Health Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/food-nutrition-canada-ca/list-nutrients.json`](../../../catalog/models/food-nutrition-canada-ca/list-nutrients.json) · Store page: https://www.sandbase.ai/model/food-nutrition-canada-ca/list-nutrients
