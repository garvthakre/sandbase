# Black Forest Labs Model Catalog API: pricing, parameters and code examples

`bfl/list-models` · data API · Black Forest Labs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/black-forest-labs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bfl%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering available FLUX model pages, research publications, or announcements on bfl.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bfl%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bfl/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bfl/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bfl/list-models", {});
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
	result, err := c.Run(ctx, "bfl/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bfl/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of items to return (default 25).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |
| `section` | string |  | Section to list (default 'models').  |

## Details

This API lists pages indexed in the Black Forest Labs sitemap, covering FLUX models, research publications, and blog announcements. All request parameters are optional, defaulting to the models section with up to 25 items returned. You can optionally specify a target section, apply a case-insensitive keyword filter, and adjust the result limit.

### Use cases

- Discover newly released FLUX model pages and their canonical URLs.
- Track publication dates and updates for Black Forest Labs research papers.
- Search for specific model family variants using keyword queries.
- Collect URL slugs to pass into downstream documentation extraction tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bfl/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of items to return (default 25). |
| `query` | string | No | Optional case-insensitive keyword filter. |
| `section` | string | No | Section to list (default 'models'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "lastmod": "2026-10-27T22:14:13.000Z",
      "section": "models",
      "slug": "flux-3-action",
      "title": "Flux 3 Action",
      "url": "https://bfl.ai/models/flux-3-action"
    }
  ],
  "query": null,
  "returned": 10,
  "section": "models",
  "total_matched": 10,
  "url": "https://bfl.ai/sitemap.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of indexed sitemap entries matching the section and filter criteria. |
| `items[].lastmod` | ISO 8601 timestamp of when the page was last modified. |
| `items[].section` | Site section that contains the item, such as models. |
| `items[].slug` | URL path segment identifying the page. |
| `items[].title` | Display title of the model, paper, or post. |
| `items[].url` | Full public URL to the page on bfl.ai. |
| `query` | Keyword filter applied to the request, or null if not provided. |
| `returned` | Total count of items included in this response. |
| `section` | The site section filtered by the request. |
| `total_matched` | Total number of items matching the query criteria across the entire section. |

### Notes

- The limit parameter controls the maximum number of items returned, defaulting to 25.
- The query parameter performs a case-insensitive substring match across items.
- To read or search content within documentation pages, use [bfl/search-docs](search-docs.md) or [bfl/get-doc](get-doc.md).
- Data comes from Black Forest Labs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bfl/list-models.json`](../../../catalog/models/bfl/list-models.json) · Store page: https://www.sandbase.ai/model/bfl/list-models
