# LottieFiles Search Animations API: pricing, parameters and code examples

`lottiefiles/search-animations` · data API · LottieFiles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lottiefiles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lottiefiles%2Fsearch-animations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding free Lottie JSON/dotLottie animations, preview GIFs, and creator metadata by topic or UI state.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Fsearch-animations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Fsearch-animations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lottiefiles/search-animations", "query": "loading"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lottiefiles/search-animations', {'query': 'loading'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lottiefiles/search-animations", {
  "query": "loading"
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
	result, err := c.Run(ctx, "lottiefiles/search-animations", sandbase.Params{
		"query": "loading",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lottiefiles/search-animations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of animations to return (default 20, max 50).  |
| `query` | string | yes | Search keywords (e.g. 'loading', 'confetti', 'success').  |
| `cursor` | string |  | Pagination cursor from a previous response's continuation.next_cursor.  |

## Details

This API searches public Lottie animations by keyword and returns matching asset records with pagination metadata. Each result includes download links for raw JSON and dotLottie files, media previews, playback specifications, and creator details. Requests require a search query and accept optional parameters for result limits and pagination cursors.

### Use cases

- Dynamically retrieve and display UI state animations such as loading spinners or success checks.
- Render preview GIFs and thumbnail images inside a digital asset manager or design tool.
- Download optimized .lottie or JSON files programmatically for offline playback in mobile apps.
- Display author attribution and community download counts alongside rendered animations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lottiefiles/search-animations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "loading"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Pagination cursor from a previous response's continuation.next_cursor. |
| `limit` | number | No | Number of animations to return (default 20, max 50). |
| `query` | string | Yes | Search keywords (e.g. 'loading', 'confetti', 'success'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "has_more": true,
    "next_cursor": "YXJyYXljb25uZWN0aW9uOjE5"
  },
  "items": [
    {
      "bg_color": "#ffffff",
      "comments_count": 0,
      "created_at": "2025-10-11T07:25:13.156Z",
      "creator": {
        "avatar_url": "https://lh3.googleusercontent.com/a/ACg8ocItBZrK_BrruWTV3CYyqj0Wgo6cTPQCqOLe_rWioKws=s96-c",
        "name": "Naveed",
        "username": "/gegqvzcgru7w44rm"
      },
      "description": "Loading",
      "downloads": 40,
      "frame_rate": 30,
      "gif_url": "https://assets-v2.lottiefiles.com/a/13adc9b2-ed09-4ef9-be49-1c2585700290/rv8IZ6CfIq.gif",
      "id": 1504643,
      "image_url": "https://assets-v2.lottiefiles.com/a/13adc9b2-ed09-4ef9-be49-1c2585700290/qhxRMLKNqb.png",
      "is_canva_compatible": true,
      "json_url": "https://assets-v2.lottiefiles.com/a/13adc9b2-ed09-4ef9-be49-1c2585700290/zVjETvqAb9.json",
      "likes_count": 0,
      "lottie_file_size": 61805,
      "lottie_file_type": "lottie",
      "lottie_url": "https://assets-v2.lottiefiles.com/a/13adc9b2-ed09-4ef9-be49-1c2585700290/zVjETvqAb9.lottie",
      "lottie_version": null,
      "name": "loading",
      "published_at": "2025-10-20T17:00:26.292Z",
      "slug": "loading",
      "speed": 1,
      "updated_at": "2026-01-28T22:53:44.477Z",
      "url": "https://lottiefiles.com/animations/loading-zVjETvqAb9",
      "uuid": "13adc9b2-ed09-4ef9-be49-1c2585700290",
      "video_url": "https://assets-v2.lottiefiles.com/a/13adc9b2-ed09-4ef9-be49-1c2585700290/thcVEesYIS.mp4"
    }
  ],
  "query": "loading",
  "total_count": 129697
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].json_url` | Direct URL to download the animation as a standard Lottie JSON file. |
| `items[].lottie_url` | Direct URL to download the compressed .lottie archive file. |
| `items[].gif_url` | Direct URL to an animated GIF preview, or null if a GIF has not been generated. |
| `items[].frame_rate` | Original playback frame rate measured in frames per second. |
| `items[].lottie_file_size` | File size of the animation in bytes. |
| `items[].creator.name` | Display name of the creator who published the animation. |
| `continuation.next_cursor` | Opaque string token used as the cursor parameter to fetch the next page of results. |
| `total_count` | Total number of public animations matching the search query. |

### Notes

- Pagination is cursor-based; pass the value from continuation.next_cursor into the cursor query parameter to fetch subsequent results.
- The limit parameter accepts values up to 50, defaulting to 20 when omitted.
- Some media properties like gif_url or lottie_version may return null if the asset variation was not generated.
- To find common query keywords, check [lottiefiles/list-trending-searches](list-trending-searches.md), or retrieve specific file details by ID using [lottiefiles/get-animation](get-animation.md).
- Data comes from LottieFiles and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lottiefiles/search-animations.json`](../../../catalog/models/lottiefiles/search-animations.json) · Store page: https://www.sandbase.ai/model/lottiefiles/search-animations
