# Vimeo Get Video Transcript API: pricing, parameters and code examples

`vimeo/get-video-transcript` · data API · Vimeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vimeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vimeo%2Fget-video-transcript#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need what is said in a Vimeo video: a transcript, captions or subtitles, optionally in a specific language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Fget-video-transcript#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vimeo%2Fget-video-transcript#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vimeo/get-video-transcript", "video_id": "76979871"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vimeo/get-video-transcript', {'video_id': '76979871'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vimeo/get-video-transcript", {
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
	result, err := c.Run(ctx, "vimeo/get-video-transcript", sandbase.Params{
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

Same call via the path form: `POST /v1/api/vimeo/get-video-transcript` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `language` | string |  | Text track language code as Vimeo labels it (en, de, es, fr, en-x-autogen for auto-generated English). Case-insensitive; a bare primary language (en) also matches regional and autogen variants when no exact track…  |
| `video_id` | string | yes | Numeric Vimeo video id (e.g. 76979871) or a vimeo.com / player.vimeo.com video URL containing it.  |

## Details

The Vimeo Get Video Transcript API returns the full transcript and timestamped cue segments for a public Vimeo video, alongside track metadata and details about alternative available language tracks. It requires a numeric video ID or Vimeo video URL, and optionally accepts a language code to target a specific text track.

### Use cases

- Extract full plain text transcripts to index Vimeo video content for full-text search engines.
- Display synchronized captions or subtitles alongside an embedded video player using millisecond-accurate cue timing.
- Fetch dialogue transcripts to generate automated text summaries, chapters, or show notes using language models.
- Check available subtitle tracks and parse translations into specific target languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vimeo/get-video-transcript" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"video_id": "76979871"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Text track language code as Vimeo labels it (en, de, es, fr, en-x-autogen for auto-generated English). Case-insensitive; a bare primary language (en) also matches regional and autogen variants when no exact track exists. Omitted: the player's default track, else the first track. |
| `video_id` | string | Yes | Numeric Vimeo video id (e.g. 76979871) or a vimeo.com / player.vimeo.com video URL containing it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_tracks": [
    {
      "default": false,
      "id": "170",
      "kind": "subtitles",
      "label": "Deutsch",
      "language": "de",
      "provenance": "user_uploaded"
    }
  ],
  "country": "US",
  "cue_count": 14,
  "cues": [
    {
      "end_ms": 8043,
      "start_ms": 5237,
      "text": "Here at Vimeo, there's always one thing on our minds:"
    }
  ],
  "duration_seconds": 62,
  "observed_at_ms": 1798437323447,
  "owner": {
    "name": "Vimeo",
    "url": "",
    "user_id": "152184"
  },
  "text": "Here at Vimeo, there's always one thing on our minds: how to make your videos look amazing, wherever they appear. The quality of our player was already the b...",
  "title": "The New Vimeo Player (You Know, For Videos)",
  "track": {
    "default": true,
    "id": "140662",
    "kind": "subtitles",
    "label": "English",
    "language": "en",
    "provenance": "user_uploaded"
  },
  "url": "https://vimeo.com/76979871",
  "video_id": "76979871"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `video_id` | The numeric ID of the Vimeo video as a string. |
| `text` | The complete joined transcript of the video as plain text. |
| `cue_count` | The total number of timed subtitle or caption segments parsed from the track. |
| `cues[].start_ms` | The start time of the caption cue, represented in milliseconds from the start of the video. |
| `cues[].end_ms` | The end time of the caption cue, represented in milliseconds from the start of the video. |
| `cues[].text` | The text spoken during the cue segment with formatting tags removed. |
| `track.language` | The language code of the selected track (such as 'en' or 'de'). |
| `track.provenance` | The origin of the transcript track, such as 'user_uploaded' or 'ai_generated'. |
| `available_tracks[].label` | The display name for another available text track on the video. |
| `duration_seconds` | The total runtime of the video in seconds. |

### Notes

- The video_id parameter accepts either a bare numeric identifier (such as '76979871') or a standard vimeo.com/player.vimeo.com URL.
- When the language parameter is omitted, the API defaults to the player's primary track or the first track found; you can discover all languages upfront using [vimeo/list-video-text-tracks](list-video-text-tracks.md).
- Videos with no text tracks return a successful response with an empty cues array and cue_count of 0, whereas private or embed-restricted videos return a not_found error.
- Data comes from Vimeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vimeo/get-video-transcript.json`](../../../catalog/models/vimeo/get-video-transcript.json) · Store page: https://www.sandbase.ai/model/vimeo/get-video-transcript
