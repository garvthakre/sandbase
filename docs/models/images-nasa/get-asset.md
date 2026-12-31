# NASA Image and Video Library Asset Details API: pricing, parameters and code examples

`images-nasa/get-asset` · data API · NASA Image and Video Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-image-and-video-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=images-nasa%2Fget-asset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get direct mp3/m4a/wav (or jpg/mp4) URLs, duration and credits for a clip found with search_media, or for a pasted images.nasa.gov/details link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=images-nasa%2Fget-asset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=images-nasa%2Fget-asset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "images-nasa/get-asset", "nasa_id": "Ep386_Moon_Material_Flammability"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('images-nasa/get-asset', {'nasa_id': 'Ep386_Moon_Material_Flammability'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("images-nasa/get-asset", {
  "nasa_id": "Ep386_Moon_Material_Flammability"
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
	result, err := c.Run(ctx, "images-nasa/get-asset", sandbase.Params{
		"nasa_id": "Ep386_Moon_Material_Flammability",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/images-nasa/get-asset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | images.nasa.gov/details/<id> page, or an images-api.nasa.gov/asset/<id> or images-assets.nasa.gov URL.  |
| `nasa_id` | string |  | NASA id from search_media, e.g. as11-40-5874 (spaces allowed).  |

## Details

This API retrieves metadata, licensing details, and file rendition URLs for a single NASA media asset. It requires either a NASA asset identifier (`nasa_id`) or a valid NASA media details/asset URL. It returns URLs pointing to audio, video, or image files without downloading the media content directly.

### Use cases

- Retrieve direct streaming or download links for audio and video files found through media searches.
- Fetch license terms, attribution strings, and creator details to ensure compliant media reuse.
- Inspect technical media specifications such as audio channel count, sample rates, or pixel dimensions.
- Extract available alternative renditions and thumbnail URLs for a specific asset ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/images-nasa/get-asset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nasa_id": "Ep386_Moon_Material_Flammability"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nasa_id` | string | No | NASA id from search_media, e.g. as11-40-5874 (spaces allowed). |
| `url` | string | No | images.nasa.gov/details/<id> page, or an images-api.nasa.gov/asset/<id> or images-assets.nasa.gov URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "album": [],
  "attribution": "\"Ep386_Moon_Material_Flammability\". Credit: NASA (JSC). Source: NASA Image and Video Library, https://images.nasa.gov/details/Ep386_Moon_Material_Flammability",
  "bits_per_sample": null,
  "captions_url": null,
  "center": "JSC",
  "channels": 2,
  "creator": {
    "name": "NASA (JSC)",
    "url": null
  },
  "date_created": "2025-05-23T00:00:00Z",
  "description": "Ep386_Moon Material Flammability\n\nGary Jordan \nHouston, we have a podcast. Welcome to the official podcast of the NASA Johnson Space Center, episode 386, Moo...",
  "description_truncated": true,
  "download_url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/Ep386_Moon_Material_Flammability~orig.mp3",
  "duration_seconds": 2732,
  "files": [
    {
      "format": "mp3",
      "role": "original",
      "url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/Ep386_Moon_Material_Flammability~orig.mp3",
      "variant": "orig"
    }
  ],
  "format": "mp3",
  "height": null,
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
  "metadata_url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/metadata.json",
  "nasa_id": "Ep386_Moon_Material_Flammability",
  "observed_at_ms": 1798476383727,
  "page_url": "https://images.nasa.gov/details/Ep386_Moon_Material_Flammability",
  "preview_url": "https://images-assets.nasa.gov/audio/Ep386_Moon_Material_Flammability/Ep386_Moon_Material_Flammability~128k.mp3",
  "sample_rate": 32000,
  "secondary_creator": null,
  "source_url": "https://images-api.nasa.gov/asset/Ep386_Moon_Material_Flammability",
  "tags": [
    "lunar"
  ],
  "third_party": false,
  "title": "Ep386_Moon_Material_Flammability",
  "width": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `nasa_id` | The unique identifier assigned by NASA to the media asset. |
| `title` | The full title of the media asset. |
| `media_type` | The media classification type, such as audio, video, or image. |
| `duration_seconds` | The total run time of the media asset in seconds. |
| `sample_rate` | The audio sampling rate in hertz (Hz), or null if not applicable. |
| `download_url` | The direct URL to download the original uncompressed or source media file. |
| `attribution` | The formatted text required for crediting NASA and the asset creator. |
| `files[].format` | The format extension of a specific asset rendition, such as mp3 or m4a. |
| `files[].role` | The role of the file rendition, such as original or derivative. |
| `files[].url` | The direct web address for a specific file rendition or derivative. |

### Notes

- Locate asset IDs using the [images-nasa/search-media](search-media.md) endpoint before calling this API.
- Requests accept either a `nasa_id` (spaces allowed) or a full URL matching `images.nasa.gov/details/`, `images-api.nasa.gov/asset/`, or `images-assets.nasa.gov`.
- The endpoint returns direct URLs to hosted media assets but does not serve or stream binary media files itself.
- Data comes from NASA Image and Video Library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/images-nasa/get-asset.json`](../../../catalog/models/images-nasa/get-asset.json) · Store page: https://www.sandbase.ai/model/images-nasa/get-asset
