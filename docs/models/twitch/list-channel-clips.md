# Twitch Channel Clips API: pricing, parameters and code examples

`twitch/list-channel-clips` · data API · Twitch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitch%2Flist-channel-clips#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find notable moments of a channel; chain slug into get_clip for playable MP4 URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Flist-channel-clips#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Flist-channel-clips#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitch/list-channel-clips", "login": "shroud"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitch/list-channel-clips', {'login': 'shroud'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitch/list-channel-clips", {
  "login": "shroud"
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
	result, err := c.Run(ctx, "twitch/list-channel-clips", sandbase.Params{
		"login": "shroud",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitch/list-channel-clips` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `login` | string | yes | Channel login (handle), case-insensitive; `www.twitch.tv/<login>`. Pattern: ^[A-Za-z0-9_]{1,25}$.  |
| `period` | string |  | Period.  |

## Details

Returns the most viewed clips for a specified Twitch channel filtered by time period. It requires the channel's login handle and accepts parameters for limiting result counts and selecting the time range.

### Use cases

- Identify top-performing highlights from a channel's broadcasts over the past week or month.
- Retrieve clip slugs to fetch direct MP4 download links using the [twitch/get-clip](get-clip.md) API.
- Map clips back to their exact timestamps within source VODs using video IDs and offsets.
- Monitor which games or categories generate the highest viewer engagement for a creator.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitch/list-channel-clips" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "login": "shroud", "period": "LAST_WEEK"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `login` | string | Yes | Channel login (handle), case-insensitive; `www.twitch.tv/<login>`. Pattern: ^[A-Za-z0-9_]{1,25}$. |
| `period` | string | No | Period. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel": {
    "display_name": "shroud",
    "id": "37402112",
    "login": "shroud",
    "url": "https://www.twitch.tv/shroud"
  },
  "clips": [
    {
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
      "language": "EN",
      "slug": "FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz",
      "thumbnail_url": "https://static-cdn.jtvnw.net/twitch-video-assets/twitch-vap-video-assets-prod-us-west-2/29e03e34-5c89-4bd9-a8a3-13df0bd9e7cd/landscape/thumb/thumb-0000000000...",
      "title": "shroud I have a date Yeah I said it",
      "url": "https://www.twitch.tv/shroud/clip/FrigidJollyStaplePJSalt-ixRiIMFH5WfmP8wz",
      "video_id": "2961366086",
      "video_offset_seconds": 12709,
      "view_count": 96
    }
  ],
  "count": 5,
  "has_more": true,
  "observed_at_ms": 1798333358947,
  "period": "LAST_WEEK",
  "source": "twitch.tv"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channel.id` | The unique numeric ID of the queried Twitch channel as a string. |
| `clips[].slug` | The unique string identifier used in the clip's Twitch URL. |
| `clips[].created_at` | The creation timestamp of the clip in ISO 8601 format. |
| `clips[].duration_seconds` | The total playback length of the clip in seconds. |
| `clips[].view_count` | The total number of views the clip has received. |
| `clips[].curator.login` | The Twitch username of the user who created the clip. |
| `clips[].game.display_name` | The name of the category or game broadcast when the clip was captured, or null if unset. |
| `clips[].video_id` | The unique ID of the source broadcast VOD where the clip originated. |
| `clips[].video_offset_seconds` | The timestamp offset in seconds from the start of the source VOD to the beginning of the clip. |
| `has_more` | Boolean flag indicating whether additional clips exist beyond the current response. |

### Notes

- The `login` parameter must match the channel handle format (1 to 25 characters, alphanumeric and underscores).
- Results return up to 100 clips on a single page, and deeper pages cannot be queried.
- To obtain playable MP4 stream URLs for retrieved items, pass `clips[].slug` into [twitch/get-clip](get-clip.md).
- Data comes from Twitch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitch/list-channel-clips.json`](../../../catalog/models/twitch/list-channel-clips.json) · Store page: https://www.sandbase.ai/model/twitch/list-channel-clips
