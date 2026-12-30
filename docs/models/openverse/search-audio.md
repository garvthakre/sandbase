# Openverse Search Audio API: pricing, parameters and code examples

`openverse/search-audio` · data API · Openverse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openverse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openverse%2Fsearch-audio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find reusable sound effects or music under a licence: "CC0 whoosh sound effects", "rain on window, CC BY or CC0, under 2 minutes", "commercially usable piano music".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Fsearch-audio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Fsearch-audio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openverse/search-audio", "query": "whoosh"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openverse/search-audio', {'query': 'whoosh'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openverse/search-audio", {
  "query": "whoosh"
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
	result, err := c.Run(ctx, "openverse/search-audio", sandbase.Params{
		"query": "whoosh",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openverse/search-audio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An openverse.org/search/audio?q=... or api.openverse.org/v1/audio/?q=... URL; its q, license, license_type, source, category, length and extension fill any filter not given.  |
| `limit` | number |  | Results per page; default 10. Anonymous access allows at most 20.  |
| `query` | string |  | Words to search titles, tags and descriptions, e.g. rain on window.  |
| `length` | array |  | Keep only these lengths: shortest (under 30 s), short (30 s to 2 min), medium (2 to 10 min), long (over 10 min).  |
| `source` | array |  | Keep only these collections (names from list_sources): freesound for sound effects and samples, jamendo for music, wikimedia_audio for Wikimedia Commons.  |
| `license` | array |  | Keep only these licences.  |
| `category` | array |  | Keep only these categories. Mostly set on Jamendo music; most Freesound sound effects are uncategorised, so prefer source: freesound for sound effects.  |
| `extension` | array |  | Keep only these file types, e.g. wav, mp3, flac, ogg (matches the original or the preview).  |
| `continuation` | string |  | Cursor from a previous call.  |
| `commercial_use` | boolean |  | true keeps only licences that allow commercial use (drops every NC licence). false applies no filter.  |
| `modification_allowed` | boolean |  | true keeps only licences that allow remixing (drops ND licences). false applies no filter.  |

## Details

This API searches openly licensed audio tracks and sound effects across Openverse collections including Freesound, Jamendo, and Wikimedia Commons. It requires a text query or an existing Openverse search URL, with optional filters for licensing permissions, duration ranges, file formats, and source catalogs. Each result provides direct preview links, technical audio metadata, and ready-to-use attribution text.

### Use cases

- Search for CC0-licensed sound effects like whooshes or impacts for video game development.
- Find commercially usable instrumental background music tracks under two minutes for podcast production.
- Filter audio files by specific formats like WAV or FLAC to match high-fidelity editing requirements.
- Retrieve audio assets that allow derivative works and remixing for creative media projects.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openverse/search-audio" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "whoosh"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | array<string> | No | Keep only these categories. Mostly set on Jamendo music; most Freesound sound effects are uncategorised, so prefer source: freesound for sound effects. |
| `commercial_use` | boolean | No | true keeps only licences that allow commercial use (drops every NC licence). false applies no filter. |
| `continuation` | string | No | Cursor from a previous call. |
| `extension` | array<string> | No | Keep only these file types, e.g. wav, mp3, flac, ogg (matches the original or the preview). |
| `length` | array<string> | No | Keep only these lengths: shortest (under 30 s), short (30 s to 2 min), medium (2 to 10 min), long (over 10 min). |
| `license` | array<string> | No | Keep only these licences. |
| `limit` | number | No | Results per page; default 10. Anonymous access allows at most 20. |
| `modification_allowed` | boolean | No | true keeps only licences that allow remixing (drops ND licences). false applies no filter. |
| `query` | string | No | Words to search titles, tags and descriptions, e.g. rain on window. |
| `source` | array<string> | No | Keep only these collections (names from list_sources): freesound for sound effects and samples, jamendo for music, wikimedia_audio for Wikimedia Commons. |
| `url` | string | No | An openverse.org/search/audio?q=... or api.openverse.org/v1/audio/?q=... URL; its q, license, license_type, source, category, length and extension fill any filter not given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "credit": "Made using Openverse; not endorsed or certified by Openverse.",
  "filters": {
    "category": [],
    "extension": [],
    "length": [],
    "license": [],
    "license_type": [],
    "source": []
  },
  "observed_at_ms": 1798478152993,
  "page": 1,
  "page_count": 24,
  "page_size": 10,
  "query": "whoosh",
  "results": [
    {
      "attribution": "\"Deep Whoosh #1\" by Kinoton is marked with CC0 1.0. To view the terms, visit https://creativecommons.org/publicdomain/zero/1.0/.",
      "audio_set": {
        "title": "Transitions",
        "url": "https://freesound.org/apiv2/packs/19970/"
      },
      "bit_rate": 128000,
      "category": null,
      "creator": {
        "name": "Kinoton",
        "url": "https://freesound.org/people/Kinoton"
      },
      "download_url": null,
      "duration_seconds": 3.16,
      "filesize_bytes": 69196,
      "format": "mp3",
      "genres": [],
      "id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783",
      "indexed_at": "2024-05-21T15:00:07.873258Z",
      "license": {
        "attribution_required": false,
        "code": "cc0",
        "commercial_use": true,
        "modification_allowed": true,
        "name": "CC0 1.0",
        "url": "https://creativecommons.org/publicdomain/zero/1.0/",
        "version": "1.0"
      },
      "mature": false,
      "openverse_url": "https://openverse.org/audio/eab8a6e2-0ac8-4615-9e0d-ebde30523783",
      "original": {
        "bit_rate": null,
        "filesize_bytes": 841236,
        "format": "wav",
        "sample_rate": 44100
      },
      "page_url": "https://freesound.org/people/Kinoton/sounds/351256",
      "preview_url": "https://cdn.freesound.org/previews/351/351256_2247456-hq.mp3",
      "provider": "freesound",
      "sample_rate": null,
      "source": "freesound",
      "tags": [
        "air"
      ],
      "title": "Deep Whoosh #1"
    }
  ],
  "source_url": "https://api.openverse.org/v1/audio/?q=whoosh&page_size=10",
  "total": 240,
  "total_capped": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | The unique UUID identifying the audio record in Openverse. |
| `results[].title` | The title or display name of the audio track. |
| `results[].attribution` | The preformatted plain text attribution string including author name and license details. |
| `results[].duration_seconds` | The total runtime of the audio file expressed in seconds. |
| `results[].license.code` | The short identifier for the license, such as 'cc0' or 'by'. |
| `results[].license.commercial_use` | A boolean indicating whether the asset's license allows commercial use without restrictions. |
| `results[].preview_url` | A direct URL to a playable MP3 audio stream for previews. |
| `results[].original.sample_rate` | The audio sampling rate of the original source file in Hertz (Hz). |
| `results[].original.filesize_bytes` | The storage size of the original uncompressed or source file in bytes. |
| `total` | The total number of matching items found, capped at a maximum of 240 for anonymous access. |

### Notes

- Anonymous access caps pagination at 20 results per page (`limit`) and a depth of 240 total items.
- Source identifiers like `freesound` or `jamendo` can be verified using the [openverse/list-sources](list-sources.md) API.
- To retrieve a single track by its ID or find related media, use [openverse/get-audio](get-audio.md) or [openverse/related-audio](related-audio.md).
- Duration filtering (`length`) accepts predefined bucket names: `shortest` (under 30s), `short` (30s to 2 min), `medium` (2 to 10 min), and `long` (over 10 min).
- Data comes from Openverse and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openverse/search-audio.json`](../../../catalog/models/openverse/search-audio.json) · Store page: https://www.sandbase.ai/model/openverse/search-audio
