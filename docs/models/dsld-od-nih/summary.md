# NIH Dietary Supplement Label Database Summary API: pricing, parameters and code examples

`dsld-od-nih/summary` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fsummary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover the filter codes (product_type, supplement_form, target_group) and how many labels DSLD holds, or check data freshness.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fsummary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fsummary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/summary", {});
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
	result, err := c.Run(ctx, "dsld-od-nih/summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `entry_year_end` | number |  | Latest entry year, inclusive (default 2026)  |
| `entry_year_start` | number |  | Earliest entry year, inclusive (default 2011, DSLD's first year)  |

## Details

This API returns aggregate dietary supplement label counts grouped by product type, supplement form, and target consumer group for a specified range of entry years. It also provides database freshness metadata, including Elasticsearch index names and the API version. Requests accept optional start and end years to adjust the reporting window.

### Use cases

- Look up LanguaL taxonomy codes to filter downstream label searches by form, type, or demographic.
- Monitor total supplement label inventory and category growth across specific calendar years.
- Inspect index build dates and database versions to confirm data freshness before syncing records.
- Generate summary charts showing the distribution of supplement physical formats, such as capsules versus powders.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entry_year_end` | number | No | Latest entry year, inclusive (default 2026) |
| `entry_year_start` | number | No | Earliest entry year, inclusive (default 2011, DSLD's first year) |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api": {
    "es_index_processed": "dsldnxt_labels-2025-09-25p_upc1244 and dsldnxt_ing_groups-2025-09-25p",
    "title": "DSLD API",
    "version": "9.6.0",
    "version_timestamp": "November 2026"
  },
  "attribution": "National Institutes of Health, Office of Dietary Supplements. Dietary Supplement Label Database, 2026. https://dsld.od.nih.gov/",
  "entry_year_end": 2026,
  "entry_year_start": 2011,
  "license": "CC0 1.0 Universal (public domain), per https://dsld.od.nih.gov/api-guide",
  "observed_at_ms": 1798476238817,
  "product_types": [
    {
      "code": "a1325",
      "description": "Other Combinations",
      "label_count": 76506
    }
  ],
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/product-summary?date_start=2011&date_end=2026",
  "supplement_forms": [
    {
      "code": "e0159",
      "description": "Capsules",
      "label_count": 79832
    }
  ],
  "target_groups": [
    {
      "code": "p0250",
      "description": "All Adults and Children 4 Years and Above",
      "label_count": 213202
    }
  ],
  "total_count": 214790
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of supplement labels recorded in the database within the specified year range. |
| `entry_year_start` | Earliest label entry year included in the aggregate counts. |
| `entry_year_end` | Latest label entry year included in the aggregate counts. |
| `product_types[].code` | LanguaL identifier code representing the product classification. |
| `product_types[].label_count` | Number of supplement labels filed under the specified product type. |
| `supplement_forms[].description` | Human-readable name of the physical supplement format, such as capsules or powders. |
| `target_groups[].code` | LanguaL identifier code representing the intended consumer population. |
| `api.es_index_processed` | Names and processing dates of the underlying Elasticsearch indexes serving the data. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when this summary response was recorded. |

### Notes

- Taxonomy codes returned in `product_types[].code`, `supplement_forms[].code`, and `target_groups[].code` can be passed directly into [dsld-od-nih/search-labels](search-labels.md).
- Parameters `entry_year_start` and `entry_year_end` accept four-digit integer years and default to 2011 and 2026 respectively.
- This endpoint returns pre-aggregated summary counts across the entire database rather than paginated label records.
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/summary.json`](../../../catalog/models/dsld-od-nih/summary.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/summary
