# Sketchfab Model Details API: pricing, parameters and code examples

`sketchfab/get-model` · data API · Sketchfab · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sketchfab.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sketchfab%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details and the credit line for a model found with search_models or pasted from sketchfab.com.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sketchfab%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sketchfab/get-model", "uid": "9aea3b516d3e4e169710049b32282670"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sketchfab/get-model', {'uid': '9aea3b516d3e4e169710049b32282670'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sketchfab/get-model", {
  "uid": "9aea3b516d3e4e169710049b32282670"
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
	result, err := c.Run(ctx, "sketchfab/get-model", sandbase.Params{
		"uid": "9aea3b516d3e4e169710049b32282670",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sketchfab/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `uid` | string |  | Model uid, e.g. 9aea3b516d3e4e169710049b32282670 (a model URL is accepted too).  |
| `url` | string |  | https://sketchfab.com/3d-models/{name}-{uid}; used when uid is absent.  |

## Details

This API retrieves metadata for a single Sketchfab 3D model, including author information, licensing requirements, geometry counts, available export formats, and ready-to-use attribution text. Requests require either the unique model identifier string or a full sketchfab.com model URL. It does not provide binary file download links, as asset archives require authenticated user sessions on Sketchfab.

### Use cases

- Displaying embedded 3D model previews alongside technical specifications like face and vertex counts.
- Generating compliant attribution strings and verifying Creative Commons usage requirements before embedding assets.
- Inspecting available archive formats, file sizes in bytes, and texture counts for downloadable models.
- Retrieving detailed model metadata after discovering items via the search endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sketchfab/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"uid": "9aea3b516d3e4e169710049b32282670"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `uid` | string | No | Model uid, e.g. 9aea3b516d3e4e169710049b32282670 (a model URL is accepted too). |
| `url` | string | No | https://sketchfab.com/3d-models/{name}-{uid}; used when uid is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "animation_count": 0,
  "attribution": "\"The Wizard's Chair\" (https://sketchfab.com/3d-models/the-wizards-chair-9aea3b516d3e4e169710049b32282670) by SilkevdSmissen (https://sketchfab.com/SilkevdSmi...",
  "author": {
    "display_name": "SilkevdSmissen",
    "profile_url": "https://sketchfab.com/SilkevdSmissen",
    "uid": "5a7cfd6e11d3497199e8bc4e66a0d7cb",
    "username": "SilkevdSmissen"
  },
  "categories": [
    "art-abstract"
  ],
  "comment_count": 15,
  "created_at": "2020-11-02T20:36:40.602687",
  "description": "This prop was made as an assignment for my Digital Sculpting course at DAE Howest. It will be part of a small diorama. I chose to create a wizard's living ro...",
  "download_count": 3907,
  "embed_url": "https://sketchfab.com/models/9aea3b516d3e4e169710049b32282670/embed",
  "face_count": 999786,
  "formats": [
    {
      "face_count": 999786,
      "format": "glb",
      "size_bytes": 34741352,
      "texture_count": 0,
      "texture_max_resolution": 0,
      "vertex_count": 567902
    }
  ],
  "is_age_restricted": false,
  "is_downloadable": true,
  "license": {
    "attribution_required": true,
    "commercial_use_allowed": false,
    "full_name": "CC Attribution-NonCommercial-NoDerivs",
    "label": "CC Attribution-NonCommercial-NoDerivs",
    "requirements": "Author must be credited. No commercial use. Modified versions can not be distributed.",
    "slug": "by-nc-nd",
    "uid": "34b725081a6a4184957efaec2cb84ed3",
    "url": "http://creativecommons.org/licenses/by-nc-nd/4.0/"
  },
  "like_count": 477,
  "material_count": 20,
  "name": "The Wizard's Chair",
  "notice": "Metadata from the Sketchfab Data API. Model archives can only be downloaded by a signed-in Sketchfab user (OAuth Download API), so no download URL is returne...",
  "observed_at_ms": 1798333200330,
  "page_url": "https://sketchfab.com/3d-models/the-wizards-chair-9aea3b516d3e4e169710049b32282670",
  "published_at": "2020-11-03T13:58:21.718675",
  "source_url": "https://api.sketchfab.com/v3/models/9aea3b516d3e4e169710049b32282670",
  "staff_picked": true,
  "tags": [
    "dae"
  ],
  "texture_count": 0,
  "thumbnail": {
    "height": 576,
    "url": "https://media.sketchfab.com/models/9aea3b516d3e4e169710049b32282670/thumbnails/0d1323875aea4916af4533b6c634b720/33496399439944519081eedd1632b0fd.jpeg",
    "width": 1024
  },
  "thumbnails": [
    {
      "height": 1080,
      "url": "https://media.sketchfab.com/models/9aea3b516d3e4e169710049b32282670/thumbnails/0d1323875aea4916af4533b6c634b720/8b5246ce29be4e688ab94e44e49d909a.jpeg",
      "width": 1920
    }
  ],
  "uid": "9aea3b516d3e4e169710049b32282670",
  "updated_at": "2022-07-20T09:10:00.962645",
  "vertex_count": 499991,
  "view_count": 12303
}
```

### Response fields

| Field | Meaning |
|---|---|
| `uid` | The unique alphanumeric identifier for the 3D model. |
| `attribution` | Preformatted attribution string containing the model name, page URL, author, and license information. |
| `license.requirements` | Human-readable summary of the permissions and restrictions defined by the model's license. |
| `face_count` | Total number of polygon faces contained in the primary model geometry. |
| `vertex_count` | Total number of geometric vertices in the model. |
| `is_downloadable` | Boolean indicating whether model files are available for download on Sketchfab. |
| `formats[].format` | File extension and packaging type of an available download archive, such as glb, gltf, or usdz. |
| `formats[].size_bytes` | Archive file size measured in bytes. |
| `embed_url` | Direct URL used to display the interactive Sketchfab 3D viewer in an iframe. |
| `thumbnails[].url` | Public URL for a rendered preview image at the specified pixel width and height. |

### Notes

- You can identify the model by passing either a 32-character hexadecimal `uid` or a full `url` matching `https://sketchfab.com/3d-models/{name}-{uid}`.
- Direct file download URLs are never returned because downloading archives requires an authenticated OAuth session on Sketchfab.
- To find model identifiers from search queries or category filters, use [sketchfab/search-models](search-models.md).
- Data comes from Sketchfab and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sketchfab/get-model.json`](../../../catalog/models/sketchfab/get-model.json) · Store page: https://www.sandbase.ai/model/sketchfab/get-model
