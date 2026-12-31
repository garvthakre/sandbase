# BigSoundBank Sound Details API: pricing, parameters and code examples

`bigsoundbank/get-sound` · data API · BigSoundBank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bigsoundbank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bigsoundbank%2Fget-sound#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_sounds, or with a pasted bigsoundbank.com sound URL, when you need the download links, the creator and recording details, or proof of the licence.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bigsoundbank%2Fget-sound#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bigsoundbank%2Fget-sound#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bigsoundbank/get-sound", "id": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bigsoundbank/get-sound', {'id': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bigsoundbank/get-sound", {
  "id": 1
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
	result, err := c.Run(ctx, "bigsoundbank/get-sound", sandbase.Params{
		"id": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bigsoundbank/get-sound` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Sound number, e.g. 1 for Dial Phone #1.  |
| `url` | string |  | A sound page URL: bigsoundbank.com/<name>-s<number>.html, /s<number>.html, or the older /sound-<number>-... and /detail-<number>-... forms.  |

## Details

The BigSoundBank Get Sound API retrieves metadata, technical specifications, and direct audio download links for a single sound effect. It accepts either a numeric sound identifier or a BigSoundBank web page URL. The returned data includes audio properties, Universal Category System (UCS) codes, creator attribution, and file URLs across formats such as WAV, AIFF, and MP3.

### Use cases

- Retrieve direct download URLs for audio formats like WAV, AIFF, and MP3 after identifying a track.
- Inspect technical audio properties such as sample rate, bit depth, channel configuration, and duration before importing assets.
- Extract pre-formatted attribution text and license verification details for copyright compliance.
- Fetch category classifications and descriptive tags to catalog external sound assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bigsoundbank/get-sound" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Sound number, e.g. 1 for Dial Phone #1. |
| `url` | string | No | A sound page URL: bigsoundbank.com/<name>-s<number>.html, /s<number>.html, or the older /sound-<number>-... and /detail-<number>-... forms. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "\"Dial Phone #1\" by Joseph SARDIN, BigSoundBank.com (https://bigsoundbank.com/dial-phone-s0001.html), CC0 1.0",
  "bit_depth": 16,
  "categories": [
    {
      "code": "COMTelph",
      "name": "Communications / Telephone"
    }
  ],
  "channels": "Monophonic",
  "conditions": "Studio",
  "creator": {
    "name": "Joseph SARDIN",
    "url": "https://josephsardin.fr/"
  },
  "description": "Old phone: ring (x3), stall (x1), hangup (x1).",
  "disposition": null,
  "download_url": "https://bigsoundbank.com/UPLOAD/bwf-en/0001.wav",
  "downloads": [
    {
      "format": "wav",
      "mime_type": "audio/wav",
      "size_bytes": 2347090,
      "url": "https://bigsoundbank.com/UPLOAD/bwf-en/0001.wav"
    }
  ],
  "duration_seconds": 27,
  "equipment": null,
  "format": "wav",
  "id": 1,
  "license": {
    "attribution_required": false,
    "code": "CC0-1.0",
    "commercial_use": true,
    "label": "CC0 (public domain): Free and royalty-free",
    "name": "Creative Commons CC0 1.0 Universal (also offered as WTFPL or a public domain dedication)",
    "terms_url": "https://bigsoundbank.com/licenses.html",
    "url": "https://creativecommons.org/publicdomain/zero/1.0/"
  },
  "observed_at_ms": 1798478153075,
  "page_url": "https://bigsoundbank.com/dial-phone-s0001.html",
  "preview_url": "https://bigsoundbank.com/UPLOAD/mp3/0001.mp3",
  "published_at": "2006-03-15T08:00:00+01:00",
  "rating": {
    "best": 10,
    "count": 475,
    "value": 6.5
  },
  "realism": "Realistic",
  "sample_rate": 44100,
  "sound_type": "Alone sound",
  "source_url": "https://bigsoundbank.com/s0001.html",
  "tags": [
    "dial"
  ],
  "title": "Dial Phone #1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the sound. |
| `title` | The title of the sound effect. |
| `duration_seconds` | Total duration of the recording in seconds. |
| `sample_rate` | The audio sampling rate expressed in Hertz (Hz). |
| `bit_depth` | The bit resolution of the master audio file as an integer. |
| `channels` | The audio channel layout, such as Monophonic or Stereo. |
| `attribution` | A ready-to-use credit string containing the title, creator, URL, and license. |
| `license.code` | The standard license identifier, such as CC0-1.0. |
| `downloads[]` | An array of available downloadable audio files, including format name, MIME type, file size in bytes, and direct file URL. |
| `categories[].code` | The Universal Category System (UCS) code assigned to the sound. |

### Notes

- You must supply either the sound's numeric 'id' or a valid sound 'url' matching formats like 'bigsoundbank.com/<name>-s<number>.html'.
- To look up sound IDs by keyword or category before calling this endpoint, use [bigsoundbank/search-sounds](search-sounds.md).
- Optional metadata attributes like 'equipment' and 'disposition' return as null when not provided on the original sound entry.
- Data comes from BigSoundBank and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bigsoundbank/get-sound.json`](../../../catalog/models/bigsoundbank/get-sound.json) · Store page: https://www.sandbase.ai/model/bigsoundbank/get-sound
