# crates.io Category Directory API: pricing, parameters and code examples

`crates/list-categories` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Flist-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover category slugs for `search_crates.category`, or compare category sizes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/list-categories", {});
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
	result, err := c.Run(ctx, "crates/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `cursor` | string |  | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$.  |
| `per_page` | number |  | Per page.  |

## Details

Returns a flat list of crates.io category metadata, including slug identifiers, display names, descriptions, and total crate counts. All query parameters are optional, accepting pagination controls and sorting options.

### Use cases

- Discover valid category slugs to filter crate queries in [crates/search-crates](search-crates.md).
- Compare the total number of published crates across different categories.
- Display a browsable directory of Rust package categories with descriptions.
- Sort categories alphabetically or by crate volume to identify prominent ecosystem domains.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$. |
| `per_page` | number | No | Per page. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "crates_count": 18535,
      "created_at": "2017-01-17T19:13:05.112025Z",
      "description": "Idiomatic wrappers of specific APIs for convenient access from Rust. Includes HTTP API wrappers as well. Non-idiomatic or unsafe bindings can be found in Ext...",
      "name": "API bindings",
      "slug": "api-bindings"
    }
  ],
  "observed_at_ms": 1798475273481,
  "page": 1,
  "per_page": 100,
  "sort": "alpha",
  "source_url": "https://crates.io/api/v1/categories?sort=alpha&page=1&per_page=100",
  "total": 58
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].slug` | The machine-readable identifier for the category, used as a filter value in search requests. |
| `categories[].name` | The human-readable display title of the category. |
| `categories[].description` | A text summary describing what types of crates belong to the category. |
| `categories[].crates_count` | The total number of crates categorized under this topic. |
| `categories[].created_at` | The ISO 8601 timestamp indicating when the category was created. |
| `page` | The current page number returned in the response. |
| `per_page` | The maximum number of category items requested per page. |
| `total` | The total number of categories matching the query. |
| `sort` | The sort ordering applied to the results, such as alpha. |

### Notes

- Pagination is numeric; provide the next page index as a string of digits in the `cursor` parameter.
- The `sort` parameter can be configured to sort alphabetically with values like `alpha`.
- Category `slug` values obtained from this endpoint can be passed to [crates/search-crates](search-crates.md) to filter crates by topic.
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/list-categories.json`](../../../catalog/models/crates/list-categories.json) · Store page: https://www.sandbase.ai/model/crates/list-categories
