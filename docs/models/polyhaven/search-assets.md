# Poly Haven Search Assets API: pricing, parameters and code examples

`polyhaven/search-assets` · data API · Poly Haven · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poly-haven.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polyhaven%2Fsearch-assets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find free CC0 assets for a render or game: "4k brick PBR textures", "sunset HDRIs", "wooden chair models", or everything in a category or by an author.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Fsearch-assets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polyhaven%2Fsearch-assets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polyhaven/search-assets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polyhaven/search-assets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polyhaven/search-assets", {});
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
	result, err := c.Run(ctx, "polyhaven/search-assets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polyhaven/search-assets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A library URL (https://polyhaven.com/textures/wood) or an /assets API URL; supplies type and category unless those are given.  |
| `sort` | string |  | Default relevance with a query, otherwise downloads.  |
| `type` | string |  | Asset type; default all.  |
| `limit` | number |  | Assets per page; default 20.  |
| `query` | string |  | Words to match in name, id, tags, categories and description. Generic words (free, cc0, model, texture, hdri) are ignored.  |
| `author` | string |  | Author name, case-insensitive exact match, e.g. Rob Tuytel.  |
| `category` | string |  | Taxonomy slug path from list_categories (e.g. brick-block, wood/engineered-wood, furniture) or an older flat category (e.g. denim, outdoor).  |
| `continuation` | string |  | Cursor from a previous call.  |

## Details

This API searches Poly Haven's catalog of CC0 HDRIs, textures, and 3D models. It accepts search keywords, taxonomy categories, asset types, author names, or existing Poly Haven web URLs as filter criteria. Responses provide item metadata including names, descriptions, author credits, dimensions, and thumbnail URLs.

### Use cases

- Find HDRI environment maps matching specific lighting and weather attributes like midday sun or overcast skies.
- Search for PBR materials by category slug or keyword, such as brick, wood, or fabric.
- List all assets published by a specific creator or artist.
- Integrate a searchable public domain 3D asset browser directly into a DCC tool or game engine.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polyhaven/search-assets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Author name, case-insensitive exact match, e.g. Rob Tuytel. |
| `category` | string | No | Taxonomy slug path from list_categories (e.g. brick-block, wood/engineered-wood, furniture) or an older flat category (e.g. denim, outdoor). |
| `continuation` | string | No | Cursor from a previous call. |
| `limit` | number | No | Assets per page; default 20. |
| `query` | string | No | Words to match in name, id, tags, categories and description. Generic words (free, cc0, model, texture, hdri) are ignored. |
| `sort` | string | No | Default relevance with a query, otherwise downloads. |
| `type` | string | No | Asset type; default all. |
| `url` | string | No | A library URL (https://polyhaven.com/textures/wood) or an /assets API URL; supplies type and category unless those are given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assets": [
    {
      "attributes": {
        "contrast": "high",
        "environment": "outdoor",
        "light_type": "natural",
        "sky_view": "open",
        "time_of_day": "midday",
        "weather": "partly_cloudy"
      },
      "authors": [
        {
          "name": "Greg Zaal",
          "role": "Original"
        }
      ],
      "categories": [
        "outdoor"
      ],
      "category": "Pure Skies",
      "collections": [],
      "description": "Free 16K unclipped HDRI - midday partly-cloudy pure sky with bright sun, high-contrast natural light and crisp clouds for realistic outdoor lighting.",
      "dimensions_mm": null,
      "download_count": 914141,
      "id": "kloofendal_48d_partly_cloudy_puresky",
      "license": {
        "attribution_required": false,
        "commercial_use": true,
        "credit": "\"Kloofendal 48d Partly Cloudy (Pure Sky)\" by Greg Zaal, Jarod Guest, Poly Haven (https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky), CC0 1.0",
        "id": "CC0-1.0",
        "name": "Creative Commons CC0 1.0 Universal (public domain dedication)",
        "source_credit": "Powered by Poly Haven",
        "terms_url": "https://polyhaven.com/license",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/"
      },
      "max_resolution": {
        "height": 8192,
        "width": 16384
      },
      "name": "Kloofendal 48d Partly Cloudy (Pure Sky)",
      "page_url": "https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky",
      "polycount": null,
      "published_at": "2022-11-19T00:00:00Z",
      "tags": [
        "pure skies"
      ],
      "thumbnail_url": "https://cdn.polyhaven.com/asset_img/thumbs/kloofendal_48d_partly_cloudy_puresky.png?width=256&height=256&format=webp&v=691edf4f",
      "type": "hdri"
    }
  ],
  "author": null,
  "category": null,
  "category_vocabulary": null,
  "count": 20,
  "observed_at_ms": 1798475631403,
  "offset": 0,
  "query": null,
  "sort": "downloads",
  "source_url": "https://api.polyhaven.com/assets?type=all",
  "total": 2488,
  "type": "all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `assets[].id` | Unique string identifier for the asset, used to query detailed file URLs. |
| `assets[].name` | Display name of the asset. |
| `assets[].type` | Asset type classification, such as hdri, texture, or model. |
| `assets[].description` | Text description outlining lighting conditions, resolution, and visual details. |
| `assets[].thumbnail_url` | Direct URL to the preview thumbnail image formatted as WebP. |
| `assets[].download_count` | Lifetime download count recorded for the asset. |
| `assets[].max_resolution.width` | Maximum available pixel width for texture maps or HDRI panoramas. |
| `assets[].license.credit` | Pre-formatted attribution string containing asset title, contributors, and the CC0 1.0 license. |
| `total` | Total count of assets matching the query and filter criteria across the entire library. |

### Notes

- Category paths can be resolved using [polyhaven/list-categories](list-categories.md) or supplied as a full web gallery link in the `url` parameter.
- Results default to 20 assets per call; pass the `continuation` cursor token from previous responses to page through additional results.
- This endpoint returns visual and descriptive metadata; call [polyhaven/get-asset](get-asset.md) with an asset's `id` to obtain downloadable file links and resolutions.
- Data comes from Poly Haven and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/polyhaven/search-assets.json`](../../../catalog/models/polyhaven/search-assets.json) · Store page: https://www.sandbase.ai/model/polyhaven/search-assets
