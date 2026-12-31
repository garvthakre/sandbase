# Openverse Audio Details API: pricing, parameters and code examples

`openverse/get-audio` · data API · Openverse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openverse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openverse%2Fget-audio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check the licence and attribution of a chosen sound before using it, or get its playable URL and source page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Fget-audio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Fget-audio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openverse/get-audio", "id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openverse/get-audio', {'id': 'eab8a6e2-0ac8-4615-9e0d-ebde30523783'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openverse/get-audio", {
  "id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783"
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
	result, err := c.Run(ctx, "openverse/get-audio", sandbase.Params{
		"id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openverse/get-audio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Openverse audio UUID, e.g. eab8a6e2-0ac8-4615-9e0d-ebde30523783.  |
| `url` | string |  | An openverse.org/audio/<id> page or api.openverse.org/v1/audio/<id>/ URL, used when id is absent.  |

## Details

This API returns metadata for a single Openverse audio item, including license terms, attribution text, technical specifications, and preview links. It requires either an Openverse audio UUID in the `id` field or a full audio URL in the `url` field.

### Use cases

- Verify commercial use and modification permissions before using a sound effect in a project.
- Generate accurate attribution strings and license deed links for public-facing media players.
- Retrieve streamable MP3 preview URLs to play audio directly in an application.
- Inspect original file specifications such as sample rate, bit rate, format, and file size.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openverse/get-audio" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Openverse audio UUID, e.g. eab8a6e2-0ac8-4615-9e0d-ebde30523783. |
| `url` | string | No | An openverse.org/audio/<id> page or api.openverse.org/v1/audio/<id>/ URL, used when id is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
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
  "credit": "Made using Openverse; not endorsed or certified by Openverse.",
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
  "observed_at_ms": 1798478151272,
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
  "source_url": "https://api.openverse.org/v1/audio/eab8a6e2-0ac8-4615-9e0d-ebde30523783/",
  "tags": [
    "air"
  ],
  "title": "Deep Whoosh #1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Title of the audio track. |
| `attribution` | Complete plain-text attribution string including title, creator, license, and terms URL. |
| `license.commercial_use` | Boolean indicating whether the license allows commercial use. |
| `license.modification_allowed` | Boolean indicating whether derivative works and modifications are allowed. |
| `duration_seconds` | Runtime of the audio track in seconds. |
| `filesize_bytes` | Size of the processed audio file in bytes. |
| `preview_url` | Direct URL for streaming or previewing the audio track. |
| `page_url` | URL to the audio item's landing page on the original provider website. |
| `original.format` | File format of the original uploaded audio asset prior to processing, such as 'wav'. |

### Notes

- Provide either `id` as an Openverse UUID or `url` as an Openverse page or API link; `url` is only read if `id` is omitted.
- This endpoint returns audio metadata and preview links; it does not serve or download raw audio files directly.
- To discover audio tracks and obtain their UUIDs, query [openverse/search-audio](search-audio.md).
- Data comes from Openverse and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openverse/get-audio.json`](../../../catalog/models/openverse/get-audio.json) · Store page: https://www.sandbase.ai/model/openverse/get-audio
