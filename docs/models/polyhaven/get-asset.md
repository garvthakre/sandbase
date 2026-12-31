# Poly Haven Asset Details API: pricing, parameters and code examples

`polyhaven/get-asset` · data API · Poly Haven · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poly-haven.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polyhaven%2Fget-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get metadata, licensing terms, and direct download URLs for a 3D asset, texture, or HDRI using an asset ID or URL, filtered by resolution and format.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polyhaven/get-asset", "id": "brick_wall_001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polyhaven/get-asset', {'id': 'brick_wall_001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polyhaven/get-asset", {
  "id": "brick_wall_001"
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
	result, err := c.Run(ctx, "polyhaven/get-asset", sandbase.Params{
		"id": "brick_wall_001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polyhaven/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Asset slug, e.g. brick_wall_001. Pattern: ^[A-Za-z0-9_.-]+$.  |
| `url` | string |  | Asset page (https://polyhaven.com/a/<id>) or /info or /files API URL; used when id is absent.  |
| `format` | string |  | Keep files of this format only, e.g. jpg, png, exr, hdr, gltf, blend, fbx, usd.  |
| `resolution` | string |  | Keep files of this resolution only, e.g. 1k, 4k, 16k.  |

## Details

The Poly Haven Get Asset API returns detailed metadata and direct download URLs for a single 3D asset, texture, or HDRI environment. Requests accept an asset slug identifier or asset page URL, with optional filters for file resolution and format. The endpoint outputs asset characteristics, licensing terms, author credits, and flattened file links without directly downloading binaries.

### Use cases

- Fetch direct download URLs and MD5 checksums for specific texture map channels at a desired resolution like 4k.
- Retrieve asset licensing metadata and generated credit strings for compliance attribution in game engines or renderers.
- Extract 3D model properties such as mesh dimensions, polycount, and LOD availability for automated asset pipelines.
- Obtain thumbnail URLs and taxonomy tags to display rich previews in digital asset management tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polyhaven/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "brick_wall_001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `format` | string | No | Keep files of this format only, e.g. jpg, png, exr, hdr, gltf, blend, fbx, usd. |
| `id` | string | No | Asset slug, e.g. brick_wall_001. Pattern: ^[A-Za-z0-9_.-]+$. |
| `resolution` | string | No | Keep files of this resolution only, e.g. 1k, 4k, 16k. |
| `url` | string | No | Asset page (https://polyhaven.com/a/<id>) or /info or /files API URL; used when id is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attributes": {
    "condition": [
      "weathered"
    ],
    "origin": "man_made",
    "setting": "either",
    "surface_use": "wall"
  },
  "author_notes": null,
  "authors": [
    {
      "name": "Dimitrios Savva",
      "role": "Photography"
    }
  ],
  "categories": [
    "brick"
  ],
  "category": "Brick & Block/Clay Brick/Running-Bond",
  "collections": [],
  "coordinates": null,
  "date_taken": null,
  "description": "Free 8K texture of a red, rough industrial brick wall with baked-in grime, chipped edges, varied mortar tones and pronounced surface relief.",
  "dimensions_mm": [
    3000
  ],
  "download_count": 117393,
  "evs_cap": null,
  "file_count": 96,
  "file_filter": {
    "format": null,
    "resolution": null
  },
  "files": [
    {
      "component": "AO",
      "format": "exr",
      "includes": [],
      "md5": "c26f49402949976a493e593c1c028152",
      "resolution": "8k",
      "size_bytes": 34623301,
      "url": "https://dl.polyhaven.org/file/ph-assets/Textures/exr/8k/brick_wall_001/brick_wall_001_ao_8k.exr"
    }
  ],
  "formats": [
    "blend"
  ],
  "id": "brick_wall_001",
  "license": {
    "attribution_required": false,
    "commercial_use": true,
    "credit": "\"Brick Wall 001\" by Dimitrios Savva, Rob Tuytel, Poly Haven (https://polyhaven.com/a/brick_wall_001), CC0 1.0",
    "id": "CC0-1.0",
    "name": "Creative Commons CC0 1.0 Universal (public domain dedication)",
    "source_credit": "Powered by Poly Haven",
    "terms_url": "https://polyhaven.com/license",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "lods": null,
  "max_resolution": {
    "height": 8192,
    "width": 8192
  },
  "name": "Brick Wall 001",
  "observed_at_ms": 1798478169810,
  "page_url": "https://polyhaven.com/a/brick_wall_001",
  "polycount": null,
  "published_at": "2021-03-13T13:08:33Z",
  "resolutions": [
    "1k"
  ],
  "source_urls": [
    "https://api.polyhaven.com/info/brick_wall_001"
  ],
  "tags": [
    "red"
  ],
  "texel_density": null,
  "thumbnail_url": "https://cdn.polyhaven.com/asset_img/thumbs/brick_wall_001.png?width=256&height=256&format=webp&v=99965586",
  "type": "texture",
  "vault": null,
  "whitebalance_k": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique asset slug identifier matching the requested resource. |
| `name` | Human-readable display title of the asset. |
| `type` | The classification of the asset, such as texture, model, or hdri. |
| `dimensions_mm` | Real-world surface dimensions of the texture represented in millimeters. |
| `license.credit` | Complete preformatted attribution text citing the asset authors and license. |
| `files[].component` | Texture map type or model component, such as AO, Diffuse, or Roughness. |
| `files[].format` | File extension and format for the download item, such as exr, jpg, or png. |
| `files[].resolution` | Target resolution level of the file, such as 1k, 4k, or 8k. |
| `files[].size_bytes` | File size expressed in total bytes. |
| `files[].url` | Public HTTPS direct download link for the specific file asset. |

### Notes

- Assets must be requested using either the `id` slug parameter or a full Poly Haven asset `url`.
- You can limit the contents of the `files` array to specific variations by providing the optional `format` and `resolution` parameters.
- Find asset identifiers and discovery filters using [polyhaven/search-assets](search-assets.md) or browse available taxonomies with [polyhaven/list-categories](list-categories.md).
- Data comes from Poly Haven and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/polyhaven/get-asset.json`](../../../catalog/models/polyhaven/get-asset.json) · Store page: https://www.sandbase.ai/model/polyhaven/get-asset
