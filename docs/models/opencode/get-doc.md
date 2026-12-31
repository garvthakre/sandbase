# OpenCode Docs & Config Schema Guide Content API: pricing, parameters and code examples

`opencode/get-doc` · data API · OpenCode Docs & Config Schema · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opencode-docs-config-schema.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opencode%2Fget-doc#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading a specific OpenCode guide such as config, agents, models, skills, mcp-servers, or permissions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Fget-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opencode%2Fget-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opencode/get-doc", "slug": "config"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opencode/get-doc', {'slug': 'config'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opencode/get-doc", {
  "slug": "config"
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
	result, err := c.Run(ctx, "opencode/get-doc", sandbase.Params{
		"slug": "config",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opencode/get-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Doc slug (e.g. 'config', 'agents', 'mcp-servers', 'index') or full https://opencode.ai/docs/... URL.  |

## Details

This API returns the full content of an OpenCode documentation page formatted as Markdown along with page metadata and section titles. It requires a single parameter, accepting either a document slug or a full documentation URL.

### Use cases

- Ingesting OpenCode feature guides into a developer assistant or RAG indexing pipeline.
- Displaying up-to-date configuration instructions directly inside an editor plugin or IDE.
- Extracting document headings to build dynamic tables of contents and sidebar navigation.
- Fetching specific reference materials for configuring agents, skills, and MCP servers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opencode/get-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "config"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Doc slug (e.g. 'config', 'agents', 'mcp-servers', 'index') or full https://opencode.ai/docs/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "headings": [
    "Format"
  ],
  "markdown": "# Config\n\nCreate `opencode.jsonc` in your project to configure OpenCode. Add the schema for editor validation, then set only the options you need.\n\n```jsonc ...",
  "markdown_url": "https://opencode.ai/docs/config.md",
  "slug": "config",
  "title": "Config",
  "url": "https://opencode.ai/docs/config/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main human-readable title of the documentation page. |
| `slug` | The URL slug identifying the documentation page. |
| `markdown` | The complete page content formatted as raw Markdown text. |
| `headings[]` | A list of section header titles found within the document. |
| `url` | The canonical web URL of the rendered documentation page. |
| `markdown_url` | The direct URL pointing to the raw Markdown source file. |

### Notes

- The slug parameter accepts either a short path identifier like 'config' or a full URL matching 'https://opencode.ai/docs/...'.
- To find all valid page identifiers, call [opencode/list-docs](list-docs.md).
- To inspect programmatic validation rules for configuration files rather than explanatory text, use [opencode/get-config-schema](get-config-schema.md).
- Data comes from OpenCode Docs & Config Schema and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opencode/get-doc.json`](../../../catalog/models/opencode/get-doc.json) · Store page: https://www.sandbase.ai/model/opencode/get-doc
