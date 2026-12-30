# Vimeo List Video Text Tracks API: pricing, parameters and code examples

`vimeo/list-video-text-tracks` · data API · Vimeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vimeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vimeo%2Flist-video-text-tracks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You want to know which languages a Vimeo video is captioned in, or whether its captions are human-made or auto-generated, before fetching a transcript.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Flist-video-text-tracks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Flist-video-text-tracks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vimeo/list-video-text-tracks", "video_id": "76979871"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vimeo/list-video-text-tracks', {'video_id': '76979871'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vimeo/list-video-text-tracks", {
  "video_id": "76979871"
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
	result, err := c.Run(ctx, "vimeo/list-video-text-tracks", sandbase.Params{
		"video_id": "76979871",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vimeo/list-video-text-tracks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `video_id` | string | yes | Numeric Vimeo video id or a vimeo.com / player.vimeo.com video URL containing it.  |

## Details

This API lists all available subtitle and caption tracks for a specific public Vimeo video, including their language, track type, and whether they were uploaded or AI-generated. It also returns core video metadata such as title, duration, and owner details. The endpoint requires a single Vimeo video ID or full video URL.

### Use cases

- Check which subtitle languages are available for a video before requesting a full transcript.
- Identify whether a video has human-uploaded captions or relies on auto-generated tracks.
- Retrieve the track ID needed to download specific subtitle content.
- Inspect general video metadata like duration and owner information alongside caption availability.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vimeo/list-video-text-tracks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video_id": "76979871"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `video_id` | string | Yes | Numeric Vimeo video id or a vimeo.com / player.vimeo.com video URL containing it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "duration_seconds": 62,
  "observed_at_ms": 1798437317091,
  "owner": {
    "name": "Vimeo",
    "url": "https://vimeo.com/staff",
    "user_id": "152184"
  },
  "title": "The New Vimeo Player (You Know, For Videos)",
  "track_count": 4,
  "tracks": [
    {
      "default": false,
      "id": "170",
      "kind": "subtitles",
      "label": "Deutsch",
      "language": "de",
      "provenance": "user_uploaded"
    }
  ],
  "url": "https://vimeo.com/76979871",
  "video_id": "76979871"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `video_id` | The unique numeric identifier of the Vimeo video as a string. |
| `title` | The title of the video. |
| `duration_seconds` | The total runtime of the video measured in seconds. |
| `owner.name` | The display name of the user or channel that uploaded the video. |
| `track_count` | The total number of text tracks available for this video. |
| `tracks[].id` | The unique identifier string for the specific text track. |
| `tracks[].language` | The two-letter language code for the subtitle or caption track, such as "en" or "de". |
| `tracks[].kind` | The category of the text track, such as "subtitles" or "captions". |
| `tracks[].provenance` | The origin of the track, indicating whether it is "user_uploaded" or "ai_generated". |
| `tracks[].default` | Boolean flag indicating whether this track is loaded by default in the player. |

### Notes

- Accepts either a raw numeric video ID or a standard Vimeo / player URL containing the ID.
- Videos with no subtitles or captions return an empty `tracks` array rather than an error.
- Videos with embed domain restrictions or unknown IDs return a non-retryable `not_found` error.
- This endpoint returns track metadata rather than raw file downloads; call [vimeo/get-video-transcript](get-video-transcript.md) to retrieve the actual transcript content.
- Data comes from Vimeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vimeo/list-video-text-tracks.json`](../../../catalog/models/vimeo/list-video-text-tracks.json) · Store page: https://www.sandbase.ai/model/vimeo/list-video-text-tracks
