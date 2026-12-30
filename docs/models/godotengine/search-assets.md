# Godot Engine Search Assets API: pricing, parameters and code examples

`godotengine/search-assets` · data API · Godot Engine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/godot-engine.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=godotengine%2Fsearch-assets#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find community and official Godot plugins, shaders, scripts, and tools.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fsearch-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Fsearch-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "godotengine/search-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('godotengine/search-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("godotengine/search-assets", {});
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
	result, err := c.Run(ctx, "godotengine/search-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/godotengine/search-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `sort` | string |  | Optional sort order ('updated', 'name', 'cost', 'rating').  |
| `filter` | string |  | Search keyword (e.g. 'dialogue', 'shader').  |
| `support` | string |  | Optional support level ('official', 'community', 'testing').  |
| `category` | string |  | Optional numeric category ID (1=2D Tools, 2=3D Tools, 3=Shaders, 4=Materials, 5=Tools, 6=Scripts, 7=Misc).  |
| `max_results` | number |  | Max results.  |
| `godot_version` | string |  | Godot version compatibility (default '4.3').  |

## Details

This API searches the official Godot Asset Library for community and official add-ons, tools, scripts, and shaders. It accepts search filters including keyword queries, engine versions, category IDs, and support levels, returning a paginated list of matching asset metadata.

### Use cases

- Find plugins and tools compatible with a specific version of the Godot engine.
- Search for user interface or 2D utility addons by keyword.
- Filter for officially supported or testing-level assets across different categories.
- Browse the latest updated shaders and materials for game projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/godotengine/search-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional numeric category ID (1=2D Tools, 2=3D Tools, 3=Shaders, 4=Materials, 5=Tools, 6=Scripts, 7=Misc). |
| `filter` | string | No | Search keyword (e.g. 'dialogue', 'shader'). |
| `godot_version` | string | No | Godot version compatibility (default '4.3'). |
| `max_results` | number | No | Max results. |
| `page` | number | No | Page. |
| `sort` | string | No | Optional sort order ('updated', 'name', 'cost', 'rating'). |
| `support` | string | No | Optional support level ('official', 'community', 'testing'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "asset_id": "4627",
      "author": "hyodotdev",
      "category": "Misc",
      "godot_version": "4.3",
      "icon_url": "https://www.openiap.dev/godot-iap.webp",
      "license": "MIT",
      "modify_date": "2026-12-27 19:51:53",
      "support_level": "community",
      "title": "Godot IAP - Cross-Platform In-App Purchases",
      "version_string": "4.7.3"
    }
  ],
  "page": 0,
  "page_length": 20,
  "pages": 116,
  "total_items": 2320
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].asset_id` | Unique string identifier for the asset in the library. |
| `items[].title` | The display name of the asset. |
| `items[].author` | The username or organization name of the asset's creator. |
| `items[].category` | The category classification of the asset, such as 'Misc', '2D Tools', or '3D Tools'. |
| `items[].godot_version` | The Godot engine version that the asset is designed for. |
| `items[].license` | The software license under which the asset is released, such as 'MIT'. |
| `items[].modify_date` | Timestamp of the last modification in YYYY-MM-DD HH:MM:SS format. |
| `items[].support_level` | The support status tier, such as 'community', 'official', or 'testing'. |
| `page` | The current zero-indexed page number returned in the response. |
| `total_items` | Total count of assets matching the query parameters across all pages. |

### Notes

- Pagination is zero-indexed, with the initial page represented by 0 and total page count given by 'pages'.
- Category filtering uses numeric IDs (1 for 2D Tools, 2 for 3D Tools, 3 for Shaders, 4 for Materials, 5 for Tools, 6 for Scripts, and 7 for Misc).
- To retrieve full details and download information for a specific result, pass 'asset_id' to [godotengine/get-asset](get-asset.md).
- Data comes from Godot Engine and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/godotengine/search-assets.json`](../../../catalog/models/godotengine/search-assets.json) · Store page: https://www.sandbase.ai/model/godotengine/search-assets
