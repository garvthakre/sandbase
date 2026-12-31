# shadcn/ui Component Source API: pricing, parameters and code examples

`shadcn/get-component` · data API · shadcn/ui · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shadcn-ui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shadcn%2Fget-component#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you need the actual source code, dependencies, and file paths for a specific shadcn/ui component.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fget-component#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shadcn%2Fget-component#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shadcn/get-component", "name": "button"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shadcn/get-component', {'name': 'button'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shadcn/get-component", {
  "name": "button"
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
	result, err := c.Run(ctx, "shadcn/get-component", sandbase.Params{
		"name": "button",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shadcn/get-component` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Component slug (e.g. 'button', 'dialog', 'accordion') or a ui.shadcn.com component docs/registry URL.  |
| `style` | string |  | Registry style variant.  |

## Details

This API retrieves the full shadcn/ui registry item for a specified component. It takes a component name or URL and an optional style variant, returning the TypeScript source files, package dependencies, and registry dependencies.

### Use cases

- Download component source code and file paths directly into a frontend project workspace.
- Identify required third-party npm packages before installing a component.
- Resolve and install nested internal registry dependencies needed by compound UI elements.
- Inspect raw component implementations across different style variants.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shadcn/get-component" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "button"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Component slug (e.g. 'button', 'dialog', 'accordion') or a ui.shadcn.com component docs/registry URL. |
| `style` | string | No | Registry style variant. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dependencies": [
    "cn"
  ],
  "files": [
    {
      "content": "import * as React from \"react\"\nimport { cva, type VariantProps } from \"class-variance-authority\"\nimport { cn } from \"cn\"\nimport { Slot } from \"radix-ui\"\n\ncon...",
      "path": "registry/new-york-v4/ui/button.tsx",
      "type": "registry:ui"
    }
  ],
  "name": "button",
  "registry_dependencies": [],
  "registry_url": "https://ui.shadcn.com/r/styles/new-york-v4/button.json",
  "style": "new-york-v4",
  "type": "registry:ui"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The unique identifier or slug of the requested component. |
| `type` | The registry item classification, such as 'registry:ui'. |
| `style` | The design style variant of the component, such as 'new-york-v4'. |
| `dependencies[]` | Names of npm packages required by this component. |
| `registry_url` | Direct URL pointing to the raw JSON definition of the registry item. |
| `files[].path` | Relative file system path where the source file belongs in a project. |
| `files[].content` | The full source code of the component file as a string. |
| `files[].type` | Registry categorization assigned to the individual file. |

### Notes

- The `name` parameter accepts standard component slugs like 'button' or complete component documentation URLs from ui.shadcn.com.
- When the optional `style` parameter is omitted, the response defaults to the standard registry style variant.
- To discover valid component names prior to fetching, use [shadcn/search-components](search-components.md).
- Data comes from shadcn/ui and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shadcn/get-component.json`](../../../catalog/models/shadcn/get-component.json) · Store page: https://www.sandbase.ai/model/shadcn/get-component
