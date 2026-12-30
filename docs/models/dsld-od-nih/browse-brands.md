# NIH Dietary Supplement Label Database Browse Brands API: pricing, parameters and code examples

`dsld-od-nih/browse-brands` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fbrowse-brands#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find how DSLD spells a brand before calling brand_products or search_labels with a `brand` filter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrowse-brands#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrowse-brands#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/browse-brands", "method": "by_keyword", "query": "Nature"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/browse-brands', {'method': 'by_keyword', 'query': 'Nature'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/browse-brands", {
  "method": "by_keyword",
  "query": "Nature"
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
	result, err := c.Run(ctx, "dsld-od-nih/browse-brands", sandbase.Params{
		"method": "by_keyword",
		"query": "Nature",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/browse-brands` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | A single letter A-Z or `Other` for by_letter; a keyword for by_keyword  |
| `method` | string | yes | Method.  |
| `offset` | number |  | Zero-based offset of the first hit; pass `next_offset` from the previous page  |
| `page_size` | number |  | Hits per page (1-500)  |

## Details

This API returns a list of distinct dietary supplement brand names matching an alphabetical or keyword search, along with sample product label IDs. It requires specifying a search method (`by_letter` or `by_keyword`) and a query string, with optional parameters for pagination offset and page size.

### Use cases

- Verify the exact spelling of a brand name before searching for its products.
- Build an alphabetical directory of dietary supplement brand names starting with a given letter.
- Find all registered brands containing a specific term such as "Nature" or "Herb".
- Obtain sample label IDs to inspect representative product records for discovered brands.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/browse-brands" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"method": "by_keyword", "query": "Nature"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `method` | string | Yes | Method. |
| `offset` | number | No | Zero-based offset of the first hit; pass `next_offset` from the previous page |
| `page_size` | number | No | Hits per page (1-500) |
| `query` | string | Yes | A single letter A-Z or `Other` for by_letter; a keyword for by_keyword |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brands": [
    {
      "brand_name": "Alive By Nature",
      "example_dsld_id": 230807,
      "label_count_in_page": 14
    }
  ],
  "method": "by_keyword",
  "next_offset": 100,
  "observed_at_ms": 1798478792364,
  "offset": 0,
  "page_size": 100,
  "query": "Nature",
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/browse-brands/?method=by_keyword&q=Nature&size=100&from=0",
  "total_label_count": 2070
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brands[].brand_name` | The distinct brand name recorded in the database. |
| `brands[].example_dsld_id` | The label ID of the first product label associated with this brand within the current search page. |
| `brands[].label_count_in_page` | The number of individual product labels for this brand encountered on the current page. |
| `total_label_count` | The total number of product labels matching the query across all pages. |
| `offset` | The zero-based record offset used for the current page. |
| `page_size` | The number of label records evaluated per page, between 1 and 500. |
| `next_offset` | The zero-based offset to supply in the next request to fetch the subsequent page of results. |
| `query` | The search term, uppercase letter, or "Other" value used to filter brands. |

### Notes

- When using the `by_letter` method, set `query` to an individual letter (A–Z) or `Other` for non-alphabetic characters.
- Pagination iterates through label records rather than unique brands; pass `next_offset` into `offset` to fetch the next batch.
- Use discovered brand names to fetch full product inventories via [dsld-od-nih/brand-products](brand-products.md) or filter records in [dsld-od-nih/search-labels](search-labels.md).
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/browse-brands.json`](../../../catalog/models/dsld-od-nih/browse-brands.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/browse-brands
