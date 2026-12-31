# NASA 3D Resources Model Details API: pricing, parameters and code examples

`science-nasa/get-model` · data API · NASA 3D Resources · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-3d-resources.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=science-nasa%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Getting the download URLs and credit line of a NASA model, printable or texture found with search_models or pasted as a science.nasa.gov/3d-resources URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=science-nasa%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=science-nasa%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "science-nasa/get-model", "slug": "advanced-composition-explorer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('science-nasa/get-model', {'slug': 'advanced-composition-explorer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("science-nasa/get-model", {
  "slug": "advanced-composition-explorer"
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
	result, err := c.Run(ctx, "science-nasa/get-model", sandbase.Params{
		"slug": "advanced-composition-explorer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/science-nasa/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Asset page URL (https://science.nasa.gov/3d-resources/dragonfly/), one of its file URLs on assets.science.nasa.gov, or its folder in github.com/nasa/NASA-3D-Resources.  |
| `slug` | string |  | Asset slug from search_models, e.g. dragonfly. Pattern: ^[A-Za-z0-9-]{1,200}$.  |

## Details

This API retrieves metadata and download links for a single NASA 3D Resources asset, including models, printables, and textures. It accepts either an asset slug or a full asset URL from science.nasa.gov or GitHub. The response provides asset details, direct file download URLs, licensing guidelines, and preview links.

### Use cases

- Fetch direct download URLs and file sizes for a specific NASA 3D model found via search.
- Display correct NASA attribution text and usage restrictions alongside a rendered 3D asset.
- Retrieve the primary GLB viewer URL to render an interactive 3D model in a web application.
- Locate the GitHub repository source folder for version-controlled 3D asset files.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/science-nasa/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "advanced-composition-explorer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Asset slug from search_models, e.g. dragonfly. Pattern: ^[A-Za-z0-9-]{1,200}$. |
| `url` | string | No | Asset page URL (https://science.nasa.gov/3d-resources/dragonfly/), one of its file URLs on assets.science.nasa.gov, or its folder in github.com/nasa/NASA-3D-Resources. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "model"
  ],
  "collections": [],
  "contributors": [
    "NASA/Christopher R. Meaney"
  ],
  "description": "Advanced Composition Explorer (ACE) observes particles of solar, interplanetary, interstellar, and galactic origins.",
  "files": [
    {
      "format": "glb",
      "name": "Advanced Composition Explorer.glb",
      "published": "Mar 20, 2025",
      "size": "1.94 MB",
      "url": "https://assets.science.nasa.gov/content/dam/science/cds/3d/resources/model/advanced-composition-explorer/Advanced%20Composition%20Explorer.glb"
    }
  ],
  "formats": [
    "glb"
  ],
  "github_url": "https://github.com/nasa/NASA-3D-Resources/tree/master/3D%20Models/Advanced%20Composition%20Explorer",
  "id": 487952,
  "image_credit": null,
  "license": {
    "attribution": "NASA/Christopher R. Meaney",
    "copyright": "NASA material is generally not subject to US copyright; credits naming a non-NASA party may carry that party's rights.",
    "id": "nasa-media-usage-guidelines",
    "label": "NASA Images and Media Usage Guidelines",
    "restrictions": [
      "Acknowledge NASA as the source of the material."
    ],
    "third_party_credit": false,
    "url": "https://www.nasa.gov/nasa-brand-center/images-and-media/"
  },
  "modified": "2025-06-09T14:20:11",
  "observed_at_ms": 1798478206215,
  "page_url": "https://science.nasa.gov/3d-resources/advanced-composition-explorer/",
  "preview_model_url": "https://assets.science.nasa.gov/content/dam/science/cds/3d/resources/model/advanced-composition-explorer/Advanced%20Composition%20Explorer.glb",
  "published": "2025-03-20T17:11:42",
  "related_links": [],
  "slug": "advanced-composition-explorer",
  "source_url": "https://science.nasa.gov/wp-json/wp/v2/topic?parent=447593&slug=advanced-composition-explorer&_fields=id,slug,link,title,excerpt,content,science-org,featured...",
  "thumbnail_url": "https://assets.science.nasa.gov/dynamicimage/assets/science/cds/3d/resources/model/advanced-composition-explorer/Advanced%20Composition%20Explorer.png?w=1920...",
  "title": "Advanced Composition Explorer"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official name of the NASA 3D asset. |
| `description` | A summary of the asset and the subject it represents. |
| `files[]` | List of downloadable files associated with the model, including their public URLs, formats, published dates, and file sizes. |
| `preview_model_url` | Direct URL to the GLB format file used for interactive 3D web previews. |
| `github_url` | URL to the asset directory in the official NASA-3D-Resources GitHub repository. |
| `license.attribution` | The required credit string to display when publishing or displaying the asset. |
| `license.restrictions[]` | Specific compliance rules for using the media under NASA guidelines. |
| `thumbnail_url` | Public URL to a raster preview image of the asset. |

### Notes

- You must provide either `slug` (alphanumeric with hyphens, up to 200 characters) or `url` (a science.nasa.gov page, asset URL, or GitHub folder).
- To find valid slugs or URLs, use [science-nasa/search-models](search-models.md).
- Dates are returned as ISO-8601 strings in `published` and `modified`, while file-specific dates in `files[].published` use abbreviated calendar strings.
- Data comes from NASA 3D Resources and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/science-nasa/get-model.json`](../../../catalog/models/science-nasa/get-model.json) · Store page: https://www.sandbase.ai/model/science-nasa/get-model
