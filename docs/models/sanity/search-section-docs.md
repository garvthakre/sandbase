# Sanity Documentation Search Section Docs API: pricing, parameters and code examples

`sanity/search-section-docs` · data API · Sanity Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sanity-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanity%2Fsearch-section-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding specific Sanity documentation pages for GROQ queries, Content Lake datasets, HTTP API endpoints, CLI commands, or SDKs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Fsearch-section-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanity%2Fsearch-section-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanity/search-section-docs", "section": "content-lake"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanity/search-section-docs', {'section': 'content-lake'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanity/search-section-docs", {
  "section": "content-lake"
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
	result, err := c.Run(ctx, "sanity/search-section-docs", sandbase.Params{
		"section": "content-lake",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanity/search-section-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum doc entries to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, slug, or description (e.g. groq, mutations, cdn).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `section` | string | yes | Sanity docs section slug from list_doc_sections (e.g. content-lake, http-reference, cli-reference, blueprints, apis-and-sdks).  |

## Details

This API searches and paginates documentation pages within a specified Sanity documentation section index. It requires a `section` slug and supports an optional `query` string for keyword filtering against titles, slugs, and descriptions. The response includes page metadata such as titles, summaries, canonical URLs, and direct Markdown URLs.

### Use cases

- Find documentation pages detailing Content Lake technical limits and API versioning.
- Search HTTP API reference pages for specific endpoints or error codes.
- Retrieve direct Markdown URLs to fetch documentation content for LLM retrieval pipelines.
- Browse Sanity CLI command guides within the CLI reference section using pagination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanity/search-section-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "content-lake"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum doc entries to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, slug, or description (e.g. groq, mutations, cdn). |
| `section` | string | Yes | Sanity docs section slug from list_doc_sections (e.g. content-lake, http-reference, cli-reference, blueprints, apis-and-sdks). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "description": "Sanity's Content Lake stores your content as structured data, making it queryable, referenceable, and ready for delivery to any channel.",
      "md_url": "https://www.sanity.io/docs/content-lake.md",
      "section": "Content Lake (Datastore)",
      "slug": "content-lake",
      "title": "Store and query structured content",
      "url": "https://www.sanity.io/docs/content-lake"
    }
  ],
  "limit": 25,
  "offset": 0,
  "section": "content-lake",
  "source_url": "https://www.sanity.io/docs/llms/content-lake.txt",
  "total": 67
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of documentation pages matching the query in the specified section. |
| `item_count` | Number of documentation pages returned in the current response. |
| `items[].title` | Title of the documentation article. |
| `items[].description` | Brief summary of the article's contents. |
| `items[].slug` | Relative path slug identifying the page within Sanity documentation. |
| `items[].url` | Web URL pointing to the rendered documentation page. |
| `items[].md_url` | Direct URL to the raw Markdown source file for the documentation page. |
| `items[].section` | Human-readable name of the parent documentation section. |
| `source_url` | URL of the raw section index file processed for this request. |

### Notes

- Valid `section` slugs can be retrieved from [sanity/list-doc-sections](list-doc-sections.md).
- Pagination uses zero-based `offset` and a `limit` that defaults to 25 and caps at 100.
- The `query` parameter performs a case-insensitive substring match across article titles, slugs, and descriptions.
- Individual article contents can be accessed via `items[].md_url` or by passing the slug to [sanity/get-doc](get-doc.md).
- Data comes from Sanity Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanity/search-section-docs.json`](../../../catalog/models/sanity/search-section-docs.json) · Store page: https://www.sandbase.ai/model/sanity/search-section-docs
