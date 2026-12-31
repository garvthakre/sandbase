# xAI Documentation Directory API: pricing, parameters and code examples

`x-ai/list-pages` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse what the docs cover, list every Grok Bot or Grok Build page, or find the model-capabilities guides, before reading one with get_page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/list-pages", {});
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
	result, err := c.Run(ctx, "x-ai/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text to match.  |
| `url` | string |  | A docs.grok.com (or legacy docs.x.ai) URL whose path is used as the prefix; https://docs.grok.com/llms.txt means no prefix.  |
| `prefix` | string |  | Docs path prefix, e.g. `developers/model-capabilities`.  |
| `section` | string |  | Section name from llms.txt, case-insensitive, e.g. `Grok Bot`.  |

## Details

Returns an indexed list of documentation pages from docs.grok.com grouped by section. It supports optional filters by section name, URL or path prefix, and text query.

### Use cases

- Discover available guide pages under a specific path prefix like developers/model-capabilities.
- List all pages in a documentation category such as Grok Bot or Grok Build.
- Locate the exact URL and path for a topic before fetching its content with get_page.
- Retrieve the total page counts for all documentation sections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | No | Docs path prefix, e.g. `developers/model-capabilities`. |
| `q` | string | No | Case-insensitive text to match. |
| `section` | string | No | Section name from llms.txt, case-insensitive, e.g. `Grok Bot`. |
| `url` | string | No | A docs.grok.com (or legacy docs.x.ai) URL whose path is used as the prefix; https://docs.grok.com/llms.txt means no prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 622,
  "observed_at_ms": 1798475072217,
  "pages": [
    {
      "breadcrumb": [
        "Get started"
      ],
      "description": null,
      "path": "overview",
      "section": "API — Guides",
      "title": "Overview",
      "url": "https://docs.grok.com/overview"
    }
  ],
  "query": {
    "prefix": null,
    "q": null,
    "section": null
  },
  "sections": [
    {
      "name": "API — Guides",
      "pages": 101
    }
  ],
  "source_url": "https://docs.grok.com/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of pages returned matching the query parameters. |
| `observed_at_ms` | Timestamp when the documentation index was recorded, in Unix milliseconds. |
| `pages[].title` | Title of the documentation page. |
| `pages[].path` | Relative path of the page on docs.grok.com. |
| `pages[].url` | Canonical absolute URL of the documentation page. |
| `pages[].section` | Name of the documentation section the page belongs to. |
| `pages[].breadcrumb[]` | Ordered list of hierarchical navigation labels leading to the page. |
| `sections[].name` | Name of a documentation section. |
| `sections[].pages` | Total count of documentation pages contained in the section. |
| `source_url` | URL of the underlying index file, typically https://docs.grok.com/llms.txt. |

### Notes

- Text search via `q` and section filtering via `section` are case-insensitive.
- Passing a `url` parameter extracts the path component to use as the prefix; passing https://docs.grok.com/llms.txt acts as no prefix.
- Use the returned `path` or `url` values with [x-ai/get-page](get-page.md) to retrieve full markdown content.
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/list-pages.json`](../../../catalog/models/x-ai/list-pages.json) · Store page: https://www.sandbase.ai/model/x-ai/list-pages
