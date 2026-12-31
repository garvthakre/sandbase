# RunPod Documentation Search API: pricing, parameters and code examples

`runpod/search-docs` · data API · RunPod · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/runpod.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=runpod%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding RunPod documentation URLs for Pods, Serverless, CLI, API reference, or billing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "runpod/search-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('runpod/search-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("runpod/search-docs", {});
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
	result, err := c.Run(ctx, "runpod/search-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/runpod/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum matching pages to return (default 20).  |
| `query` | string |  | Optional substring filter over documentation paths.  |
| `section` | string |  | Optional top-level docs section (e.g. 'pods', 'serverless', 'sdks').  |

## Details

This API returns RunPod documentation pages, URLs, and section metadata indexed from the official documentation sitemap. It accepts optional filter parameters including a path substring query, a top-level section name, and a result limit.

### Use cases

- Find documentation URLs for deploying and managing RunPod Serverless endpoints.
- Look up configuration and setup guides for RunPod GPU Pods and storage volumes.
- Search account documentation for billing settings, invoicing, and tax ID guidelines.
- Locate specific page paths before fetching full page content using runpod/get-doc.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/runpod/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum matching pages to return (default 20). |
| `query` | string | No | Optional substring filter over documentation paths. |
| `section` | string | No | Optional top-level docs section (e.g. 'pods', 'serverless', 'sdks'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "path": "accounts-billing/add-tax-id",
      "section": "accounts-billing",
      "title_hint": "add tax id",
      "url": "https://docs.runpod.io/accounts-billing/add-tax-id"
    }
  ],
  "returned": 20,
  "total_matches": 409,
  "url": "https://docs.runpod.io/sitemap.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of documentation page records matching the query and filter parameters. |
| `items[].path` | Relative documentation path without the domain prefix. |
| `items[].section` | Top-level documentation category or section name. |
| `items[].title_hint` | Human-readable topic title derived from the path slug. |
| `items[].url` | Full canonical HTTPS URL to the documentation page. |
| `returned` | Total number of documentation items included in this response. |
| `total_matches` | Total number of pages in the sitemap that match the query criteria. |
| `url` | Source URL of the sitemap used to index documentation pages. |

### Notes

- The default response limit is 20 items if the 'limit' parameter is omitted.
- The 'query' parameter filters paths using a substring match against the full page path.
- The 'section' parameter isolates pages under specific top-level sections such as 'pods', 'serverless', or 'accounts-billing'.
- Once you have a documentation path or URL, use [runpod/get-doc](get-doc.md) to retrieve the page content.
- Data comes from RunPod and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/runpod/search-docs.json`](../../../catalog/models/runpod/search-docs.json) · Store page: https://www.sandbase.ai/model/runpod/search-docs
