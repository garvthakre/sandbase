# Higgsfield API Docs List Pages API: pricing, parameters and code examples

`docs-higgsfield/list-pages` · data API · Higgsfield API Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield-api-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=docs-higgsfield%2Flist-pages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what the Higgsfield API docs cover (getting started, request lifecycle, SDKs, organizations, API reference, help) and pick a page for get_page, instead of fetching llms.txt raw.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=docs-higgsfield%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "docs-higgsfield/list-pages", "group": "Getting started"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('docs-higgsfield/list-pages', {'group': 'Getting started'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("docs-higgsfield/list-pages", {
  "group": "Getting started"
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
	result, err := c.Run(ctx, "docs-higgsfield/list-pages", sandbase.Params{
		"group": "Getting started",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/docs-higgsfield/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text matched against title, path and description.  |
| `url` | string |  | The index URL, https://docs.higgsfield.ai/docs/llms.txt (the root /llms.txt is accepted and read from /docs/llms.txt). Pattern: ^https?://.  |
| `group` | string |  | Exact group heading, case-insensitive, e.g. Request lifecycle and media.  |

## Details

The Higgsfield API docs index (GET /docs/llms.txt) as structured rows: every linked page with title, path, group, description and URLs, the group names, and the index's model discovery and source priority guidance. The index lists the shared guides and reference pages; model pages come from list_models. Filter by group or text.

### When to use

To see what the Higgsfield API docs cover (getting started, request lifecycle, SDKs, organizations, API reference, help) and pick a page for get_page, instead of fetching llms.txt raw.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/docs-higgsfield/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"group": "Getting started"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Exact group heading, case-insensitive, e.g. Request lifecycle and media. |
| `q` | string | No | Case-insensitive text matched against title, path and description. |
| `url` | string | No | The index URL, https://docs.higgsfield.ai/docs/llms.txt (the root /llms.txt is accepted and read from /docs/llms.txt). Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "group": "Getting started",
  "groups": [
    "Image models"
  ],
  "guidance": [
    "Start at https://console.higgsfield.ai to discover models and open their model-specific API documentation."
  ],
  "observed_at_ms": 1798486950855,
  "pages": [
    {
      "description": "Platform overview.",
      "group": "Getting started",
      "markdown_url": "https://docs.higgsfield.ai/docs/index.md",
      "path": "index",
      "title": "Higgsfield API",
      "url": "https://docs.higgsfield.ai/docs"
    }
  ],
  "q": null,
  "source_url": "https://docs.higgsfield.ai/docs/llms.txt",
  "total": 36
}
```

### Notes

- Data comes from Higgsfield API Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/docs-higgsfield/list-pages.json`](../../../catalog/models/docs-higgsfield/list-pages.json) · Store page: https://www.sandbase.ai/model/docs-higgsfield/list-pages
