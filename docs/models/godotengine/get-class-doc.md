# Godot Engine Class Documentation API: pricing, parameters and code examples

`godotengine/get-class-doc` · data API · Godot Engine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/godot-engine.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=godotengine%2Fget-class-doc#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

To read API reference documentation for a Godot class such as Node, Node2D, CharacterBody2D, or RigidBody3D.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fget-class-doc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fget-class-doc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "godotengine/get-class-doc", "class_name": "Node"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('godotengine/get-class-doc', {'class_name': 'Node'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("godotengine/get-class-doc", {
  "class_name": "Node"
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
	result, err := c.Run(ctx, "godotengine/get-class-doc", sandbase.Params{
		"class_name": "Node",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/godotengine/get-class-doc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full docs.godotengine.org class URL.  |
| `version` | string |  | Docs version segment (default 'stable').  |
| `class_name` | string |  | Godot class name (e.g. 'Node', 'CharacterBody2D').  |

## Details

This API returns reference documentation for Godot Engine classes, including inheritance relationships, section headings, and documentation text. Requests require either a class name or a full documentation URL, with an optional version identifier that defaults to 'stable'.

### Use cases

- Checking inheritance chains and base classes for engine types such as Node2D or CharacterBody2D.
- Displaying contextual API reference documentation inside code editors and game development plugins.
- Extracting documentation section headings and summaries for developer tooling or offline reference mirrors.
- Auditing available properties and tutorial links across specific Godot documentation versions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/godotengine/get-class-doc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"class_name": "Node"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `class_name` | string | No | Godot class name (e.g. 'Node', 'CharacterBody2D'). |
| `url` | string | No | Full docs.godotengine.org class URL. |
| `version` | string | No | Docs version segment (default 'stable'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "class_name": "Node",
  "headings": [
    "Description"
  ],
  "inherits": "Object",
  "summary": "Inherits: Object Inherited By: AnimationMixer, AudioStreamPlayer, CanvasItem, CanvasLayer, EditorFileSystem, EditorPlugin, EditorResourcePreview, HTTPRequest...",
  "text": "Node  Inherits: Object Inherited By: AnimationMixer , AudioStreamPlayer , CanvasItem , CanvasLayer , EditorFileSystem , EditorPlugin , EditorResourcePreview...",
  "url": "https://docs.godotengine.org/en/stable/classes/class_node.html",
  "version": "stable"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `class_name` | The name of the Godot class. |
| `headings[]` | Section titles present in the class documentation, such as Description or Properties. |
| `inherits` | The name of the parent class that this class inherits from. |
| `summary` | A summary text snippet describing the class inheritance hierarchy and subclasses. |
| `text` | The full text content extracted from the class reference page. |
| `url` | The canonical URL to the class page on docs.godotengine.org. |
| `version` | The documentation release branch or version string, such as 'stable'. |

### Notes

- You can target a class by supplying `class_name` or a full documentation link in `url`.
- The `version` parameter defaults to 'stable' when not explicitly provided.
- To track engine versions compatible with this documentation, see [godotengine/list-releases](list-releases.md).
- Data comes from Godot Engine and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/godotengine/get-class-doc.json`](../../../catalog/models/godotengine/get-class-doc.json) · Store page: https://www.sandbase.ai/model/godotengine/get-class-doc
