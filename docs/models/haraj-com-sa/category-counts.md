# Haraj Category Counts API: pricing, parameters and code examples

`haraj-com-sa/category-counts` · data API · Haraj · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/haraj.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=haraj-com-sa%2Fcategory-counts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing cities before a search, or sizing a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fcategory-counts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fcategory-counts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "haraj-com-sa/category-counts", "category": "خدمات قانونية"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('haraj-com-sa/category-counts', {'category': 'خدمات قانونية'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("haraj-com-sa/category-counts", {
  "category": "خدمات قانونية"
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
	result, err := c.Run(ctx, "haraj-com-sa/category-counts", sandbase.Params{
		"category": "خدمات قانونية",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/haraj-com-sa/category-counts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string | yes | One of Haraj's own category names, exactly, in Arabic: دبابات motorcycles, دباب هوندا Honda motorcycles, تويوتا Toyota, كامري Camry, خدمات قانونية legal services, خدمات نظافة cleaning, مشاريع واستثمارات projects and…  |

## Details

This API returns the number of active listings in a specified Haraj category across its ten largest cities. It accepts a single exact Arabic category name as input. The counts represent total ads published rather than distinct advertisers.

### Use cases

- Sizing category listing inventory across major Saudi metropolitan areas prior to data collection.
- Comparing regional supply density between cities like Riyadh and Jeddah for a specific vertical.
- Deciding which geographic regions to prioritize when filtering listing searches.
- Tracking shifts in total ad volume across top regional markets over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/haraj-com-sa/category-counts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "خدمات قانونية"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | One of Haraj's own category names, exactly, in Arabic: دبابات motorcycles, دباب هوندا Honda motorcycles, تويوتا Toyota, كامري Camry, خدمات قانونية legal services, خدمات نظافة cleaning, مشاريع واستثمارات projects and investments, وظائف jobs. filter_values finds the others by English or Arabic name. Without a model year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "خدمات قانونية",
  "cities": [
    {
      "ads": 967,
      "city": "الرياض"
    }
  ],
  "count": 10,
  "observed_at_ms": 1798473023489
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The exact Haraj category name in Arabic that was queried. |
| `cities[]` | A list containing the listing breakdown for the top ten cities by ad volume. |
| `cities[].ads` | The total number of active ads posted in this city under the requested category. |
| `cities[].city` | The name of the city or region in Arabic, such as الرياض or جده. |
| `count` | The total number of city records returned in the cities array, typically 10. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the count data was recorded. |

### Notes

- The category parameter requires an exact Haraj Arabic category string without model years; valid names can be retrieved using [haraj-com-sa/filter-values](filter-values.md).
- Results are limited to the ten cities with the highest ad counts for the requested category.
- To estimate unique advertisers rather than ad totals, iterate through search results using [haraj-com-sa/search](search.md) and deduplicate distinct seller names.
- Data comes from Haraj and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/haraj-com-sa/category-counts.json`](../../../catalog/models/haraj-com-sa/category-counts.json) · Store page: https://www.sandbase.ai/model/haraj-com-sa/category-counts
