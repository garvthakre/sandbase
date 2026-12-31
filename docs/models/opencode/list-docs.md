# OpenCode Docs & Config Schema Guide Index API: pricing, parameters and code examples

`opencode/list-docs` · data API · OpenCode Docs & Config Schema · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencode-docs-config-schema.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencode%2Flist-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering OpenCode V2 documentation guides, configuration references, SDK pages, and CLI docs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Flist-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Flist-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencode/list-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencode/list-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencode/list-docs", {});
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
	result, err := c.Run(ctx, "opencode/list-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencode/list-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum doc entries to return (default 100, max 200).  |
| `query` | string |  | Optional case-insensitive filter across title, slug, and section.  |
| `section` | string |  | Optional case-insensitive section filter (e.g. 'Configure', 'Docs').  |

## Details

This API returns a list of OpenCode documentation pages indexed from the official documentation index. It accepts optional filtering parameters to narrow down results by keyword query, documentation section, and result limit.

### Use cases

- Discovering available OpenCode V2 documentation pages, CLI guides, and configuration references.
- Filtering documentation articles by section such as 'Docs' or 'Configure'.
- Searching for specific topics or migration guides across page titles and slugs.
- Retrieving page slugs needed to fetch full documentation content via the [opencode/get-doc](get-doc.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencode/list-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum doc entries to return (default 100, max 200). |
| `query` | string | No | Optional case-insensitive filter across title, slug, and section. |
| `section` | string | No | Optional case-insensitive section filter (e.g. 'Configure', 'Docs'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "section": "Docs",
      "slug": "index",
      "title": "Intro",
      "url": "https://opencode.ai/docs/"
    }
  ],
  "source_url": "https://opencode.ai/docs/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of documentation entries matching the requested filter parameters. |
| `items[].section` | The documentation section or category the page belongs to, such as 'Docs'. |
| `items[].slug` | The unique path identifier for the documentation page. |
| `items[].title` | The display title of the documentation article. |
| `items[].url` | The full canonical URL for the documentation page on the web. |
| `source_url` | The full URL of the source index file used to populate the list. |

### Notes

- The limit parameter defaults to 100 and has a maximum allowed value of 200.
- The query and section parameters are evaluated as case-insensitive substring filters.
- Page slugs returned in items[].slug can be used with [opencode/get-doc](get-doc.md) to fetch full page contents.
- Data comes from OpenCode Docs & Config Schema and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencode/list-docs.json`](../../../catalog/models/opencode/list-docs.json) · Store page: https://www.sandbase.ai/model/opencode/list-docs
