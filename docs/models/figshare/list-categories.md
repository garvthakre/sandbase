# Figshare (figshare.com) List Categories API: pricing, parameters and code examples

`figshare/list-categories` · data API · Figshare (figshare.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/figshare-figshare-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=figshare%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When discovering Figshare subject taxonomy category IDs and hierarchy paths.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "figshare/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('figshare/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("figshare/list-categories", {});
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
	result, err := c.Run(ctx, "figshare/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/figshare/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of categories to return (default 50).  |
| `query` | string |  | Optional substring filter on category title (e.g. 'biotechnology').  |

## Details

This API returns Figshare's scientific taxonomy categories, including category IDs, hierarchy paths, and selection availability. It takes optional parameters to limit the result count or filter category titles by a text substring.

### Use cases

- Discover category IDs to filter article searches in figshare/search-articles.
- Build a hierarchical taxonomy tree or navigation menu for academic datasets.
- Check whether a category node is selectable or serves only as an organizational parent.
- Map internal subject classifications to Figshare's standardized taxonomy terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/figshare/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of categories to return (default 50). |
| `query` | string | No | Optional substring filter on category title (e.g. 'biotechnology'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "id": 23815,
      "is_selectable": false,
      "parent_id": 23812,
      "path": "/23812/23815",
      "title": "Agricultural biotechnology"
    }
  ],
  "total_matched": 2180
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[]` | List of taxonomy categories matching the request parameters. |
| `categories[].id` | Unique integer identifier for the category. |
| `categories[].is_selectable` | Boolean indicating whether the category can be directly assigned to an article. |
| `categories[].parent_id` | Integer identifier of the immediate parent category in the hierarchy. |
| `categories[].path` | Hierarchical path of ancestor category IDs formatted as slash-separated integers. |
| `categories[].title` | Name of the taxonomy category. |
| `total_matched` | Total number of categories matching the query criteria. |

### Notes

- The limit parameter defines the maximum number of results returned in a single request, defaulting to 50.
- The query parameter performs a case-insensitive substring match against category titles.
- Category IDs obtained from this endpoint can be used to filter results in [figshare/search-articles](search-articles.md) and [figshare/list-articles](list-articles.md).
- Data comes from Figshare (figshare.com) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/figshare/list-categories.json`](../../../catalog/models/figshare/list-categories.json) · Store page: https://www.sandbase.ai/model/figshare/list-categories
