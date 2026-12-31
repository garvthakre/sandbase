# SoundBible Audio Clip Search API: pricing, parameters and code examples

`soundbible/search-sounds` · data API · SoundBible · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/soundbible.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=soundbible%2Fsearch-sounds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

"public domain dog bark sounds", "CC BY doorbell effect with author", "SoundBible thunder sounds", or a pasted soundbible.com search, tag or listing URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=soundbible%2Fsearch-sounds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=soundbible%2Fsearch-sounds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "soundbible/search-sounds"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('soundbible/search-sounds', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("soundbible/search-sounds", {});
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
	result, err := c.Run(ctx, "soundbible/search-sounds", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/soundbible/search-sounds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | A SoundBible tag such as dog-bark, fart, horn or crowd (spaces become hyphens).  |
| `url` | string |  | A soundbible.com search, tags-<tag>.html, free-sound-effects-<n>.html or royalty-free-sounds-<n>.html URL.  |
| `page` | number |  | Listing page, 9 sounds each; default 1.  |
| `query` | string |  | Keywords for SoundBible's search, e.g. dog bark, doorbell, thunder. The site returns up to about 30 matches on one page.  |
| `license` | string |  | Keep only sounds under this licence. Choosing CC-BY-NC-3.0 or personal-use-only implies include_restricted.  |
| `listing` | string |  | Browse listing when no query or tag is given: free (all sounds, newest first; default) or royalty_free (the site's Creative Commons and public domain section).  |
| `continuation` | string |  | Cursor from a previous listing call.  |
| `include_restricted` | boolean |  | Also return personal-use-only and noncommercial sounds (flagged license.restricted). Default false.  |

## Details

Searches and lists sound effects from SoundBible by search query, tag, listing mode, or raw URL. It returns metadata for matched sounds including title, creator, download links, audio preview URLs, licensing details, and pre-formatted attribution strings. Results default to commercial-friendly sounds and can be filtered by specific license types.

### Use cases

- Find public domain sound effects for commercial media projects.
- Search for specific sound categories like thunder or animal calls using keywords or tags.
- Retrieve formatted attribution text and licensing terms for Creative Commons audio.
- Fetch direct MP3 and WAV download links for automated audio asset pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/soundbible/search-sounds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous listing call. |
| `include_restricted` | boolean | No | Also return personal-use-only and noncommercial sounds (flagged license.restricted). Default false. |
| `license` | string | No | Keep only sounds under this licence. Choosing CC-BY-NC-3.0 or personal-use-only implies include_restricted. |
| `listing` | string | No | Browse listing when no query or tag is given: free (all sounds, newest first; default) or royalty_free (the site's Creative Commons and public domain section). |
| `page` | number | No | Listing page, 9 sounds each; default 1. |
| `query` | string | No | Keywords for SoundBible's search, e.g. dog bark, doorbell, thunder. The site returns up to about 30 matches on one page. |
| `tag` | string | No | A SoundBible tag such as dog-bark, fart, horn or crowd (spaces become hyphens). |
| `url` | string | No | A soundbible.com search, tags-<tag>.html, free-sound-effects-<n>.html or royalty-free-sounds-<n>.html URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 9,
  "include_restricted": false,
  "license": null,
  "listing": "free",
  "matched": 9,
  "mode": "listing",
  "observed_at_ms": 1798475685059,
  "omitted_restricted": 0,
  "page": 1,
  "query": null,
  "sounds": [
    {
      "attribution": "\"Airplane Landing Airport\" by Daniel Simion, SoundBible.com (https://soundbible.com/2219-Airplane-Landing-Airport.html), licensed under CC BY 3.0 (https://cr...",
      "creator": {
        "name": "Daniel Simion",
        "url": null
      },
      "description": "Large commercial airplane landing at an airport runway.",
      "download_count": 399936,
      "download_url": "https://soundbible.com/grab.php?id=2219&type=mp3",
      "download_urls": {
        "mp3": "https://soundbible.com/grab.php?id=2219&type=mp3",
        "wav": "https://soundbible.com/grab.php?id=2219&type=wav"
      },
      "duration_seconds": null,
      "formats": [
        "mp3"
      ],
      "id": 2219,
      "license": {
        "attribution_required": true,
        "code": "CC-BY-3.0",
        "commercial_use": true,
        "name": "Attribution 3.0",
        "note": null,
        "restricted": false,
        "url": "https://creativecommons.org/licenses/by/3.0/"
      },
      "page_url": "https://soundbible.com/2219-Airplane-Landing-Airport.html",
      "preview_url": "https://soundbible.com/mp3/airplane-landing_daniel_simion.mp3",
      "rating": 4,
      "sample_rate": null,
      "tags": null,
      "title": "Airplane Landing Airport"
    }
  ],
  "source_url": "https://soundbible.com/free-sound-effects-1.html",
  "tag": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of sound objects returned in the current response. |
| `sounds[].id` | Unique integer identifier for the sound on SoundBible. |
| `sounds[].title` | Title of the sound effect. |
| `sounds[].creator.name` | Name of the artist or author who created the sound. |
| `sounds[].description` | Text description explaining the sound effect. |
| `sounds[].preview_url` | Direct URL to stream an MP3 preview of the audio. |
| `sounds[].download_urls.wav` | Direct download link to the audio file in WAV format. |
| `sounds[].download_count` | Total lifetime download count for the sound. |
| `sounds[].license.code` | Standard license identifier, such as CC-BY-3.0. |
| `sounds[].attribution` | Complete, preformatted attribution credit string for citing the author and license. |

### Notes

- Listing calls return 9 sounds per page, navigated via the `page` number or `continuation` cursor, while keyword queries return up to approximately 30 results on a single page.
- Personal-use and noncommercial sounds are excluded by default unless `include_restricted` is set to true or a restricted license filter is applied.
- Detailed metadata such as tags and file size are omitted in search responses; use [soundbible/get-sound](get-sound.md) to retrieve complete details for a specific sound ID.
- Data comes from SoundBible and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/soundbible/search-sounds.json`](../../../catalog/models/soundbible/search-sounds.json) · Store page: https://www.sandbase.ai/model/soundbible/search-sounds
