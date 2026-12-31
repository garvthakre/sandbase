# ccMixter Upload Details API: pricing, parameters and code examples

`ccmixter/get-upload` · data API · ccMixter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ccmixter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ccmixter%2Fget-upload#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check the licence and attribution of a chosen track before using it, or list its stems and file links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ccmixter%2Fget-upload#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ccmixter%2Fget-upload#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ccmixter/get-upload", "id": 71622}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ccmixter/get-upload', {'id': 71622})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ccmixter/get-upload", {
  "id": 71622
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
	result, err := c.Run(ctx, "ccmixter/get-upload", sandbase.Params{
		"id": 71622,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ccmixter/get-upload` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | ccMixter upload id, e.g. 16626.  |
| `url` | string |  | A ccmixter.org/files/<user>/<id> or dig.ccmixter.org/files/<user>/<id> page, used when id is absent.  |

## Details

The ccMixter Get Upload API retrieves metadata, licensing details, and associated file links for a specific ccMixter upload. It accepts either a numeric upload ID or a direct ccMixter page URL. The response includes track attributes, creator information, license permissions, and download links without downloading the underlying audio files.

### Use cases

- Verify whether a track permits commercial use and requires attribution before incorporating it into a project.
- Retrieve formatted attribution text to display alongside embedded or referenced audio.
- Enumerate all available stems and audio file formats such as MP3 and FLAC for a specific remix.
- Look up metadata like duration, tempo (BPM), and tags for an upload identified via [ccmixter/search-uploads](search-uploads.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ccmixter/get-upload" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 71622}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | ccMixter upload id, e.g. 16626. |
| `url` | string | No | A ccmixter.org/files/<user>/<id> or dig.ccmixter.org/files/<user>/<id> page, used when id is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "\"restful and blue\" by softmartin featuring matthew_c_wright. Available at ccMixter.org https://ccmixter.org/files/softmartin/71622. Under CC BY 4.0 license h...",
  "bpm": null,
  "creator": {
    "name": "martinsea",
    "url": "https://ccmixter.org/people/softmartin",
    "username": "softmartin"
  },
  "description": "the sonorous piano from \" Restful Piano-Distant Trees,\" here split, spliced, chopped and changed.\nAll sounds -- except the bass and the chock -- derive from ...",
  "download_note": "ccMixter files are hotlink-protected: download_url answers 403 without a ccmixter.org referer. Open page_url to play or download.",
  "download_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
  "duration_seconds": 219,
  "featuring": "matthew_c_wright",
  "files": [
    {
      "channels": "stereo",
      "download_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
      "duration_seconds": 219,
      "filesize_bytes": 4134831,
      "format": "mp3",
      "label": "mp3",
      "media_type": "audio",
      "mime_type": "audio/mpeg",
      "name": "softmartin_-_restful_and_blue.mp3",
      "sample_rate": 44100
    }
  ],
  "filesize_bytes": 4134831,
  "format": "mp3",
  "id": 71622,
  "license": {
    "attribution_required": true,
    "ccplus": true,
    "code": "by",
    "commercial_use_allowed": true,
    "modification_allowed": true,
    "name": "CC BY 4.0",
    "note": "Commercial use allowed, with attribution.",
    "site_name": "Attribution (4.0)",
    "url": "https://creativecommons.org/licenses/by/4.0/",
    "version": "4.0"
  },
  "nsfw": false,
  "observed_at_ms": 1798478189672,
  "page_url": "https://ccmixter.org/files/softmartin/71622",
  "preview_url": "https://ccmixter.org/content/softmartin/softmartin_-_restful_and_blue.mp3",
  "sample_rate": 44100,
  "site_tags": [
    "media"
  ],
  "source_url": "https://ccmixter.org/api/query?f=json&ids=71622",
  "tags": [
    "instrumental"
  ],
  "title": "restful and blue",
  "uploaded_at": "2026-12-28T06:53:00"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier of the ccMixter upload. |
| `title` | The title of the uploaded track or remix. |
| `attribution` | A preformatted plain-text attribution string including the title, creator, featured artists, source URL, and license. |
| `creator.username` | The ccMixter handle of the user who uploaded the track. |
| `license.commercial_use_allowed` | A boolean indicating whether the track's Creative Commons license permits commercial use. |
| `license.url` | The URL to the full legal deed of the Creative Commons license. |
| `files[].format` | The file format extension for a specific download option, such as 'mp3' or 'flac'. |
| `files[].filesize_bytes` | The file size expressed in bytes. |
| `download_note` | An advisory string detailing download restrictions, such as the requirement for a ccmixter.org referer header to prevent 403 errors. |

### Notes

- Requests require either an `id` integer or a ccMixter upload `url` (e.g., from ccmixter.org or dig.ccmixter.org) if the ID is unknown.
- Direct downloads via `download_url` are hotlink-protected and return HTTP 403 unless requested with a `ccmixter.org` referer header.
- To find track IDs by keyword, genre, or tag, query [ccmixter/search-uploads](search-uploads.md).
- Data comes from ccMixter and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ccmixter/get-upload.json`](../../../catalog/models/ccmixter/get-upload.json) · Store page: https://www.sandbase.ai/model/ccmixter/get-upload
