# Godot Engine Asset Details API: pricing, parameters and code examples

`godotengine/get-asset` · data API · Godot Engine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/godot-engine.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=godotengine%2Fget-asset#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

To inspect a specific Godot Asset Library addon or tool by ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "godotengine/get-asset", "asset_id": "431"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('godotengine/get-asset', {'asset_id': '431'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("godotengine/get-asset", {
  "asset_id": "431"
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
	result, err := c.Run(ctx, "godotengine/get-asset", sandbase.Params{
		"asset_id": "431",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/godotengine/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `asset_id` | string | yes | Numeric Godot Asset Library ID (e.g. '431').  |

## Details

This API retrieves detailed metadata for a single item from the Godot Asset Library. It requires a numeric asset identifier (`asset_id`) as input. The returned data includes the item's description, supported engine version, author, licensing, repository links, and archive download URLs.

### Use cases

- Download plugin archives directly during automated Godot project setup.
- Display addon metadata, licensing, and icon images inside a custom asset management interface.
- Verify target Godot engine compatibility for community-created tools before installation.
- Retrieve source repository and issue tracker URLs for automated addon monitoring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/godotengine/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asset_id": "431"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_id` | string | Yes | Numeric Godot Asset Library ID (e.g. '431'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset_id": "431",
  "author": "binogure",
  "browse_url": "https://github.com/binogure-studio/chart-gd",
  "category": "2D Tools",
  "description": "This tool adds a GDCharts Control node. It allows you to create fancy line charts and pie charts.",
  "download_url": "https://github.com/binogure-studio/chart-gd/archive/480d88815845f62450b74762a6fe77487e8be70a.zip",
  "godot_version": "2.1",
  "icon_url": "https://github.com/binogure-studio/chart-gd/raw/master/addons/GDCharts/icon.png",
  "issues_url": "https://github.com/binogure-studio/chart-gd/issues",
  "license": "MIT",
  "modify_date": "2021-08-17 15:07:10",
  "support_level": "community",
  "title": "chart-gd",
  "version_string": "1.0.0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asset_id` | Unique numeric identifier of the asset represented as a string. |
| `title` | Display name of the asset. |
| `author` | Username of the creator who published the asset. |
| `category` | Asset category classification, such as '2D Tools'. |
| `godot_version` | Target Godot Engine version supported by this release. |
| `download_url` | Direct URL to download the asset archive as a ZIP file. |
| `browse_url` | URL to view the asset's source repository or home page. |
| `license` | Software license type under which the asset is distributed, such as 'MIT'. |
| `modify_date` | Date and time the asset entry was last modified, formatted as YYYY-MM-DD HH:MM:SS. |

### Notes

- The `asset_id` must be provided as a string containing a numeric ID.
- To find asset IDs by keyword, category, or engine version, use [godotengine/search-assets](search-assets.md).
- Dates are returned as plain strings formatted as `YYYY-MM-DD HH:MM:SS`.
- Data comes from Godot Engine and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/godotengine/get-asset.json`](../../../catalog/models/godotengine/get-asset.json) · Store page: https://www.sandbase.ai/model/godotengine/get-asset
