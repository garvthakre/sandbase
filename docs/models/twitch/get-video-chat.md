# Twitch Video Chat Replay API: pricing, parameters and code examples

`twitch/get-video-chat` · data API · Twitch · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitch.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitch%2Fget-video-chat#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read what chat said at a moment of an archived broadcast, or to walk the whole replay offset by offset.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-video-chat#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitch%2Fget-video-chat#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitch/get-video-chat", "video_id": "2969406777"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitch/get-video-chat', {'video_id': '2969406777'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitch/get-video-chat", {
  "video_id": "2969406777"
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
	result, err := c.Run(ctx, "twitch/get-video-chat", sandbase.Params{
		"video_id": "2969406777",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitch/get-video-chat` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `video_id` | string | yes | Numeric video (VOD) id, as in `www.twitch.tv/videos/<id>`. Pattern: ^[0-9]{1,20}$.  |
| `offset_seconds` | number |  | Seconds into the video to start from.  |

## Details

This API retrieves recorded chat replay messages for an archived Twitch VOD around a specified timestamp. It requires a numeric video ID and an offset in seconds into the broadcast. Responses include individual comments, user identifiers, badge metadata, and timestamps for pagination.

### Use cases

- Displaying synchronized chat commentary alongside an embedded Twitch VOD playback.
- Analyzing audience sentiment or chat activity spikes during key moments of a broadcast.
- Exporting full historical chat logs of an archived stream by iterating through successive offsets.
- Identifying active viewers, VIPs, or subscribers interacting at specific points during a broadcast.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitch/get-video-chat" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"offset_seconds": 600, "video_id": "2969406777"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset_seconds` | number | No | Seconds into the video to start from. |
| `video_id` | string | Yes | Numeric video (VOD) id, as in `www.twitch.tv/videos/<id>`. Pattern: ^[0-9]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comments": [
    {
      "badges": [
        {
          "set_id": "vip",
          "version": "1"
        }
      ],
      "color": "#FF7F50",
      "commenter": {
        "display_name": "sYnceDez",
        "id": "27873693",
        "login": "syncedez"
      },
      "created_at": "2026-12-26T16:45:53.809Z",
      "emotes": [],
      "id": "b0a57ffd-3c92-4d5c-ab23-41a1052f238c",
      "offset_seconds": 519,
      "text": "so its like kinda rare to get"
    }
  ],
  "count": 59,
  "first_offset_seconds": 519,
  "has_more": true,
  "last_offset_seconds": 722,
  "next_offset_seconds": 723,
  "observed_at_ms": 1798333356073,
  "offset_seconds": 600,
  "source": "twitch.tv",
  "video_id": "2969406777",
  "video_url": "https://www.twitch.tv/videos/2969406777"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comments[].id` | Unique UUID identifying the individual chat comment. |
| `comments[].offset_seconds` | Timestamp in seconds from the start of the video when the comment was posted. |
| `comments[].text` | The plain text body of the chat message. |
| `comments[].commenter.id` | Unique numeric Twitch user ID of the commenter. |
| `comments[].badges[].set_id` | Identifier for the badge type displayed next to the username, such as 'vip' or 'partner'. |
| `comments[].color` | Hex color code assigned to the commenter's username. |
| `has_more` | Boolean indicating whether additional chat replay comments exist beyond the current window. |
| `next_offset_seconds` | The offset in seconds to supply in the next request's offset_seconds field to continue reading comments. |
| `count` | Total number of chat comments returned in the current response. |

### Notes

- Paginate by taking the returned `next_offset_seconds` value and passing it as `offset_seconds` in the subsequent request while `has_more` is true.
- The `video_id` must be a numeric string matching the Twitch VOD ID, up to 20 digits long.
- You can look up broadcast details and metadata using [twitch/get-video](get-video.md) or locate stream archives with [twitch/list-channel-videos](list-channel-videos.md).
- Data comes from Twitch and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitch/get-video-chat.json`](../../../catalog/models/twitch/get-video-chat.json) · Store page: https://www.sandbase.ai/model/twitch/get-video-chat
