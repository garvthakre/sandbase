# LM Studio List Cli Guides API: pricing, parameters and code examples

`lmstudio/list-cli-guides` · data API · LM Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lm-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lmstudio%2Flist-cli-guides#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering all `lms` CLI commands for serving models, downloading/loading GGUF/MLX models, streaming logs, and headless operation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Flist-cli-guides#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lmstudio%2Flist-cli-guides#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lmstudio/list-cli-guides"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lmstudio/list-cli-guides', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lmstudio/list-cli-guides", {});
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
	result, err := c.Run(ctx, "lmstudio/list-cli-guides", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lmstudio/list-cli-guides` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of CLI guides to return (default 50, max 100).  |
| `query` | string |  | Optional substring filter over CLI guide paths (e.g. 'serve', 'load', 'get', 'ls').  |

## Details

This API retrieves a list of LM Studio `lms` command-line documentation guides indexed from the official documentation sitemap. It accepts an optional substring filter to match specific command paths and an optional limit to constrain the number of returned guides.

### Use cases

- Look up available documentation paths for commands related to model serving and daemon management.
- Retrieve raw markdown URLs for CLI commands to feed directly into internal developer knowledge bases.
- Filter available CLI reference guides by specific subcommands like 'load', 'serve', or 'daemon'.
- Enumerate all current `lms` CLI guides to check for documentation coverage or updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lmstudio/list-cli-guides" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of CLI guides to return (default 50, max 100). |
| `query` | string | No | Optional substring filter over CLI guide paths (e.g. 'serve', 'load', 'get', 'ls'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "guides": [
    {
      "group": "overview",
      "markdown_url": "https://lmstudio.ai/docs/cli.md",
      "path": "cli",
      "title": "cli",
      "url": "https://lmstudio.ai/docs/cli"
    }
  ],
  "query": null,
  "source_url": "https://lmstudio.ai/docs/sitemap.xml",
  "total_guides": 26
}
```

### Response fields

| Field | Meaning |
|---|---|
| `guides` | An array containing documentation guide objects matching the search criteria. |
| `guides[].group` | The organizational category or command group the guide belongs to, such as 'overview' or 'daemon'. |
| `guides[].markdown_url` | The direct URL pointing to the raw Markdown source of the guide. |
| `guides[].path` | The relative URL path segment for the CLI guide. |
| `guides[].title` | The display title of the command or guide topic. |
| `guides[].url` | The full public web URL for reading the documentation guide. |
| `query` | The search substring applied to filter the guide paths, or null if no filter was provided. |
| `source_url` | The sitemap URL used as the upstream source for the documentation index. |
| `total_guides` | The total number of guides available that match the query before applying the limit. |

### Notes

- The `limit` parameter defaults to 50 and accepts a maximum value of 100.
- The `query` parameter performs a substring match against command guide paths.
- To retrieve the full content of a specific page or guide, use [lmstudio/get-doc](get-doc.md).
- Data comes from LM Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lmstudio/list-cli-guides.json`](../../../catalog/models/lmstudio/list-cli-guides.json) · Store page: https://www.sandbase.ai/model/lmstudio/list-cli-guides
