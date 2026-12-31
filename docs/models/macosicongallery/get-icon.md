# macOS Icon Gallery Item Details API: pricing, parameters and code examples

`macosicongallery/get-icon` · data API · macOS Icon Gallery · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/macos-icon-gallery.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=macosicongallery%2Fget-icon#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details and credits for an icon found with list_icons or list_collection_icons, or a pasted macosicongallery.com/icons/ URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Fget-icon#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=macosicongallery%2Fget-icon#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "macosicongallery/get-icon", "id": "disk-master-2026-10-22"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('macosicongallery/get-icon', {'id': 'disk-master-2026-10-22'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("macosicongallery/get-icon", {
  "id": "disk-master-2026-10-22"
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
	result, err := c.Run(ctx, "macosicongallery/get-icon", sandbase.Params{
		"id": "disk-master-2026-10-22",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/macosicongallery/get-icon` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Gallery slug, such as xcode-2026-10-05 (from list_icons).  |
| `url` | string |  | An icon page URL, https://macosicongallery.com/icons/{id}/.  |

## Details

This API retrieves metadata, creator credits, and image URLs for a single icon from the macOS Icon Gallery. Requests require either an icon slug identifier or a full icon page URL. The response includes application details, designer and developer info, App Store links, and icon image assets.

### Use cases

- Fetch high-resolution icon artwork links (512px and 1024px) for a specific macOS application.
- Look up creator attribution and portfolio website URLs for a selected icon design.
- Retrieve metadata such as App Store category, release year, and App Store URL for an icon page.
- Inspect detailed properties for an icon item discovered via search or collection listing endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/macosicongallery/get-icon" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "disk-master-2026-10-22"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Gallery slug, such as xcode-2026-10-05 (from list_icons). |
| `url` | string | No | An icon page URL, https://macosicongallery.com/icons/{id}/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": null,
  "app_store_url": "https://apps.apple.com/app/id1542257445",
  "category": {
    "id": "6002",
    "name": "Utilities"
  },
  "color": null,
  "date": "2026-10-22",
  "designer": {
    "id": "hugo-santos",
    "name": "Hugo Santos",
    "website": "https://sites.google.com/view/guerreirodosantos/ícones"
  },
  "developer": {
    "id": "sascha-simon",
    "name": "Sascha Simon",
    "website": null
  },
  "id": "disk-master-2026-10-22",
  "image_2x_url": "https://cdn.jim-nielsen.com/.netlify/images?url=/icongallery/macos/disk-master-2026-10-22/1024.png&w=1024",
  "image_url": "https://cdn.jim-nielsen.com/.netlify/images?url=/icongallery/macos/disk-master-2026-10-22/1024.png&w=512",
  "name": "Disk Master",
  "observed_at_ms": 1798478101908,
  "url": "https://www.macosicongallery.com/icons/disk-master-2026-10-22/",
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique slug identifier of the icon entry in the gallery. |
| `name` | The display name of the macOS application. |
| `date` | The date the icon was added to the gallery, formatted as YYYY-MM-DD. |
| `year` | The calendar year associated with the icon entry. |
| `designer.name` | The full name of the designer credited with creating the icon. |
| `developer.name` | The full name of the developer or organization that published the app. |
| `category.name` | The primary App Store category assigned to the application. |
| `image_url` | Direct URL to the 512px version of the icon image. |
| `image_2x_url` | Direct URL to the 1024px version of the icon image, or null if unavailable. |
| `app_store_url` | Direct web link to the application's page on Apple's App Store. |

### Notes

- Provide either the icon slug via `id` or the full gallery web address via `url` to look up an icon.
- Icon slugs can be retrieved in bulk using [macosicongallery/list-icons](list-icons.md) or [macosicongallery/list-collection-icons](list-collection-icons.md).
- Fields such as `color`, `app_id`, and website links may return `null` if the data is not cataloged for that entry.
- Data comes from macOS Icon Gallery and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/macosicongallery/get-icon.json`](../../../catalog/models/macosicongallery/get-icon.json) · Store page: https://www.sandbase.ai/model/macosicongallery/get-icon
