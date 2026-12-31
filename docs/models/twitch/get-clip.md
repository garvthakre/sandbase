# Twitch Clip Details API: pricing, parameters and code examples

`twitch/get-clip` · data API · Twitch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitch%2Fget-clip#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a clip slug from list_channel_clips or a pasted twitch.tv/<login>/clip/<slug> or clips.twitch.tv/<slug> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-clip#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-clip#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitch/get-clip", "slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitch/get-clip', {'slug': 'FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitch/get-clip", {
  "slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz"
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
	result, err := c.Run(ctx, "twitch/get-clip", sandbase.Params{
		"slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitch/get-clip` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted clip URL; alternative to the identifier field.  |
| `slug` | string |  | Pattern: ^[A-Za-z0-9_-]{1,120}$.  |

## Details

Returns detailed metadata and downloadable MP4 media streams for an individual Twitch clip. It requires either the unique clip slug string or a full Twitch clip URL. The response includes broadcaster details, curator info, source VOD timestamps, and signed video URLs across multiple quality levels.

### Use cases

- Download a specific resolution MP4 stream for offline video editing or social media repurposing.
- Resolve a pasted clips.twitch.tv URL into structured video metadata and direct media assets.
- Locate the precise timestamp offset in the original stream VOD to provide context for a viral moment.
- Display clip statistics, thumbnail previews, and creator attribution in a community dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitch/get-clip" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Pattern: ^[A-Za-z0-9_-]{1,120}$. |
| `url` | string | No | A pasted clip URL; alternative to the identifier field. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "clip": {
    "broadcaster": {
      "display_name": "shroud",
      "id": "37402112",
      "login": "shroud",
      "url": "https://www.twitch.tv/shroud"
    },
    "created_at": "2026-12-21T21:29:50Z",
    "curator": {
      "display_name": "Metal_Phantom",
      "id": "136814767",
      "login": "metal_phantom",
      "url": "https://www.twitch.tv/metal_phantom"
    },
    "duration_seconds": 57,
    "game": {
      "display_name": "Path of Exile 2",
      "id": "1702520304",
      "slug": "path-of-exile-2",
      "url": "https://www.twitch.tv/directory/category/path-of-exile-2"
    },
    "id": "1546736385",
    "is_featured": false,
    "language": "EN",
    "qualities": [
      {
        "frame_rate": 60,
        "quality": "1080",
        "signed_url": "https://d1ndex63qxojbr.cloudfront.net/nauth/29e03e34-5c89-4bd9-a8a3-13df0bd9e7cd/landscape/h264/1080/index.mp4?sig=521357ae4c807e12809683516d4b025653ac361a&t...",
        "source_url": "https://d1ndex63qxojbr.cloudfront.net/nauth/29e03e34-5c89-4bd9-a8a3-13df0bd9e7cd/landscape/h264/1080/index.mp4"
      }
    ],
    "slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz",
    "thumbnail_url": "https://static-cdn.jtvnw.net/twitch-video-assets/twitch-vap-video-assets-prod-us-west-2/29e03e34-5c89-4bd9-a8a3-13df0bd9e7cd/landscape/thumb/thumb-0000000000...",
    "title": "shroud I have a date Yeah I said it",
    "token_expires_at": "2026-12-27T21:04:54Z",
    "url": "https://www.twitch.tv/shroud/clip/FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz",
    "video_id": "2961366086",
    "video_offset_seconds": 12709,
    "video_title": "dont ask.. haven't played a FPS in 2+months.. this now has an  FPS mode  what am i doing here",
    "view_count": 96
  },
  "observed_at_ms": 1798333495019,
  "source": "twitch.tv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `clip.id` | The unique numeric identifier of the clip as a string. |
| `clip.slug` | The URL-safe string slug identifying the clip. |
| `clip.broadcaster.login` | The Twitch username handle of the channel where the clip was recorded. |
| `clip.curator.login` | The Twitch username handle of the user who captured the clip. |
| `clip.duration_seconds` | The total duration of the clip in seconds. |
| `clip.video_offset_seconds` | The starting point of the clip relative to the start of the source VOD, expressed in seconds. |
| `clip.qualities[].quality` | The video resolution identifier for the stream, such as '1080', '720', or '480'. |
| `clip.qualities[].signed_url` | A temporary, token-authenticated direct link to download or stream the MP4 file. |
| `clip.token_expires_at` | An ISO 8601 UTC timestamp indicating when the playback authorization and signed URLs expire. |
| `clip.view_count` | The total number of views recorded for the clip at the observation time. |

### Notes

- Provide either `slug` (matching regex `^[A-Za-z0-9_-]{1,120}$`) or a full clip `url`; `slug` values can be retrieved using [twitch/list-channel-clips](list-channel-clips.md).
- Each item in `clip.qualities` provides a `signed_url` that becomes invalid after `clip.token_expires_at`.
- If the source broadcast is still available, `clip.video_id` can be used to query full recording details using [twitch/get-video](get-video.md).
- Data comes from Twitch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitch/get-clip.json`](../../../catalog/models/twitch/get-clip.json) · Store page: https://www.sandbase.ai/model/twitch/get-clip
