# ambientCG CC0 materials, HDRIs Asset Details API: pricing, parameters and code examples

`ambientcg/get-asset` · data API · ambientCG CC0 materials, HDRIs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ambientcg-cc0-materials-hdris.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ambientcg%2Fget-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A user names or pastes an asset (ambientcg.com/view?id=Metal049A, ambientcg.com/a/Bark016) or picked one from search_assets and wants download links, sizes or maps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ambientcg%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ambientcg/get-asset", "id": "Metal049A"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ambientcg/get-asset', {'id': 'Metal049A'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ambientcg/get-asset", {
  "id": "Metal049A"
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
	result, err := c.Run(ctx, "ambientcg/get-asset", sandbase.Params{
		"id": "Metal049A",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ambientcg/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Asset id, e.g. Metal049A, Bark016, 3DApple002, DayEnvironmentHDRI114. Give id or url. Pattern: ^\s*[A-Za-z0-9_-]{2,64}\s*$.  |
| `url` | string |  | https://ambientcg.com/view?id=<id> or https://ambientcg.com/a/<id>. Mutually exclusive with id. Pattern: ^https?://.  |

## Details

This API retrieves full metadata, preview links, and download files for a single ambientCG asset. It accepts either a unique asset identifier or a direct ambientCG asset page URL. Returned data includes texture maps, licensing details, resolution options, and related variations.

### Use cases

- Fetch direct download URLs and file sizes for specific texture resolutions like 1K, 2K, or 4K.
- Retrieve interactive preview viewer links to render PBR material previews directly in 3D applications.
- Check included PBR map types, dimensions, and dominant color hex codes for an asset selected from search results.
- Find related parent substances, variations, and next or previous items in an asset series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ambientcg/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "Metal049A"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Asset id, e.g. Metal049A, Bark016, 3DApple002, DayEnvironmentHDRI114. Give id or url. Pattern: ^\s*[A-Za-z0-9_-]{2,64}\s*$. |
| `url` | string | No | https://ambientcg.com/view?id=<id> or https://ambientcg.com/a/<id>. Mutually exclusive with id. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": {
    "name": "ambientCG",
    "url": "https://ambientcg.com/"
  },
  "collections": [],
  "colors": [
    "#31302d"
  ],
  "description": null,
  "dimensions": null,
  "download_count": 189639,
  "download_statistics": {
    "last_day": 1980,
    "last_month": 36452,
    "last_week": 14776,
    "total": 189639
  },
  "downloads": [
    {
      "attribute": "1K-JPG",
      "extension": "zip",
      "image_format": "JPG",
      "level_of_detail": null,
      "resolution": "1K",
      "size_bytes": 2744738,
      "url": "https://ambientcg.com/get?file=Metal049A_1K-JPG.zip",
      "variant": null
    }
  ],
  "id": "Metal049A",
  "license": {
    "attribution_required": false,
    "attribution_text": "Created using Metal 049 A from ambientCG.com, licensed under the Creative Commons CC0 1.0 Universal License.",
    "commercial_use_allowed": true,
    "id": "CC0-1.0",
    "label": "Creative Commons CC0 1.0 Universal",
    "terms_url": "https://docs.ambientcg.com/license/",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "maps": [
    "color"
  ],
  "observed_at_ms": 1798478183747,
  "page_url": "https://ambientcg.com/view?id=Metal049A",
  "previews": [
    {
      "type": "pbr-one-material-shading",
      "url": "https://releases.pbr.one/main/material-shading.html#normal_type=directx&color_url=https://f003.backblazeb2.com/file/ambientCG-Web/media/surface-preview/Metal..."
    }
  ],
  "relations": {
    "children": [],
    "next": "Metal050A",
    "parents": [
      "MetalSubstance009"
    ],
    "previous": "Metal048A",
    "variations": [
      "Metal049B"
    ]
  },
  "release_date": "2024-08-10",
  "short_description": null,
  "short_url": "https://ambientcg.com/a/Metal049A",
  "source_url": "https://ambientcg.com/api/v3/assets?id=Metal049A&include=type,releaseDate,shortDescription,longDescription,title,url,tags,colors,dimensions,downloadStatistic...",
  "tags": [
    "49"
  ],
  "technique": "surface-fully-procedural",
  "thumbnail_url": "https://acg-media.struffelproductions.com/file/ambientCG-Web/media/thumbnail/512-PNG/Metal049A.png",
  "thumbnails": [
    {
      "background": "#242424",
      "format": "jpg",
      "size_px": 64,
      "url": "https://acg-media.struffelproductions.com/file/ambientCG-Web/media/thumbnail/64-JPG-242424/Metal049A.jpg"
    }
  ],
  "title": "Metal 049 A",
  "type": "material"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique alphanumeric identifier of the asset. |
| `title` | The human-readable display name of the asset. |
| `type` | The category classification of the asset, such as material or HDRI. |
| `colors[]` | Hexadecimal color codes representing the dominant colors in the asset. |
| `maps[]` | Names of the available texture maps included in the asset, such as color, displacement, or normal. |
| `downloads[].resolution` | The texture resolution tier of the download archive, such as 1K, 2K, or 4K. |
| `downloads[].size_bytes` | The total file size of the download archive in bytes. |
| `downloads[].url` | Direct public link to download the zip archive containing the asset files. |
| `previews[].url` | Web link to an interactive online viewer displaying material shading or texture tiling. |
| `relations.variations[]` | A list of asset IDs representing alternate variations of the current asset. |

### Notes

- You must provide either 'id' or 'url', as the parameters are mutually exclusive.
- Asset identifiers must match the pattern ^\s*[A-Za-z0-9_-]{2,64}\s*$; non-existent IDs return a not_found error.
- To discover asset IDs by query, tags, or categories, use [ambientcg/search-assets](search-assets.md).
- Data comes from ambientCG CC0 materials, HDRIs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ambientcg/get-asset.json`](../../../catalog/models/ambientcg/get-asset.json) · Store page: https://www.sandbase.ai/model/ambientcg/get-asset
