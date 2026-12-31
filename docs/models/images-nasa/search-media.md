# NASA Image and Video Library Media Search API: pricing, parameters and code examples

`images-nasa/search-media` · data API · NASA Image and Video Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-image-and-video-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=images-nasa%2Fsearch-media#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find license-clean NASA sound effects or media: "rocket launch audio", "mission control countdown", "Apollo 11 images", or an album's audio.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=images-nasa%2Fsearch-media#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=images-nasa%2Fsearch-media#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "images-nasa/search-media"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('images-nasa/search-media', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("images-nasa/search-media", {});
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
	result, err := c.Run(ctx, "images-nasa/search-media", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/images-nasa/search-media` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search over all metadata, e.g. rocket launch, countdown, mission control.  |
| `url` | string |  | A pasted images.nasa.gov/search or images-api.nasa.gov/search URL; its filters apply and explicit inputs override them.  |
| `album` | string |  | Album name, e.g. SpaceX_Roman_Space_Telescope (lists an album filtered by media_type).  |
| `title` | string |  | Terms to match in titles.  |
| `center` | string |  | Publishing NASA center code: KSC, JSC, GSFC, JPL, HQ, MSFC, ARC, AFRC, GRC, LaRC, SSC.  |
| `nasa_id` | string |  | Exact NASA id.  |
| `keywords` | array |  | Terms to match in the keywords field.  |
| `location` | string |  | Terms to match in locations, e.g. Launch Complex 39A.  |
| `year_end` | number |  | Year end.  |
| `page_size` | number |  | Page size.  |
| `media_type` | string |  | Media type to return; defaults to audio.  |
| `year_start` | number |  | Year start.  |
| `continuation` | string |  | Cursor from a previous call's continuation.  |
| `photographer` | string |  | Primary photographer/producer name.  |
| `include_files` | boolean |  | Resolve preview_url/download_url for audio and video hits (one manifest request per hit). Images always carry them.  |

## Details

This API searches the NASA Image and Video Library for audio, video, and image assets. It accepts free-text queries, specific metadata filters such as NASA center or year range, or full search URLs from images.nasa.gov. Responses provide item metadata including attribution text, direct preview and download links, and licensing flags.

### Use cases

- Find public domain rocket launch and countdown sound effects for audio production.
- Retrieve historical Apollo mission photographs and press imagery by keyword or year.
- Filter agency media releases produced by specific NASA centers like JSC or JPL.
- Import search URLs directly from images.nasa.gov to extract programmatic download links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/images-nasa/search-media" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `album` | string | No | Album name, e.g. SpaceX_Roman_Space_Telescope (lists an album filtered by media_type). |
| `center` | string | No | Publishing NASA center code: KSC, JSC, GSFC, JPL, HQ, MSFC, ARC, AFRC, GRC, LaRC, SSC. |
| `continuation` | string | No | Cursor from a previous call's continuation. |
| `include_files` | boolean | No | Resolve preview_url/download_url for audio and video hits (one manifest request per hit). Images always carry them. |
| `keywords` | array<string> | No | Terms to match in the keywords field. |
| `location` | string | No | Terms to match in locations, e.g. Launch Complex 39A. |
| `media_type` | string | No | Media type to return; defaults to audio. |
| `nasa_id` | string | No | Exact NASA id. |
| `page_size` | number | No | Page size. |
| `photographer` | string | No | Primary photographer/producer name. |
| `q` | string | No | Free-text search over all metadata, e.g. rocket launch, countdown, mission control. |
| `title` | string | No | Terms to match in titles. |
| `url` | string | No | A pasted images.nasa.gov/search or images-api.nasa.gov/search URL; its filters apply and explicit inputs override them. |
| `year_end` | number | No | Year end. |
| `year_start` | number | No | Year start. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "album": [],
      "attribution": "\"Ep386_Moon_Material_Flammability\". Credit: NASA (JSC). Source: NASA Image and Video Library, https://images.nasa.gov/details/Ep386_Moon_Material_Flammability",
      "center": "JSC",
      "creator": {
        "name": "NASA (JSC)",
        "url": null
      },
      "date_created": "2025-05-23T00:00:00Z",
      "description": "Ep386_Moon Material Flammability  Gary Jordan  Houston, we have a podcast. Welcome to the official podcast of the NASA Johnson Space Center, episode 386, Moo...",
      "description_truncated": true,
      "download_url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/Ep386_Moon_Material_Flammability~orig.mp3",
      "duration_seconds": null,
      "format": "mp3",
      "license": {
        "attribution_required": true,
        "code": "nasa-media-guidelines",
        "commercial_use": true,
        "name": "US Government work, generally not subject to US copyright; NASA Media Usage Guidelines apply",
        "note": "Acknowledge NASA as the source. Do not imply NASA endorsement; the NASA insignia and logos are not public domain; commercial use of identifiable people may n...",
        "public_domain": true,
        "url": "https://www.nasa.gov/nasa-brand-center/images-and-media/"
      },
      "location": null,
      "media_type": "audio",
      "nasa_id": "Ep386_Moon_Material_Flammability",
      "page_url": "https://images.nasa.gov/details/Ep386_Moon_Material_Flammability",
      "preview_url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/Ep386_Moon_Material_Flammability~128k.mp3",
      "sample_rate": null,
      "secondary_creator": null,
      "tags": [
        "lunar"
      ],
      "third_party": false,
      "title": "Ep386_Moon_Material_Flammability"
    }
  ],
  "observed_at_ms": 1798472911191,
  "page": 1,
  "page_size": 10,
  "query": {
    "album": null,
    "center": null,
    "keywords": [],
    "location": null,
    "media_type": "audio",
    "nasa_id": null,
    "photographer": null,
    "q": null,
    "title": null,
    "year_end": null,
    "year_start": null
  },
  "source_url": "https://images-api.nasa.gov/search?media_type=audio&page=1&page_size=10",
  "total_hits": 140
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of items returned in the current response page. |
| `total_hits` | The total number of media assets matching the query across all pages. |
| `items[].nasa_id` | The unique identifier assigned to the media asset by NASA. |
| `items[].title` | The display title of the media asset. |
| `items[].center` | The NASA center code responsible for publishing the asset, such as JSC or KSC. |
| `items[].attribution` | Pre-formatted credit and citation text required when using the asset. |
| `items[].license.public_domain` | A boolean indicating whether the asset is in the public domain under US Government work guidelines. |
| `items[].preview_url` | Direct URL to a lower-bitrate stream or preview file for the asset. |
| `items[].download_url` | Direct URL to the original source file for downloading. |
| `items[].tags[]` | Topic keywords and categorization terms associated with the asset. |

### Notes

- The search defaults to returning audio assets unless `media_type` is explicitly set to image or video.
- Set `include_files` to true to resolve `preview_url` and `download_url` for audio and video results; image results include URLs automatically.
- Pagination is navigated using the `continuation` cursor token returned from previous calls.
- For complete technical metadata like sample rate, duration, and alternative file encodings, use the [images-nasa/get-asset](get-asset.md) API with the item's `nasa_id`.
- Data comes from NASA Image and Video Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/images-nasa/search-media.json`](../../../catalog/models/images-nasa/search-media.json) · Store page: https://www.sandbase.ai/model/images-nasa/search-media
