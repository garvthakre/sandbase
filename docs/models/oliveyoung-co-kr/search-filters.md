# Olive Young Product Search Filters API: pricing, parameters and code examples

`oliveyoung-co-kr/search-filters` · data API · Olive Young · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/olive-young.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oliveyoung-co-kr%2Fsearch-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To narrow a search by category or brand, or to see how hits distribute across categories and brands.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fsearch-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oliveyoung-co-kr%2Fsearch-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oliveyoung-co-kr/search-filters", "query": "토너"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oliveyoung-co-kr/search-filters', {'query': '토너'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oliveyoung-co-kr/search-filters", {
  "query": "토너"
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
	result, err := c.Run(ctx, "oliveyoung-co-kr/search-filters", sandbase.Params{
		"query": "토너",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oliveyoung-co-kr/search-filters` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Search keyword.  |

## Details

This API returns search filter facets and product counts for a specified search term on Olive Young. It outputs hierarchical categories, brand codes, attribute groupings, and promotional benefit flags. The request requires a single text search query.

### Use cases

- Retrieve valid category IDs and brand codes to construct refined product searches.
- Analyze the distribution of search matches across top-level and sub-level product categories.
- Identify top brands and their relative catalog share for a specific product keyword.
- Map available product attributes such as functional benefits and active ingredients for a search term.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oliveyoung-co-kr/search-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "토너"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Search keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": [
    {
      "count": 1903,
      "id": "bbd9fc077fd679d49858e394a5087863",
      "name": "주요기능",
      "values": [
        {
          "count": 312,
          "id": "72ff9ca39c2e937a886d15d340972912",
          "name": "진정"
        }
      ]
    }
  ],
  "benefits": [
    {
      "key": "ASSOC_PROMT_STD_CNT",
      "values": [
        {
          "count": 633,
          "value": "0"
        }
      ]
    }
  ],
  "brands": [
    {
      "code": "A002756",
      "count": 21,
      "name": "라운드랩"
    }
  ],
  "categories": [
    {
      "children": [
        {
          "count": 373,
          "id": "100000100010013",
          "name": "스킨/토너"
        }
      ],
      "count": 476,
      "id": "10000010001",
      "name": "스킨케어"
    }
  ],
  "country": "KR",
  "language": "ko",
  "observed_at_ms": 1798474110030,
  "query": "토너"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].id` | Unique identifier for the category, which can be passed to search endpoints. |
| `categories[].name` | Display name of the category in Korean. |
| `categories[].count` | Total number of matching search results within the category. |
| `categories[].children[].id` | Unique identifier for the subcategory. |
| `brands[].code` | Alphanumeric brand identifier code used for filtering. |
| `brands[].count` | Number of products associated with the brand that match the search query. |
| `attributes[].name` | Name of the product attribute group, such as primary function or main ingredient. |
| `attributes[].values[].name` | Specific attribute value or feature tag within the attribute group. |
| `benefits[].key` | Promotion or benefit flag identifier, such as coupon applicability. |
| `observed_at_ms` | Unix timestamp in milliseconds when the facet data was captured. |

### Notes

- Category identifiers and brand codes from this response can be used to filter results in [oliveyoung-co-kr/search](search.md).
- Search keywords must be submitted as strings, typically in Korean for domestic catalog matches.
- Facet counts indicate the total number of live product listings matching both the search term and that specific filter.
- Data comes from Olive Young and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oliveyoung-co-kr/search-filters.json`](../../../catalog/models/oliveyoung-co-kr/search-filters.json) · Store page: https://www.sandbase.ai/model/oliveyoung-co-kr/search-filters
