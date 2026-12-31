# Iconify Icon SVG Data API: pricing, parameters and code examples

`iconify-design/get-icons` · data API · Iconify · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/iconify.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=iconify-design%2Fget-icons#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving exact SVG markup and dimensions for specific icons once you know their collection prefix and icon names.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fget-icons#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=iconify-design%2Fget-icons#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "iconify-design/get-icons", "icons": ["a-arrow-down", "a-arrow-up"], "prefix": "lucide"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('iconify-design/get-icons', {'icons': ['a-arrow-down', 'a-arrow-up'], 'prefix': 'lucide'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("iconify-design/get-icons", {
  "icons": [
    "a-arrow-down",
    "a-arrow-up"
  ],
  "prefix": "lucide"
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
	result, err := c.Run(ctx, "iconify-design/get-icons", sandbase.Params{
		"icons": []any{"a-arrow-down", "a-arrow-up"},
		"prefix": "lucide",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/iconify-design/get-icons` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `icons` | array | yes | List of 1 to 50 icon names within the collection (e.g. ["house", "arrow-right"]).  |
| `prefix` | string | yes | Collection prefix (e.g. lucide, mdi, tabler).  |

## Details

This endpoint returns SVG vector paths, full SVG markup, and pixel dimensions for one or more icons within an Iconify collection. Requests require a collection prefix such as 'lucide' and an array of icon names. It also reports any requested icon names that could not be found.

### Use cases

- Embedding raw inline SVG markup directly into server-rendered web templates or frontend components.
- Fetching vector path data dynamically for canvas renderers or custom graphic generation pipelines.
- Generating direct image URLs for icons to use inside standard HTML img tags or CSS backgrounds.
- Validating and retrieving multiple icons at once after discovering names via search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/iconify-design/get-icons" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"icons": ["a-arrow-down", "a-arrow-up"], "prefix": "lucide"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `icons` | array<string> | Yes | List of 1 to 50 icon names within the collection (e.g. ["house", "arrow-right"]). |
| `prefix` | string | Yes | Collection prefix (e.g. lucide, mdi, tabler). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "default_height": 24,
  "default_width": 24,
  "icons": [
    {
      "body": "<path fill=\"none\" stroke=\"currentColor\" stroke-linecap=\"round\" stroke-linejoin=\"round\" stroke-width=\"2\" d=\"m14 12l4 4l4-4m-4 4V7M2 16l4.039-9.69a.5.5 0 0 1 ....",
      "height": 24,
      "name": "a-arrow-down",
      "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"24\" height=\"24\" viewBox=\"0 0 24 24\"><path fill=\"none\" stroke=\"currentColor\" stroke-linecap=\"round\" stroke-line...",
      "svg_url": "https://api.iconify.design/lucide/a-arrow-down.svg",
      "width": 24
    }
  ],
  "not_found": [],
  "prefix": "lucide",
  "source_url": "https://api.iconify.design/lucide.json?icons=a-arrow-down%2Ca-arrow-up"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `default_height` | The standard height for icons in the collection, in pixels. |
| `default_width` | The standard width for icons in the collection, in pixels. |
| `icons[].name` | The identifier of the icon within the collection. |
| `icons[].body` | The inner XML/path markup of the icon, excluding the outer <svg> wrapper tag. |
| `icons[].svg` | The complete, reconstructed <svg> element including attributes, dimensions, and viewBox. |
| `icons[].svg_url` | Direct HTTP URL to fetch the standalone SVG asset. |
| `icons[].width` | Rendered width of the specific icon, in pixels. |
| `icons[].height` | Rendered height of the specific icon, in pixels. |
| `not_found` | An array of requested icon names that do not exist in the collection. |
| `prefix` | The collection identifier prefix associated with the icons. |

### Notes

- The icons array accepts between 1 and 50 icon names per request.
- Unrecognized icon names are returned in the not_found array instead of triggering an HTTP error.
- To find valid prefixes and icon names, use [iconify-design/search-icons](search-icons.md) or [iconify-design/get-collection](get-collection.md).
- Data comes from Iconify and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/iconify-design/get-icons.json`](../../../catalog/models/iconify-design/get-icons.json) · Store page: https://www.sandbase.ai/model/iconify-design/get-icons
