# Haraj Filter Values API: pricing, parameters and code examples

`haraj-com-sa/filter-values` · data API · Haraj · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/haraj.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=haraj-com-sa%2Ffilter-values#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before a search that needs a category or city name you do not have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Ffilter-values#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Ffilter-values#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "haraj-com-sa/filter-values", "filter": "category"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('haraj-com-sa/filter-values', {'filter': 'category'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("haraj-com-sa/filter-values", {
  "filter": "category"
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
	result, err := c.Run(ctx, "haraj-com-sa/filter-values", sandbase.Params{
		"filter": "category",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/haraj-com-sa/filter-values` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filter` | string | yes | Filter.  |
| `parent` | string |  | List the values directly under this one, e.g. تويوتا for Toyota models. Leave out for the top level.  |
| `contains` | string |  | Part of the Arabic or English name, e.g. camry. Not combinable with parent.  |

## Details

This API returns Haraj's taxonomy and location filter values, providing both Arabic names and English labels for categories and cities. It requires a target filter type such as category, and optionally accepts a parent value to traverse taxonomy hierarchies or a substring search to match names.

### Use cases

- Look up the exact Arabic category values needed to run filtered queries in [haraj-com-sa/search](search.md).
- Browse car make and model hierarchies by querying child values under a parent brand like Toyota.
- Translate English category names into the corresponding Arabic values expected by Haraj's platform.
- Check whether a specific category accepts model year parameters before constructing vehicle search filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/haraj-com-sa/filter-values" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filter": "category"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contains` | string | No | Part of the Arabic or English name, e.g. camry. Not combinable with parent. |
| `filter` | string | Yes | Filter. |
| `parent` | string | No | List the values directly under this one, e.g. تويوتا for Toyota models. Leave out for the top level. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "matched_count": 21,
  "values": [
    {
      "has_children": true,
      "name_en": "Cars",
      "parent": null,
      "takes_model_year": false,
      "value": "حراج السيارات"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of filter items returned in the values array. |
| `matched_count` | The total number of filter items that matched the request criteria. |
| `values[]` | A list containing individual filter entry objects. |
| `values[].has_children` | Boolean indicator that is true if this entry has subcategories or child values beneath it. |
| `values[].name_en` | The English label or translation for the filter entry. |
| `values[].parent` | The identifier of the parent category, or null if the entry is at the top level. |
| `values[].takes_model_year` | Boolean indicator that is true if listings under this category support model year filtering. |
| `values[].value` | The canonical Arabic string used as the input value for Haraj search and filtering parameters. |

### Notes

- The `contains` and `parent` query parameters are mutually exclusive and cannot be used in the same request.
- Leaving `parent` unset returns top-level categories or locations where the parent field is null.
- Use the resulting Arabic `values[].value` strings to populate category filters in [haraj-com-sa/search](search.md) or check inventory with [haraj-com-sa/category-counts](category-counts.md).
- Data comes from Haraj and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/haraj-com-sa/filter-values.json`](../../../catalog/models/haraj-com-sa/filter-values.json) · Store page: https://www.sandbase.ai/model/haraj-com-sa/filter-values
