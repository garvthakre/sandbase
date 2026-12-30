# OpenArt AI Art & Prompt Catalog Search Catalog API: pricing, parameters and code examples

`openart/search-catalog` · data API · OpenArt AI Art & Prompt Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openart-ai-art-prompt-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openart%2Fsearch-catalog#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding OpenArt blog posts, prompt guides, workflows, or feature pages by keyword and category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fsearch-catalog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openart%2Fsearch-catalog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openart/search-catalog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openart/search-catalog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openart/search-catalog", {});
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
	result, err := c.Run(ctx, "openart/search-catalog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openart/search-catalog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of results to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against URL slug and title.  |
| `category` | string |  | Catalog section to search (default 'blog').  |

## Details

This API searches OpenArt's catalog of prompt guides, tutorials, AI models, and workflow pages indexed from its sitemaps. It accepts an optional keyword query, a catalog section category, and a result limit. The response returns an array of matching entries with their titles, URLs, slugs, and last-modified timestamps.

### Use cases

- Find tutorials and prompt engineering guides related to specific tools or workflows.
- Retrieve article slugs to fetch full article contents using the openart/get-article endpoint.
- Discover OpenArt feature and workflow pages matching specific generative AI keywords.
- Monitor newly updated documentation and articles by inspecting last-modified dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openart/search-catalog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Catalog section to search (default 'blog'). |
| `limit` | number | No | Maximum number of results to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter matched against URL slug and title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "blog",
  "items": [
    {
      "lastmod": "2026-12-28T15:25:12Z",
      "section": "blog",
      "slug": "how-to-make-animated-cartoon-videos-with-claude",
      "title": "How To Make Animated Cartoon Videos With Claude",
      "url": "https://openart.ai/blog/how-to-make-animated-cartoon-videos-with-claude/"
    }
  ],
  "query": null,
  "returned": 20,
  "total_matched": 659
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The catalog section searched for the request, such as blog. |
| `items[]` | List of catalog entries matching the query and category. |
| `items[].lastmod` | The date and time the page was last updated, formatted as an ISO 8601 UTC string. |
| `items[].section` | The specific catalog section that the item belongs to. |
| `items[].slug` | The URL path slug identifying the resource. |
| `items[].title` | The page title of the catalog item. |
| `items[].url` | The complete web address of the catalog page. |
| `query` | The search term applied to the search, or null if no query was provided. |
| `returned` | The count of items included in the response. |
| `total_matched` | The total number of catalog items found across the entire catalog section. |

### Notes

- The query parameter performs a case-insensitive match against both the item title and URL slug.
- The category parameter defaults to blog, and the limit parameter defaults to 20.
- Article slugs returned in items[].slug can be retrieved in full using [openart/get-article](get-article.md).
- Data comes from OpenArt AI Art & Prompt Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openart/search-catalog.json`](../../../catalog/models/openart/search-catalog.json) · Store page: https://www.sandbase.ai/model/openart/search-catalog
