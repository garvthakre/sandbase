# Muse Page Content API: pricing, parameters and code examples

`muse/get-page` · data API · Muse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/muse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=muse%2Fget-page#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading a specific Muse blog post or product/business/security page by relative path or muse.ai URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=muse%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=muse%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "muse/get-page", "path": "business"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('muse/get-page', {'path': 'business'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("muse/get-page", {
  "path": "business"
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
	result, err := c.Run(ctx, "muse/get-page", sandbase.Params{
		"path": "business",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/muse/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full muse.ai URL (e.g. 'https://muse.ai/blog/poppy-personal-agent-protocol').  |
| `path` | string |  | Relative muse.ai path (e.g. 'blog/poppy-personal-agent-protocol', 'business', 'security-and-privacy').  |

## Details

This API fetches and extracts structured content from any public page or blog post on muse.ai. It accepts either a relative site path or a full muse.ai URL and returns the page title, meta description, section headings, and plain body text.

### Use cases

- Ingesting muse.ai blog posts into an internal knowledge base or search index.
- Extracting product and feature copy from business and landing pages.
- Monitoring policy changes on security and privacy pages over time.
- Reading full article text for pages discovered via site indexing endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/muse/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "business"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Relative muse.ai path (e.g. 'blog/poppy-personal-agent-protocol', 'business', 'security-and-privacy'). |
| `url` | string | No | Full muse.ai URL (e.g. 'https://muse.ai/blog/poppy-personal-agent-protocol'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Muse for Small Business is Meta's new personal AI agent that lets anyone start a business in minutes and grow it from day one, for free.",
  "headings": [
    "Log in or create an account"
  ],
  "path": "business",
  "text": "Opens in a new tab Muse for Small Business: Build Your Company with AI from MetaMuse, an AI agentthat gets it done for youthat drafts customer repliesthat la...",
  "title": "Muse for Small Business: Build Your Company with AI from Meta",
  "url": "https://muse.ai/business"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The HTML title or main headline of the page as a string. |
| `description` | The page meta description summarizing its contents. |
| `headings[]` | A list of section heading strings extracted from the page. |
| `text` | The extracted plain text content of the page body with HTML markup removed. |
| `path` | The relative URL path of the fetched page without the domain. |
| `url` | The complete HTTPS URL of the fetched page. |

### Notes

- Requests accept either a relative path via the `path` parameter (such as `business`) or a complete address via `url`.
- To retrieve valid paths and URLs to query, use [muse/list-pages](list-pages.md) or [muse/list-blog-posts](list-blog-posts.md).
- Only public pages on the muse.ai domain can be retrieved.
- Data comes from Muse and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/muse/get-page.json`](../../../catalog/models/muse/get-page.json) · Store page: https://www.sandbase.ai/model/muse/get-page
