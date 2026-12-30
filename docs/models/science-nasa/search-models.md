# NASA 3D Resources Search Models API: pricing, parameters and code examples

`science-nasa/search-models` · data API · NASA 3D Resources · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-3d-resources.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=science-nasa%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search NASA's 3D catalog by keyword, format, and category. Return model metadata, summaries, available file formats, thumbnail URLs, and license terms.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=science-nasa%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=science-nasa%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "science-nasa/search-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('science-nasa/search-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("science-nasa/search-models", {});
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
	result, err := c.Run(ctx, "science-nasa/search-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/science-nasa/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Keywords, e.g. perseverance, space station, saturn v. Omit to browse.  |
| `page` | number |  | Result page, from 1. Default 1.  |
| `sort` | string |  | title (A-Z) or newest (most recently published first). Default title when browsing, the site relevance order when q is set.  |
| `format` | string |  | File format tag.  |
| `category` | string |  | model (3D model), printable (3D printable) or image (image or texture).  |
| `per_page` | number |  | Results per page, 1-50. Default 20.  |
| `collection` | string |  | Catalog collection.  |

## Details

This API searches and browses NASA's 3D Resources catalog, returning metadata for 3D models, printable STL files, and surface textures. It takes optional keyword queries, filters for categories, collections, and formats, as well as pagination controls. Results include model titles, slugs, summaries, format lists, thumbnail image URLs, and license restrictions.

### Use cases

- Locating 3D-printable STL files for planetary rovers and mission hardware.
- Searching for GLB-format spacecraft models to embed in real-time WebGL applications.
- Browsing recently added planetary textures and satellite models by publication date.
- Checking attribution and reuse restrictions for NASA media before redistributing assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/science-nasa/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | model (3D model), printable (3D printable) or image (image or texture). |
| `collection` | string | No | Catalog collection. |
| `format` | string | No | File format tag. |
| `page` | number | No | Result page, from 1. Default 1. |
| `per_page` | number | No | Results per page, 1-50. Default 20. |
| `q` | string | No | Keywords, e.g. perseverance, space station, saturn v. Omit to browse. |
| `sort` | string | No | title (A-Z) or newest (most recently published first). Default title when browsing, the site relevance order when q is set. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_url": "https://science.nasa.gov/3d-resources/",
  "category": null,
  "collection": null,
  "format": null,
  "next_page": 2,
  "observed_at_ms": 1798475742678,
  "page": 1,
  "per_page": 20,
  "query": null,
  "results": [
    {
      "categories": [
        "model"
      ],
      "collections": [],
      "contributors": [
        "NASA/Christopher R. Meaney"
      ],
      "formats": [
        "glb"
      ],
      "id": 475023,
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
      "modified": "2025-06-06T12:50:59",
      "page_url": "https://science.nasa.gov/3d-resources/1999-rq36-asteroid/",
      "published": "2025-03-20T16:54:59",
      "slug": "1999-rq36-asteroid",
      "summary": "Scientists on NASA’s asteroid sample return mission, Origins, Spectral Interpretation, Resource Identification, Security, Regolith Explorer (OSIRIS-REx), hav...",
      "thumbnail_url": "https://assets.science.nasa.gov/dynamicimage/assets/science/cds/3d/resources/model/1999-rq36-asteroid/1999%20RQ36%20asteroid.png?w=1920&h=1080&fit=clip",
      "title": "1999 RQ36 asteroid"
    }
  ],
  "sort": "title",
  "source_url": "https://science.nasa.gov/wp-json/wp/v2/topic?parent=447593&per_page=20&page=1&orderby=title&order=asc&_fields=id,slug,link,title,excerpt,science-org,featured...",
  "total": 378,
  "total_pages": 19
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique integer identifier for the catalog asset. |
| `results[].slug` | URL-safe string identifier for the model, used in item-specific lookups. |
| `results[].title` | Primary name of the 3D resource. |
| `results[].summary` | Text excerpt describing the model or mission context. |
| `results[].categories[]` | Asset category tags, such as "model", "printable", or "image". |
| `results[].formats[]` | File extension tags indicating available download formats, such as "glb" or "stl". |
| `results[].thumbnail_url` | Direct URL to a rendered preview image of the asset. |
| `results[].license.attribution` | Credit text required when citing or displaying the model. |
| `total` | Total number of assets matching the query and filter criteria. |
| `next_page` | Page number for the next set of results, or null if on the final page. |

### Notes

- Results paginate using `page` (starting at 1) and `per_page` (1 to 50, defaulting to 20).
- Browsing without a `q` parameter sorts by title ascending by default or newest when `sort` is set to "newest"; providing a `q` query switches to relevance sorting.
- Pass a model's `slug` to [science-nasa/get-model](get-model.md) to retrieve direct file download links.
- Data comes from NASA 3D Resources and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/science-nasa/search-models.json`](../../../catalog/models/science-nasa/search-models.json) · Store page: https://www.sandbase.ai/model/science-nasa/search-models
