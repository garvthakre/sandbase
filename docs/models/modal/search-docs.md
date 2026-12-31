# Modal Documentation Search API: pricing, parameters and code examples

`modal/search-docs` · data API · Modal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/modal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modal%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Modal documentation pages on GPUs, sandboxes, volumes, web endpoints, CLI commands, and SDK reference.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modal/search-docs", "query": "gpu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modal/search-docs', {'query': 'gpu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modal/search-docs", {
  "query": "gpu"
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
	result, err := c.Run(ctx, "modal/search-docs", sandbase.Params{
		"query": "gpu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modal/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of matching pages to return (default 20, max 100).  |
| `query` | string | yes | Search keywords (e.g. 'gpu', 'sandbox', 'volume', 'web endpoint', 'cron').  |
| `section` | string |  | Optional documentation section filter.  |

## Details

This API searches Modal's official documentation index across guides, examples, and reference pages. It requires a text query and accepts optional filters for documentation section and result limits. It returns matching page titles, categories, web URLs, and direct links to the raw Markdown files.

### Use cases

- Find code examples demonstrating how to configure and run workloads on GPUs.
- Look up CLI commands and API reference documentation for sandboxes and network volumes.
- Locate guides for deploying web endpoints, background workers, and scheduled cron jobs.
- Retrieve the raw Markdown URLs of relevant documentation to feed into developer tooling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modal/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "gpu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of matching pages to return (default 20, max 100). |
| `query` | string | Yes | Search keywords (e.g. 'gpu', 'sandbox', 'volume', 'web endpoint', 'cron'). |
| `section` | string | No | Optional documentation section filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "group": "GPUs and other resources",
      "markdown_url": "https://modal.com/docs/guide/gpu.md",
      "path": "guide/gpu",
      "section": "guide",
      "title": "GPU acceleration",
      "url": "https://modal.com/docs/guide/gpu"
    }
  ],
  "query": "gpu",
  "section": null,
  "source_url": "https://modal.com/llms.txt",
  "total_matches": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation pages that match the search criteria. |
| `items[].title` | Display title of the documentation page. |
| `items[].path` | Relative path of the page within the documentation structure. |
| `items[].section` | Top-level documentation category, such as 'guide' or 'examples'. |
| `items[].group` | Sub-navigation grouping for the document, such as 'GPUs and other resources'. |
| `items[].url` | Complete web URL to view the formatted documentation page in a browser. |
| `items[].markdown_url` | Direct HTTPS URL to fetch the source Markdown file for the page. |
| `query` | The search keyword string applied to the query. |
| `total_matches` | Total count of pages matching the search query across the index. |

### Notes

- The `limit` parameter accepts an integer from 1 to 100, defaulting to 20 when omitted.
- You can narrow matches by setting the `section` parameter to values such as 'guide', 'examples', or 'reference'.
- Once you have a page path or markdown URL, fetch the full content using [modal/get-doc](get-doc.md).
- Data comes from Modal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modal/search-docs.json`](../../../catalog/models/modal/search-docs.json) · Store page: https://www.sandbase.ai/model/modal/search-docs
