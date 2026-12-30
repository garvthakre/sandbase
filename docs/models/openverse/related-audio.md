# Openverse Related Audio API: pricing, parameters and code examples

`openverse/related-audio` · data API · Openverse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/openverse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openverse%2Frelated-audio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find similar audio tracks using an Openverse track ID or URL. Retrieve related audio items with licensing permissions, metadata, and preview links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Frelated-audio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openverse%2Frelated-audio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openverse/related-audio", "id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openverse/related-audio', {'id': 'eab8a6e2-0ac8-4615-9e0d-ebde30523783'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openverse/related-audio", {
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
	result, err := c.Run(ctx, "openverse/related-audio", sandbase.Params{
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

Same call via the path form: `POST /v1/api/openverse/related-audio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Openverse audio UUID, e.g. eab8a6e2-0ac8-4615-9e0d-ebde30523783.  |
| `url` | string |  | An openverse.org/audio/<id> page or api.openverse.org/v1/audio/<id>/ URL, used when id is absent.  |

## Details

This API returns a list of audio tracks considered similar to a specified seed track by Openverse. It requires either an Openverse audio UUID or a full Openverse audio URL. Results include track metadata, source URLs, licensing permissions, and streamable preview links.

### Use cases

- Find variations of sound effects from the same audio pack or matching tags.
- Recommend similar audio tracks to users browsing an audio detail page.
- Retrieve alternative CC0 or CC-BY licensed audio options when a selected track does not fit.
- Discover related audio from the same creator or source provider.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openverse/related-audio" \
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
  "count": 10,
  "credit": "Made using Openverse; not endorsed or certified by Openverse.",
  "id": "eab8a6e2-0ac8-4615-9e0d-ebde30523783",
  "observed_at_ms": 1798478151598,
  "results": [
    {
      "attribution": "\"Sfx Whoosh Deep Vent 1 6\" by Sheyvan is marked with CC0 1.0. To view the terms, visit https://creativecommons.org/publicdomain/zero/1.0/.",
      "audio_set": {
        "title": "Whoosh",
        "url": "https://freesound.org/apiv2/packs/31928/"
      },
      "bit_rate": 128000,
      "category": null,
      "creator": {
        "name": "Sheyvan",
        "url": "https://freesound.org/people/Sheyvan"
      },
      "download_url": null,
      "duration_seconds": 3.29,
      "filesize_bytes": 74400,
      "format": "mp3",
      "genres": [],
      "id": "567ae2a8-e650-47fc-a6d1-a8f593393335",
      "indexed_at": "2022-06-01T12:00:12.608809Z",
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
      "openverse_url": "https://openverse.org/audio/567ae2a8-e650-47fc-a6d1-a8f593393335",
      "original": {
        "bit_rate": null,
        "filesize_bytes": 475226,
        "format": "wav",
        "sample_rate": 48000
      },
      "page_url": "https://freesound.org/people/Sheyvan/sounds/569428",
      "preview_url": "https://cdn.freesound.org/previews/569/569428_3248005-hq.mp3",
      "provider": "freesound",
      "sample_rate": null,
      "source": "freesound",
      "tags": [
        "Vent"
      ],
      "title": "Sfx Whoosh Deep Vent 1 6"
    }
  ],
  "source_url": "https://api.openverse.org/v1/audio/eab8a6e2-0ac8-4615-9e0d-ebde30523783/related/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of related audio items returned in the response. |
| `id` | The Openverse UUID of the input audio track used to query for related items. |
| `results[].id` | The unique Openverse UUID assigned to the related audio track. |
| `results[].title` | The title of the related audio track. |
| `results[].duration_seconds` | The total duration of the audio clip in seconds. |
| `results[].preview_url` | A direct URL to stream an MP3 audio preview. |
| `results[].license.code` | The Creative Commons license short code, such as 'cc0' or 'by'. |
| `results[].attribution` | The full formatted attribution text required when using the track under its license. |
| `results[].audio_set.title` | The name of the audio pack, collection, or album the sound belongs to. |
| `results[].original.filesize_bytes` | The size of the original source audio file in bytes. |

### Notes

- Provide either `id` as an Openverse UUID or `url` pointing to an Openverse audio page or API endpoint; `url` is only evaluated when `id` is omitted.
- The endpoint typically returns about 10 related items and does not support pagination parameters.
- Each item in `results` shares the same schema returned by [openverse/search-audio](search-audio.md), and individual track details can be looked up with [openverse/get-audio](get-audio.md).
- Data comes from Openverse and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openverse/related-audio.json`](../../../catalog/models/openverse/related-audio.json) · Store page: https://www.sandbase.ai/model/openverse/related-audio
