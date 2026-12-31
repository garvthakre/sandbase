# Internet Archive Audio Details API: pricing, parameters and code examples

`internet-archive/get-audio` · data API · Internet Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/internet-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=internet-archive%2Fget-audio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_audio, or for a pasted archive.org/details/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fget-audio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fget-audio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "internet-archive/get-audio", "identifier": "aporee_11681_13735"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('internet-archive/get-audio', {'identifier': 'aporee_11681_13735'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("internet-archive/get-audio", {
  "identifier": "aporee_11681_13735"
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
	result, err := c.Run(ctx, "internet-archive/get-audio", sandbase.Params{
		"identifier": "aporee_11681_13735",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/internet-archive/get-audio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An archive.org/details/ID, /download/ID/..., /embed/ID or /metadata/ID URL, used when identifier is absent.  |
| `identifier` | string |  | archive.org item identifier, e.g. aporee_11681_13735.  |

## Details

This API retrieves detailed metadata and downloadable file links for a single Internet Archive audio item. It accepts either an item identifier or a standard archive.org URL such as a details, download, embed, or metadata link. The response includes audio file formats, durations, embed URLs, and license terms.

### Use cases

- Fetch direct MP3, OGG, or FLAC download links for a specific recording found via search.
- Verify the declared copyright license and attribution text before reusing audio material.
- Extract geographical coordinates and location names from field recordings like Radio Aporee items.
- Embed the official Internet Archive web player for a given recording into another application.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/internet-archive/get-audio" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "aporee_11681_13735"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `identifier` | string | No | archive.org item identifier, e.g. aporee_11681_13735. |
| `url` | string | No | An archive.org/details/ID, /download/ID/..., /embed/ID or /metadata/ID URL, used when identifier is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_restricted": false,
  "attribution": "\"aubignan, rain and thunderstorm\" by Frank Schulte, licensed under CC BY-SA 3.0 (http://creativecommons.org/licenses/by-sa/3.0/). Internet Archive: https://a...",
  "audio_file_count": 2,
  "collections": [
    "radio-aporee-maps"
  ],
  "creators": [
    "Frank Schulte"
  ],
  "date": "2011-08-29 17:40:00",
  "description": "After a hot summer week an evening thunderstorm with heavy rain. The sound of the clashing rain and thunder echoing in the valley. Recording 01 of two topogr...",
  "duration_seconds": 485.16,
  "embed_url": "https://archive.org/embed/aporee_11681_13735",
  "files": [
    {
      "derived_from": null,
      "download_allowed": true,
      "download_url": "https://archive.org/download/aporee_11681_13735/AubignanGewitter01.mp3",
      "duration_seconds": 485.16,
      "format": "mp3",
      "format_name": "VBR MP3",
      "name": "AubignanGewitter01.mp3",
      "size_bytes": 15524992,
      "source": "original",
      "title": "Aubignan",
      "track": null
    }
  ],
  "files_truncated": false,
  "identifier": "aporee_11681_13735",
  "item_size_bytes": 21748024,
  "language": null,
  "license": {
    "attribution_required": true,
    "code": "by-sa",
    "commercial_use": true,
    "modification_allowed": true,
    "name": "CC BY-SA 3.0",
    "non_commercial": false,
    "url": "http://creativecommons.org/licenses/by-sa/3.0/",
    "version": "3.0"
  },
  "location": {
    "latitude": 44.0862903595,
    "longitude": 5.03825068474,
    "place": "Chemin de Saint-Just, 84810 Aubignan, France"
  },
  "mediatype": "audio",
  "notice": "Internet Archive (archive.org). Its terms grant access to the collections for scholarship and research purposes only; licences are the uploaders' own declara...",
  "observed_at_ms": 1798333164456,
  "page_url": "https://archive.org/details/aporee_11681_13735",
  "preview_url": "https://archive.org/download/aporee_11681_13735/AubignanGewitter01.mp3",
  "published_at": "2013-02-22 00:14:37",
  "rights": null,
  "source_url": "https://archive.org/metadata/aporee_11681_13735",
  "subjects": [
    "field recording"
  ],
  "title": "aubignan, rain and thunderstorm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `identifier` | The unique Internet Archive item identifier string. |
| `duration_seconds` | Total playback length of the item in seconds as a floating-point number. |
| `embed_url` | Direct URL to the embedded iframe player for the item on archive.org. |
| `files[].format` | Short code for the file format, such as mp3 or ogg. |
| `files[].download_url` | Direct link to download the audio file, or null if the item is restricted to streaming only. |
| `files[].size_bytes` | File size in bytes. |
| `license.code` | Short identifier code for the declared Creative Commons or usage license. |
| `location.latitude` | Geographical latitude coordinate of the recording location when available. |
| `location.longitude` | Geographical longitude coordinate of the recording location when available. |

### Notes

- Provide either `identifier` or `url`; `url` is only evaluated when `identifier` is omitted.
- `files[].download_url` evaluates to null when the item is marked as stream-only or access-restricted.
- Use [internet-archive/search-audio](search-audio.md) to find item identifiers before calling this endpoint.
- Data comes from Internet Archive and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/internet-archive/get-audio.json`](../../../catalog/models/internet-archive/get-audio.json) · Store page: https://www.sandbase.ai/model/internet-archive/get-audio
