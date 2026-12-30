# Printables Get Model API: pricing, parameters and code examples

`printables/get-model` · data API · Printables · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printables.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printables%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a model id or a printables.com/model/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printables%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printables/get-model", "model_id": "60046"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printables/get-model', {'model_id': '60046'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printables/get-model", {
  "model_id": "60046"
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
	result, err := c.Run(ctx, "printables/get-model", sandbase.Params{
		"model_id": "60046",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printables/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A printables.com model page URL, e.g. https://www.printables.com/model/60046-iqos-heets-ashtray.  |
| `model_id` | string |  | Numeric model id, e.g. 60046. Pattern: ^[0-9]{1,12}$.  |

## Details

Returns complete details for a single Printables 3D model, including its specifications, files, license, maker profile, and engagement metrics. Requests accept either a numeric model identifier or a full Printables model URL. Use this endpoint to inspect model assets, printing requirements, and associated metadata.

### Use cases

- Display detailed print settings such as layer height, nozzle diameter, filament material, and duration on a product page.
- Catalog downloadable file metadata including STL and G-code file sizes, IDs, and slicer settings.
- Verify licensing terms and remix permissions before redistributing model assets.
- Extract maker profile details and social engagement metrics such as likes, downloads, makes, and ratings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printables/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_id": "60046"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_id` | string | No | Numeric model id, e.g. 60046. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A printables.com model page URL, e.g. https://www.printables.com/model/60046-iqos-heets-ashtray. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": {
    "description": "See top prints for a stylish and welcoming home. Use structural printing for lamps and other items for decoration. Print abstract vases or geometric pots.",
    "id": "44",
    "name": "Home Decor",
    "path": [
      {
        "id": "3",
        "name": "Household"
      }
    ]
  },
  "collections_count": 81,
  "comment_count": 28,
  "competitions": [],
  "date_featured": null,
  "date_published": "2023-11-30T00:49:48.387153+00:00",
  "description_html": "<p>I used <strong>Prusament PLA Prusa Galaxy Black</strong> for printing.</p><p>It would be nice to use a different color for each part of the ashtray.</p><p...",
  "display_count": 11938,
  "download_count": 3213,
  "download_packs": [
    {
      "file_size": 2311086,
      "id": "2961916",
      "name": ""
    }
  ],
  "files": [
    {
      "created": "2021-03-15T19:35:46.955865+00:00",
      "exposure_time": null,
      "file_size": 3460684,
      "file_type": "stl",
      "first_exposure_time": null,
      "folder": "",
      "id": "257945",
      "layer_height": null,
      "material": null,
      "name": "IQOS_funnel.stl",
      "note": "",
      "nozzle_diameter": null,
      "preview_url": "https://media.printables.com/media/prints/60046/stls/629753_6a66bfad-0c09-41bc-bdf9-8579ffb75e3b/iqos_funnel_preview.png",
      "print_duration_hours": null,
      "printer": null,
      "used_material": null,
      "weight_g": null
    }
  ],
  "files_count": 4,
  "first_published": "2021-03-15T21:31:33.922319+00:00",
  "has_model": true,
  "id": "60046",
  "images": [
    {
      "height": 2013,
      "id": "316386",
      "order": 0,
      "url": "https://media.printables.com/media/prints/60046/images/629848_8b10dee2-fca9-4417-b604-02691662b997/dsc01993.jpg",
      "width": 3020
    }
  ],
  "layer_heights": [
    "0.20"
  ],
  "license": {
    "abbreviation": "CC-BY-NC",
    "disallow_remixing": false,
    "id": "3",
    "name": "Creative Commons — Attribution  — Noncommercial"
  },
  "likes_count": 197,
  "maker": {
    "avatar_url": "https://media.printables.com/media/auth/avatars/7f/7f879268-c43b-47cb-b763-8a73206f9d3a.jpg",
    "bio": "Fusion 360, Prusa MINI",
    "can_be_followed": true,
    "company": false,
    "date_created": "2020-04-11T22:47:22.136876+00:00",
    "download_count": 4319,
    "followers_count": 1,
    "following_count": 3,
    "handle": "majkjanu_62112",
    "id": "62112",
    "makes_count": 2,
    "profile_level": 10,
    "url": "https://www.printables.com/@majkjanu_62112",
    "username": "majkjanu",
    "verified": false
  },
  "makes_count": 18,
  "materials": [
    {
      "id": "1",
      "name": "PLA"
    }
  ],
  "mmu": false,
  "modified": "2023-11-30T00:49:48.405238+00:00",
  "name": "IQOS HEETS ashtray",
  "nozzle_diameters": [
    "0.40"
  ],
  "nsfw": false,
  "num_pieces": 2,
  "observed_at_ms": 1798477205744,
  "pdf_url": "https://media.printables.com/media/prints/60046/pdfs/60046-iqos-heets-ashtray-f7e10b6a-ce8d-43dd-ba27-81f5fa16c9a6.pdf",
  "premium": false,
  "price": null,
  "print_duration_hours": 16.26,
  "rating_avg": 4.8235294118,
  "rating_count": 17,
  "remix_count": 0,
  "remix_description": null,
  "remix_parents": [],
  "slug": "iqos-heets-ashtray",
  "summary": "Ashtray for heated cigarettes. 100×120mm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the model as a string. |
| `description_html` | Full model description formatted as raw HTML. |
| `category.path[]` | Hierarchical taxonomy path of categories the model belongs to, ordered from root to leaf. |
| `print_duration_hours` | Total estimated printing duration for all parts combined, expressed in decimal hours. |
| `weight_g` | Total estimated filament weight required for the print, measured in grams. |
| `files[].file_size` | Size of the individual asset or G-code file, given in bytes. |
| `files[].file_type` | File extension and format indicator, such as 'stl' or 'gcode'. |
| `license.abbreviation` | Short code identifying the usage license applied to the model, such as 'CC-BY-NC'. |
| `maker.handle` | Printables user handle of the designer who published the model. |
| `download_packs[].id` | Identifier for an archive bundle grouping multiple model files together. |

### Notes

- You can query by either `model_id` (a numeric string of up to 12 digits) or a direct model `url` on printables.com.
- File objects include previews and slicer specifications but do not contain direct download URLs; fetch file download links using [printables/get-download-link](get-download-link.md).
- Model comments are not returned in this payload and can be retrieved using [printables/get-model-comments](get-model-comments.md).
- Data comes from Printables and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printables/get-model.json`](../../../catalog/models/printables/get-model.json) · Store page: https://www.sandbase.ai/model/printables/get-model
