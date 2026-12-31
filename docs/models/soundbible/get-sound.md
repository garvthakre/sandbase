# SoundBible Audio Clip Details API: pricing, parameters and code examples

`soundbible/get-sound` · data API · SoundBible · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/soundbible.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=soundbible%2Fget-sound#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get audio metadata, licensing terms, and MP3 or WAV download links for any sound effect by providing a SoundBible clip ID or page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=soundbible%2Fget-sound#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=soundbible%2Fget-sound#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "soundbible/get-sound", "id": 2219}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('soundbible/get-sound', {'id': 2219})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("soundbible/get-sound", {
  "id": 2219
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
	result, err := c.Run(ctx, "soundbible/get-sound", sandbase.Params{
		"id": 2219,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/soundbible/get-sound` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | SoundBible sound number, e.g. 2219.  |
| `url` | string |  | A sound page URL, e.g. https://soundbible.com/2219-Airplane-Landing-Airport.html.  |

## Details

This API retrieves metadata, licensing requirements, and direct download links for an individual SoundBible audio clip. It accepts either a numeric sound identifier or a full SoundBible page URL.

### Use cases

- Verify commercial-use clearance and license terms before including a clip in a production.
- Generate accurate credit and attribution text for video games or podcasts.
- Fetch direct MP3 and WAV URLs to download sound effects into an automated asset pipeline.
- Embed streaming MP3 preview links and tag metadata within an audio catalog interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/soundbible/get-sound" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 2219}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | SoundBible sound number, e.g. 2219. |
| `url` | string | No | A sound page URL, e.g. https://soundbible.com/2219-Airplane-Landing-Airport.html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
  "file_size_mb": 0.27,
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
  "observed_at_ms": 1798478204564,
  "page_url": "https://soundbible.com/2219-Airplane-Landing-Airport.html",
  "preview_url": "https://soundbible.com/mp3/airplane-landing_daniel_simion.mp3",
  "sample_rate": null,
  "source_url": "https://soundbible.com/2219-Sound.html",
  "tags": [
    "airport"
  ],
  "title": "Airplane Landing Airport"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title or name of the sound clip. |
| `attribution` | A preformatted credit string containing the title, creator name, source URL, and license. |
| `license.commercial_use` | Boolean flag indicating whether the clip permits commercial use. |
| `license.attribution_required` | Boolean flag indicating whether crediting the creator is mandatory. |
| `file_size_mb` | The file size of the audio clip measured in megabytes. |
| `preview_url` | Direct URL to a streamable MP3 preview file. |
| `download_urls.mp3` | Direct URL to download the full MP3 version of the audio file. |
| `download_urls.wav` | Direct URL to download the full WAV version of the audio file. |
| `tags[]` | Descriptive keyword tags associated with the audio recording. |

### Notes

- You can locate a sound by passing either its numeric `id` or its full SoundBible `url` in the request body.
- Audio files are provided as external URLs rather than raw audio binaries.
- Clips restricted to noncommercial or personal use return `license.commercial_use` as `false` and include restriction details in `license.note`.
- To find sound identifiers by keyword, use [soundbible/search-sounds](search-sounds.md).
- Data comes from SoundBible and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/soundbible/get-sound.json`](../../../catalog/models/soundbible/get-sound.json) · Store page: https://www.sandbase.ai/model/soundbible/get-sound
