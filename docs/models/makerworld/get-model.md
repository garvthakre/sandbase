# MakerWorld Model Details API: pricing, parameters and code examples

`makerworld/get-model` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Fget-model#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_models, related_models or list_category returned a design id, or when the user pastes a https://makerworld.com/{locale}/models/{id}-{slug} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-model#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fget-model#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/get-model", "design_id": 2151198}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/get-model', {'design_id': 2151198})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/get-model", {
  "design_id": 2151198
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
	result, err := c.Run(ctx, "makerworld/get-model", sandbase.Params{
		"design_id": 2151198,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/get-model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A MakerWorld model URL, e.g. https://makerworld.com/en/models/2151198-pads-swabs-holder. Alternative to design_id.  |
| `design_id` | number |  | MakerWorld design id, e.g. 2151198.  |

## Details

Returns comprehensive details for a single MakerWorld 3D model, including its creator, tags, license, raw model files, and complete print profiles. The endpoint requires either a numeric design ID or a full MakerWorld model URL.

### Use cases

- Load complete design specifications and images after selecting an item from search_models.
- Resolve pasted MakerWorld URLs into structured model data and print configurations.
- Inspect print profiles to compare filament usage, printing times, and printer compatibility.
- Retrieve raw 3MF and STL file metadata along with commercial license conditions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/get-model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"design_id": 2151198}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `design_id` | number | No | MakerWorld design id, e.g. 2151198. |
| `url` | string | No | A MakerWorld model URL, e.g. https://makerworld.com/en/models/2151198-pads-swabs-holder. Alternative to design_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "allow_recreation": false,
  "bill_of_materials": [],
  "boost_count": 246,
  "categories": [
    {
      "id": 401,
      "name": "Decor"
    }
  ],
  "collection_count": 60018,
  "comment_count": 2161,
  "contest": null,
  "cover": "https://makerworld.bblmw.com/makerworld/model/US74983ca0969eee/design/eae747d4a1440993.jpg",
  "created_at": "2025-12-23T19:24:46Z",
  "creator": {
    "avatar": "https://public-cdn.bblmw.com/avatar/3599505738/2025-01-06_bea807ce70a77.webp",
    "certificated": false,
    "fan_count": 2181,
    "handle": "3d.man",
    "level": 21,
    "name": "3D Man",
    "uid": 3599505738,
    "url": "https://makerworld.com/en/@3d.man"
  },
  "customized_by_makerlab": false,
  "default_print_profile_id": 2331307,
  "design_type": 0,
  "download_count": 43465,
  "id": 2151198,
  "is_exclusive": true,
  "is_official": false,
  "is_printable": true,
  "is_staff_picked": false,
  "license": "Standard Digital File License",
  "license_title": "This user content is licensed under a Standard Digital File License.",
  "like_count": 17245,
  "model_files": [
    {
      "name": "wattepad.3mf",
      "size_bytes": 386128,
      "thumbnail": null,
      "type": "3mf",
      "updated_at": "2025-12-23T19:09:54.594Z"
    }
  ],
  "model_id": "US74983ca0969eee",
  "nsfw": false,
  "observed_at_ms": 1798333156000,
  "pictures": [
    {
      "name": "bild 3.png",
      "url": "https://makerworld.bblmw.com/makerworld/model/US74983ca0969eee/design/2025-12-23_4bd01bea6bea3.png"
    }
  ],
  "print_count": 34980,
  "print_profiles": [
    {
      "compatible_printers": [
        {
          "model_code": "N9",
          "name": "A2L",
          "nozzle_mm": 0.4
        }
      ],
      "cover": "https://makerworld.bblmw.com/makerworld/model/US74983ca0969eee/533405142/instance/2025-12-23_540b5b91677ea8.png",
      "created_at": "2025-12-23T19:24:47Z",
      "creator": {
        "certificated": false,
        "handle": "3d.man",
        "level": 21,
        "name": "3D Man",
        "uid": 3599505738,
        "url": "https://makerworld.com/en/@3d.man"
      },
      "download_count": 42526,
      "filament_weight_g": 96,
      "filaments": [
        {
          "color": "#F7F3F0",
          "type": "PLA",
          "used_g": 96,
          "used_m": 31.37
        }
      ],
      "has_zip_stl": true,
      "id": 2331307,
      "is_default": false,
      "is_official": false,
      "labels": [
        "good_rate"
      ],
      "material_color_count": 1,
      "material_count": 1,
      "needs_ams": false,
      "plates": [
        {
          "filament_weight_g": 96,
          "filaments": [
            {
              "color": "#F7F3F0",
              "type": "PLA",
              "used_g": 96,
              "used_m": 31.37
            }
          ],
          "index": 1,
          "name": null,
          "print_time_seconds": 13796,
          "thumbnail": "https://makerworld.bblmw.com/makerworld/model/US74983ca0969eee/533405142/instance/plate_1.png"
        }
      ],
      "print_count": 29016,
      "print_time_seconds": 13796,
      "printer": {
        "model_code": "C12",
        "name": "P1S",
        "nozzle_mm": 0.4
      },
      "profile_id": 533405142,
      "published_at": "2025-12-23T19:32:54Z",
      "rating": {
        "average": 4.946698970321018,
        "count": 1651,
        "quality_score": 0.9991638608835616,
        "score_total": 8167
      },
      "settings": {
        "layer_height": "0.2",
        "sparse_infill_density": "10%",
        "wall_loops": "2"
      },
      "summary_html": "<p>Dieses Profil ist optimiert für einen <strong>ausgewogenen Druck</strong> mit folgenden Merkmalen:</p><ul><li><strong>Auflösung:</strong> <strong>0,20 mm<...",
      "title": "0.2mm layer, 2 walls, 10% infill",
      "title_translated": null
    }
  ],
  "raw_model_file_download_count": 6834,
  "slug": "pads-swabs-holder-ribbed-bath-organizer",
  "summary_html": "<commercialme><commercialtitle>Membership</commercialtitle><commercialcontent>Hey, Wenn du meine Designs kommerziell nutzen oder verkaufen willst – oder mich...",
  "tags": [
    "bathroom"
  ],
  "title": "Pads & Swabs Holder Ribbed Bath Organizer",
  "title_translated": null,
  "updated_at": "2026-12-27T00:58:38Z",
  "url": "https://makerworld.com/en/models/2151198-pads-swabs-holder-ribbed-bath-organizer"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique integer identifier for the MakerWorld model design. |
| `creator.handle` | MakerWorld username handle for the designer. |
| `license` | Legal usage license assigned to the digital model files. |
| `model_files[].size_bytes` | File size of the design asset in bytes. |
| `print_profiles[].printer.model_code` | Hardware model identifier of the target 3D printer for the profile. |
| `print_profiles[].print_time_seconds` | Estimated print duration for the profile in seconds. |
| `print_profiles[].filaments[].used_g` | Expected filament consumption for that material in grams. |
| `print_profiles[].plates[].thumbnail` | URL to the preview image of a specific build plate layout. |
| `print_profiles[].rating.average` | Average user rating score for the print profile on a 5-point scale. |

### Notes

- Pass either `design_id` as an integer or `url` as a full MakerWorld model URL string.
- Obtain valid design IDs using [makerworld/search-models](search-models.md) or [makerworld/list-category](list-category.md).
- To retrieve user reviews and feedback for the model, use [makerworld/get-model-reviews](get-model-reviews.md).
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/get-model.json`](../../../catalog/models/makerworld/get-model.json) · Store page: https://www.sandbase.ai/model/makerworld/get-model
