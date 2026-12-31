# OpenGameArt.org Asset Details API: pricing, parameters and code examples

`opengameart/get-art` · data API · OpenGameArt.org · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/opengameart-org.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=opengameart%2Fget-art#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_art or list_latest, to read the license metadata and files of an asset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fget-art#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=opengameart%2Fget-art#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "opengameart/get-art", "slug": "radiant-sky"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('opengameart/get-art', {'slug': 'radiant-sky'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("opengameart/get-art", {
  "slug": "radiant-sky"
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
	result, err := c.Run(ctx, "opengameart/get-art", sandbase.Params{
		"slug": "radiant-sky",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/opengameart/get-art` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nid` | number |  | Numeric node id, as in https://opengameart.org/node/{nid}.  |
| `url` | string |  | A pasted asset URL (/content/{slug} or /node/{nid}). Pattern: ^https?://(www\.)?opengameart\.org/(content\|node)/[^/?#]+.  |
| `slug` | string |  | Path segment of https://opengameart.org/content/{slug}. Pattern: ^[A-Za-z0-9][A-Za-z0-9._~-]*$.  |

## Details

This API retrieves full metadata for an asset on OpenGameArt.org, including its licenses, downloadable files, author details, and engagement metrics. It accepts an asset lookup using either its unique slug, numeric node ID (nid), or canonical URL.

### Use cases

- Verify licensing terms and attribution requirements before bundling an asset into a project.
- Fetch direct download URLs, MIME types, and file sizes for game asset pipelines.
- Display full asset descriptions, preview images, and author information in an asset browser.
- Check community engagement statistics such as favorites and download counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/opengameart/get-art" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "radiant-sky"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nid` | number | No | Numeric node id, as in https://opengameart.org/node/{nid}. |
| `slug` | string | No | Path segment of https://opengameart.org/content/{slug}. Pattern: ^[A-Za-z0-9][A-Za-z0-9._~-]*$. |
| `url` | string | No | A pasted asset URL (/content/{slug} or /node/{nid}). Pattern: ^https?://(www\.)?opengameart\.org/(content/node)/[^/?#]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "art_type": "Music",
  "author": {
    "url": "https://opengameart.org/users/technodono",
    "username": "technodono"
  },
  "collections": [],
  "comments": [],
  "comments_count": 0,
  "copyright_notice": null,
  "description_html": "<p>If you have any inquiries about the track and it's licensing feel free to mesage me.</p>\n<p>The m4a version is of higher quality (it's zipped since m4a up...",
  "description_text": "If you have any inquiries about the track and it's licensing feel free to mesage me. The m4a version is of higher quality (it's zipped since m4a uploads are ...",
  "favorites_count": 1,
  "files": [
    {
      "download_count": 4,
      "fid": 266403,
      "mime": "audio/mpeg",
      "name": "radiant_sky.mp3",
      "size_bytes": 2336896,
      "url": "https://opengameart.org/sites/default/files/radiant_sky_0.mp3"
    }
  ],
  "licenses": [
    {
      "name": "CC0",
      "url": "http://creativecommons.org/publicdomain/zero/1.0/"
    }
  ],
  "nid": 198687,
  "observed_at_ms": 1798478156159,
  "posted_at": "2026-12-28T06:02:01-08:00",
  "preview_image_url": "https://opengameart.org/sites/default/files/styles/audio_with_background/public/audio_preview/radiant_sky.mp3.png",
  "slug": "radiant-sky",
  "tags": [
    "bright"
  ],
  "title": "Radiant Sky",
  "updated_at": "2026-12-28T06:02:01-08:00",
  "url": "https://opengameart.org/content/radiant-sky"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `nid` | Unique numeric node identifier for the asset on OpenGameArt.org. |
| `title` | Title of the asset. |
| `art_type` | Category of the asset, such as Music or 2D Art. |
| `author.username` | Username of the creator who published the asset. |
| `licenses[].name` | Name of the license applied to the asset, such as CC0. |
| `licenses[].url` | Web address pointing to the full legal text of the license. |
| `files[].url` | Direct download URL for the asset file. |
| `files[].size_bytes` | File size represented as an integer in bytes. |
| `tags[]` | Categorization keywords assigned to the asset. |
| `posted_at` | Publication timestamp formatted as an ISO 8601 string with timezone offset. |

### Notes

- You must provide at least one identifier: `nid`, `slug`, or `url`.
- Use [opengameart/search-art](search-art.md) or [opengameart/list-latest](list-latest.md) to discover asset slugs or node IDs before calling this endpoint.
- Assets can have multiple download options in the `files` array, each listing its own format, size, and download count.
- Data comes from OpenGameArt.org and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/opengameart/get-art.json`](../../../catalog/models/opengameart/get-art.json) · Store page: https://www.sandbase.ai/model/opengameart/get-art
