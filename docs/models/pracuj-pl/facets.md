# Pracuj.pl Facets API: pricing, parameters and code examples

`pracuj-pl/facets` · data API · Pracuj.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pracuj-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pracuj-pl%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see how a search splits by category, seniority, contract type, schedule or work mode before filtering, or to pick filter ids for `search_offers`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pracuj-pl/facets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pracuj-pl/facets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pracuj-pl/facets", {});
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
	result, err := c.Run(ctx, "pracuj-pl/facets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pracuj-pl/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City.  |
| `keyword` | string |  | Keyword.  |
| `group_by` | array |  | Dimensions to count by.  |
| `radius_km` | number |  | Radius km.  |
| `subservice` | string |  | Subservice.  |

## Details

The Pracuj.pl Facets API returns job offer counts grouped by standard filter dimensions such as job categories, seniority levels, contract types, work schedules, and work modes. It accepts optional search constraints including keywords, city names, radius, and target dimensions to aggregate. Use this endpoint to inspect the distribution of matching job listings or to retrieve parameter codes for downstream searches.

### Use cases

- Display dynamic offer counts alongside sidebar filter options in a job search interface.
- Retrieve filter value codes needed to narrow queries in the [pracuj-pl/search-offers](search-offers.md) API.
- Analyze the distribution of available positions across different contract types for a given city.
- Check how many listings exist across experience levels before applying strict seniority filters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pracuj-pl/facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City. |
| `group_by` | array<string> | No | Dimensions to count by. |
| `keyword` | string | No | Keyword. |
| `radius_km` | number | No | Radius km. |
| `subservice` | string | No | Subservice. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "PL",
  "facets": [
    {
      "dimension": "categories",
      "items": [
        {
          "count": 10451,
          "key": "5028"
        }
      ],
      "parameter": "cc"
    }
  ],
  "observed_at_ms": 1798437211312,
  "subservice": "all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code for the search region, such as PL. |
| `facets[]` | List of facet aggregation groups, each representing a single search dimension. |
| `facets[].dimension` | Name of the aggregated dimension, such as categories, position_levels, or contract_types. |
| `facets[].parameter` | Query parameter abbreviation used by search endpoints to filter by this dimension, such as cc or tc. |
| `facets[].items[]` | List of available filter options and their matching offer counts within the dimension. |
| `facets[].items[].key` | Numeric or alphanumeric identifier for the specific filter value. |
| `facets[].items[].count` | Total number of job offers matching this filter key under the requested criteria. |
| `observed_at_ms` | Timestamp when the aggregation was recorded, expressed in Unix milliseconds. |
| `subservice` | Name of the Pracuj.pl subservice queried, such as all. |

### Notes

- The keys returned in `facets[].items[].key` contain IDs rather than text labels; resolve human-readable names using the [pracuj-pl/dictionary](dictionary.md) API.
- The `group_by` parameter accepts an array of dimension strings (such as `categories`) to limit the facet categories returned in the response.
- Items include all dictionary options regardless of volume, meaning some keys may return with a `count` of zero.
- Data comes from Pracuj.pl and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pracuj-pl/facets.json`](../../../catalog/models/pracuj-pl/facets.json) · Store page: https://www.sandbase.ai/model/pracuj-pl/facets
