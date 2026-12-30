# RIVM NEVO-online List Nutrients API: pricing, parameters and code examples

`nevo-online-rivm-nl/list-nutrients` · data API · RIVM NEVO-online · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rivm-nevo-online.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nevo-online-rivm-nl%2Flist-nutrients#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find nutrient tags for search_foods or compare_foods.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Flist-nutrients#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nevo-online-rivm-nl%2Flist-nutrients#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nevo-online-rivm-nl/list-nutrients"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nevo-online-rivm-nl/list-nutrients', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nevo-online-rivm-nl/list-nutrients", {});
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
	result, err := c.Run(ctx, "nevo-online-rivm-nl/list-nutrients", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nevo-online-rivm-nl/list-nutrients` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Lang.  |

## Details

This endpoint returns the complete list of nutrient columns available in the RIVM NEVO food composition database, including identifier tags, measurement units, categories, and localized labels. It accepts an optional language parameter (`lang`) to control the language of descriptive text. Use this data to retrieve the exact nutrient tags required by downstream food search and comparison endpoints.

### Use cases

- Look up stable nutrient tags needed to filter or sort foods in nevo-online-rivm-nl/search-foods.
- Populate user interface selectors with localized nutrient names and their corresponding measurement units.
- Organize reporting metrics by nutrient classification groups such as macronutrients, vitamins, or minerals.
- Map database column IDs to standardized nutrient codes for dietary analysis pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nevo-online-rivm-nl/list-nutrients" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Lang. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 137,
  "lang": "nl",
  "nutrients": [
    {
      "column_id": 4149,
      "group": "Energie en macronutriënten",
      "label": "kJ (kJ)",
      "tag": "ENERCJ_kJ",
      "unit": "kJ"
    }
  ],
  "observed_at_ms": 1798475741678,
  "source_url": "https://nevo-online.rivm.nl/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of nutrient records returned. |
| `lang` | Language code used for the nutrient labels and group classifications, such as 'nl'. |
| `nutrients[]` | List of individual nutrient definitions present in the database. |
| `nutrients[].column_id` | Internal numeric identifier for the nutrient column in the NEVO table. |
| `nutrients[].group` | Category or biological classification of the nutrient, such as energy and macronutrients. |
| `nutrients[].label` | Human-readable display name of the nutrient in the requested language, often including the unit. |
| `nutrients[].tag` | Stable alphanumeric identifier used as a parameter key in food search and comparison queries. |
| `nutrients[].unit` | Unit of measurement for the nutrient, such as 'kJ', 'kcal', or 'g'. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data record was recorded. |
| `source_url` | Direct URL to the underlying NEVO-online source table. |

### Notes

- Supply the `lang` parameter (for example, `"nl"`) to adjust the output language for `label` and `group` fields.
- The `nutrients[].tag` values serve as the stable query keys required by [nevo-online-rivm-nl/search-foods](search-foods.md).
- All nutrient definitions are returned in a single array; the endpoint does not paginate results.
- Data comes from RIVM NEVO-online and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nevo-online-rivm-nl/list-nutrients.json`](../../../catalog/models/nevo-online-rivm-nl/list-nutrients.json) · Store page: https://www.sandbase.ai/model/nevo-online-rivm-nl/list-nutrients
