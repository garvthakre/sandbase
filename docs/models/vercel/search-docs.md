# Vercel Documentation Search API: pricing, parameters and code examples

`vercel/search-docs` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the right Vercel docs page for a topic (functions, ISR, domains, AI Gateway, Sandbox, REST API endpoints), then read it with `get_page` using the returned `path`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/search-docs", {});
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
	result, err := c.Run(ctx, "vercel/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Keywords, e.g. `streaming functions` or `custom domain dns`.  |
| `group` | string |  | Docs product or reference section exactly as listed in `groups`, e.g. `Vercel Functions`, `AI SDK`, `REST API endpoints` (case-insensitive).  |
| `limit` | number |  | Results per call, 1 to 100. Defaults to 10.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |
| `page_type` | string |  | Sitemap page type: `How-to`, `Conceptual`, `Reference` or `Tutorial` (case-insensitive).  |

## Details

This API searches and lists Vercel documentation, SDK, and REST API reference pages indexed from Vercel's semantic sitemap. It accepts keyword queries, page type filters, and topic group filters to locate relevant documents. When called with an empty request, it returns pages ordered by the documentation hierarchy.

### Use cases

- Locate relevant documentation paths before retrieving full page content via get-page.
- Filter documentation by page type such as Conceptual, How-to, Reference, or Tutorial.
- Search for specific Vercel features and configurations using multi-word keyword queries.
- Browse documentation sections under specific product groups like Account Management or Vercel Functions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Docs product or reference section exactly as listed in `groups`, e.g. `Vercel Functions`, `AI SDK`, `REST API endpoints` (case-insensitive). |
| `limit` | number | No | Results per call, 1 to 100. Defaults to 10. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `page_type` | string | No | Sitemap page type: `How-to`, `Conceptual`, `Reference` or `Tutorial` (case-insensitive). |
| `q` | string | No | Keywords, e.g. `streaming functions` or `custom domain dns`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "groups": [
    "Account Management"
  ],
  "listed_count": 2828,
  "next_offset": 10,
  "observed_at_ms": 1798475373396,
  "query": {
    "group": null,
    "limit": 10,
    "offset": 0,
    "page_type": null,
    "q": null
  },
  "results": [
    {
      "depth": 0,
      "group": null,
      "last_updated": "2026-12-16",
      "markdown_url": "https://vercel.com/docs.md",
      "page_type": "Conceptual",
      "path": "docs",
      "prerequisites": [],
      "rank": 1,
      "score": null,
      "summary": "Find guides and reference documentation for building, deploying, and managing applications with Vercel, including the CLI, SDKs, and APIs.",
      "title": "Vercel Documentation",
      "topics": [],
      "url": "https://vercel.com/docs"
    }
  ],
  "source_url": "https://vercel.com/docs/sitemap.md",
  "total_count": 2828
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation pages returned in the current response batch. |
| `groups` | An array of available documentation group names that can be used to filter queries. |
| `next_offset` | The integer offset to supply in the subsequent request to fetch the next page of results, or null if no further pages exist. |
| `total_count` | The total number of documentation entries matching the applied query and filter criteria. |
| `source_url` | The URL of the source file used to construct the search index, such as the sitemap or llms.txt fallback. |
| `results[].path` | The relative documentation path, usable as an identifier when fetching the complete page. |
| `results[].page_type` | The classification of the documentation page, such as Conceptual, How-to, Reference, or Tutorial. |
| `results[].summary` | A brief overview describing the content covered on the documentation page. |
| `results[].markdown_url` | The direct URL pointing to the raw Markdown version of the documentation page. |
| `results[].last_updated` | The ISO 8601 date string (YYYY-MM-DD) indicating when the page was last modified, or null when using the fallback source. |

### Notes

- Keyword searches passed to `q` require every word to match across the title, path, topics, and summary.
- Pagination is handled via `offset` and `limit` (default 10, maximum 100); pass `next_offset` to retrieve subsequent pages.
- Retrieve the full markdown content of any found result by passing its `results[].path` to [vercel/get-page](get-page.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/search-docs.json`](../../../catalog/models/vercel/search-docs.json) · Store page: https://www.sandbase.ai/model/vercel/search-docs
