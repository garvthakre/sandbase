# Model Context Protocol Docs Page Index API: pricing, parameters and code examples

`modelcontextprotocol/list-docs` · data API · Model Context Protocol Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/model-context-protocol-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modelcontextprotocol%2Flist-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing the full MCP documentation index or filtering pages by section (docs, specification, seps, community, registry, extensions) or keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Flist-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modelcontextprotocol%2Flist-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modelcontextprotocol/list-docs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modelcontextprotocol/list-docs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modelcontextprotocol/list-docs", {});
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
	result, err := c.Run(ctx, "modelcontextprotocol/list-docs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modelcontextprotocol/list-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum pages to return (default 25, max 200).  |
| `query` | string |  | Optional case-insensitive keyword filter on title, path, or description.  |
| `section` | string |  | Optional top-level section filter.  |

## Details

This API lists and filters Model Context Protocol (MCP) documentation, specification, SEP, registry, and community pages. It accepts optional parameters to filter results by section, search by keyword across titles and paths, and adjust the result limit. Responses include individual page metadata along with total and returned counts.

### Use cases

- Listing all indexed documentation pages within a specific section such as docs or specification.
- Finding relevant MCP pages by filtering titles and paths against a specific keyword.
- Mapping relative documentation paths to full URLs for automated documentation crawlers.
- Gathering documentation paths to fetch full page content via [modelcontextprotocol/get-doc](get-doc.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modelcontextprotocol/list-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum pages to return (default 25, max 200). |
| `query` | string | No | Optional case-insensitive keyword filter on title, path, or description. |
| `section` | string | No | Optional top-level section filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": null,
      "path": "/docs/2026-07-28/getting-started/intro.md",
      "section": "docs",
      "title": "What is the Model Context Protocol (MCP)?",
      "url": "https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md"
    }
  ],
  "returned": 25,
  "total": 367,
  "url": "https://modelcontextprotocol.io/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation pages matching the filter criteria. |
| `items[].description` | Brief summary of the page, or null if no summary is available. |
| `items[].path` | Relative path to the markdown file on the documentation site. |
| `items[].section` | Top-level section name, such as docs, specification, seps, community, registry, or extensions. |
| `items[].title` | Document title as extracted from page metadata or header. |
| `items[].url` | Absolute HTTPS URL pointing directly to the markdown file. |
| `returned` | Number of documentation items included in this response. |
| `total` | Total number of documentation items matching the query in the index. |
| `url` | URL of the underlying index file from which the list was generated. |

### Notes

- The limit parameter defaults to 25 and accepts a maximum value of 200.
- The query parameter performs a case-insensitive search across the title, path, and description fields.
- Accepted section values include docs, specification, seps, community, registry, and extensions.
- To retrieve the full markdown text for any item, pass its path to [modelcontextprotocol/get-doc](get-doc.md).
- Data comes from Model Context Protocol Docs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modelcontextprotocol/list-docs.json`](../../../catalog/models/modelcontextprotocol/list-docs.json) · Store page: https://www.sandbase.ai/model/modelcontextprotocol/list-docs
