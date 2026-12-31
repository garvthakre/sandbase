# NetEase Cloud Music Artist Videos API: pricing, parameters and code examples

`netease-music/artist-mvs` · data API · NetEase Cloud Music · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/netease-cloud-music.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=netease-music%2Fartist-mvs#inspect)

**Price:** $0.045 per run in this example (actual price may vary) · **Modes:** sync

List music videos released by a NetEase Cloud Music artist using their artist ID or profile link.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=netease-music%2Fartist-mvs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=netease-music%2Fartist-mvs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "netease-music/artist-mvs", "artist_id": "3684"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('netease-music/artist-mvs', {'artist_id': '3684'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("netease-music/artist-mvs", {
  "artist_id": "3684"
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
	result, err := c.Run(ctx, "netease-music/artist-mvs", sandbase.Params{
		"artist_id": "3684",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/netease-music/artist-mvs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `artist_id` | string | yes | NetEase Cloud Music artist ID, such as 6452, or the artist's link.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the same filters. Each page is one call, and the last page has no next_page_token.  |

## Details

This endpoint returns music videos for a specific artist on NetEase Cloud Music, including view counts, runtimes, and release dates. It requires an artist identifier or URL and supports cursor-based pagination with up to 30 items per page.

### Use cases

- Track video performance metrics such as play counts for an artist's catalog.
- Index music video release histories and metadata for music discography databases.
- Monitor newly released music videos from targeted musicians.
- Retrieve thumbnail cover art and direct video links for music discovery platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/netease-music/artist-mvs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"artist_id": "3684"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `artist_id` | string | Yes | NetEase Cloud Music artist ID, such as 6452, or the artist's link. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the same filters. Each page is one call, and the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "artist_mvs",
  "count": 30,
  "next_page_token": "pt1.98I80PWSUI0s1TDi1MhWDzwSE4n9rsz5kjiOpeLXqnJcHuEu7d6hBADUG2l_BQh0jP9qrmoTUz8dKb2cWBDpgUentGFMukAIAT0182Ncr4KmHLJcqm3mMkCw1cvBqgwi-V-olf2d6Evk5tRhQa2tPatD6...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "netease_music",
  "results": [
    {
      "artist_id": "3684",
      "artist_name": "林俊杰",
      "collected_at": "2026-12-27T09:05:10+00:00",
      "cover_url": "https://p1.music.126.net/cWWvSjq2HIj2CgiEJsqo2g==/109951172814173868.jpg",
      "duration_sec": "272",
      "duration_seconds": "272",
      "id": "34734028",
      "platform": "netease_music",
      "play_count": 623338,
      "published_at": "2026-02-28T00:00:00+00:00",
      "rank": 1,
      "title": "我对缘分小心翼翼 (影视剧《逐玉》主題曲)",
      "url": "https://music.163.com/#/mv?id=34734028"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | The unique identifier of the music video. |
| `results[].title` | The title of the music video. |
| `results[].artist_name` | The name of the artist associated with the video. |
| `results[].play_count` | The total number of views recorded for the video. |
| `results[].duration_seconds` | The length of the music video in seconds. |
| `results[].published_at` | The timestamp when the video was released on the platform. |
| `results[].cover_url` | The direct image link for the video thumbnail. |
| `results[].url` | The public link to the video page on NetEase Cloud Music. |
| `next_page_token` | The pagination token used to fetch the subsequent page of results. |

### Notes

- Pass the NetEase Cloud Music artist ID or full artist URL in artist_id.
- Omit page_token on the initial request, then pass the returned next_page_token to fetch the next page.
- Each request returns up to 30 music videos per page, and the final page omits next_page_token.

### Pricing

$0.045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/netease-music/artist-mvs.json`](../../../catalog/models/netease-music/artist-mvs.json) · Store page: https://www.sandbase.ai/model/netease-music/artist-mvs
