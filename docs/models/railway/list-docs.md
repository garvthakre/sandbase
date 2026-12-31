# Railway Documentation Topics API: pricing, parameters and code examples

`railway/list-docs` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Flist-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find which Railway docs page covers a topic (cron jobs, volumes, private networking, config as code, the CLI, the public API) before reading it with get_doc_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Flist-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/list-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/list-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/list-docs", {});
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
	result, err := c.Run(ctx, "railway/list-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/list-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Text to match in the page title, path or description, e.g. `cron`.  |
| `limit` | number |  | Maximum records, 1-500. Defaults to 100.  |
| `offset` | number |  | Records to skip; pass the previous call's continuation. Defaults to 0.  |
| `section` | string |  | Section or subsection name from `sections`, e.g. `Networking`, case-insensitive.  |

## Details

This API returns an index of Railway documentation pages, including page titles, URLs, direct Markdown links, descriptions, and section metadata. It accepts optional search queries and section filters, with support for offset-based pagination.

### Use cases

- Find documentation pages covering specific infrastructure topics like cron jobs, volumes, or private networking.
- Discover the exact page path needed to fetch full document contents using related reader endpoints.
- Retrieve direct Markdown URLs to ingest raw platform documentation into internal knowledge bases or LLM workflows.
- List available documentation sections and subsections to browse content by category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/list-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum records, 1-500. Defaults to 100. |
| `offset` | number | No | Records to skip; pass the previous call's continuation. Defaults to 0. |
| `q` | string | No | Text to match in the page title, path or description, e.g. `cron`. |
| `section` | string | No | Section or subsection name from `sections`, e.g. `Networking`, case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "observed_at_ms": 1798475320774,
  "offset": 0,
  "pages": [
    {
      "description": "Get started with Railway in minutes! This Quick Start tutorial walks you through deploying your first app via GitHub, the CLI, a Docker image, or a template.",
      "markdown_url": "https://docs.railway.com/quick-start.md",
      "path": "quick-start",
      "section": null,
      "subsection": null,
      "title": "Quick start",
      "url": "https://docs.railway.com/quick-start"
    }
  ],
  "sections": [
    "Platform"
  ],
  "source_url": "https://docs.railway.com/llms.txt",
  "total": 309
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of documentation pages returned in the current response. |
| `offset` | The record offset where this page of results starts. |
| `total` | The total number of documentation pages available across all pages. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the index snapshot was observed. |
| `pages[].title` | The human-readable title of the documentation page. |
| `pages[].path` | The relative path identifier for the documentation page. |
| `pages[].url` | The canonical web URL for viewing the documentation page in a browser. |
| `pages[].markdown_url` | The direct URL to the raw Markdown version of the documentation page. |
| `pages[].description` | A brief summary of the topic and content covered on the page. |
| `sections[]` | A list of valid top-level documentation sections available for filtering. |

### Notes

- Pagination is controlled using `limit` (between 1 and 500, default 100) and `offset` (default 0).
- The `q` filter performs a case-insensitive match across the title, path, and description fields.
- Pass a returned `path` to [railway/get-doc-page](get-doc-page.md) to retrieve the complete contents of that document.
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/list-docs.json`](../../../catalog/models/railway/list-docs.json) · Store page: https://www.sandbase.ai/model/railway/list-docs
