# Tradera Categories API: pricing, parameters and code examples

`tradera/categories` · data API · Tradera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tradera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradera%2Fcategories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Before search, to get category_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Fcategories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Fcategories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradera/categories", "query": "laptop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradera/categories', {'query': 'laptop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradera/categories", {
  "query": "laptop"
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
	result, err := c.Run(ctx, "tradera/categories", sandbase.Params{
		"query": "laptop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradera/categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | A kind of goods, e.g. laptop, fotbollskort or klockor.  |

## Details

The Tradera Categories API resolves product keywords into corresponding Tradera marketplace categories. It takes a single text query representing a type of good and returns category IDs along with their display names and full hierarchical category paths. This category ID can then be used to scope queries in listing and search endpoints.

### Use cases

- Look up category IDs by product keyword before filtering items in tradera/search.
- Map internal inventory categories to Tradera's category hierarchy for automated listing preparation.
- Build a category auto-suggest or breadcrumb component for Swedish e-commerce interfaces.
- Verify where specific product types reside in Tradera's category tree.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradera/categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "laptop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | A kind of goods, e.g. laptop, fotbollskort or klockor. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category_id": 302393,
      "name": "Laptops",
      "path": "Datorer & Tillbehör > Datorer > Bärbara datorer > Laptops"
    }
  ],
  "count": 12
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | List of matching category records returned for the query. |
| `categories[]` | An individual category match object. |
| `categories[].category_id` | The unique integer identifier of the category. |
| `categories[].name` | The local display name of the category in Swedish. |
| `categories[].path` | The complete hierarchy breadcrumb from top-level parent to current category, separated by ' > '. |
| `count` | The total number of category matches identified for the provided search term. |

### Notes

- Searches produce more accurate matches when using Swedish terms (for example, 'klockor' or 'fotbollskort') rather than English equivalents.
- Pass the returned `category_id` into [tradera/search](search.md) to restrict item searches to a specific category.
- If the query returns no direct match or irrelevant items, re-query with broader terms or synonyms.
- Data comes from Tradera and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradera/categories.json`](../../../catalog/models/tradera/categories.json) · Store page: https://www.sandbase.ai/model/tradera/categories
