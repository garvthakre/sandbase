# LottieFiles Curated Animations API: pricing, parameters and code examples

`lottiefiles/list-animations` · data API · LottieFiles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lottiefiles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lottiefiles%2Flist-animations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering curated featured animations, top popular assets, or newly published community animations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Flist-animations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Flist-animations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lottiefiles/list-animations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lottiefiles/list-animations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lottiefiles/list-animations", {});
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
	result, err := c.Run(ctx, "lottiefiles/list-animations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lottiefiles/list-animations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | Catalog feed to browse (default 'featured').  |
| `limit` | number |  | Number of animations to return (default 20, max 50).  |
| `cursor` | string |  | Pagination cursor from a previous response.  |

## Details

This API retrieves a paginated list of public Lottie animations organized by catalog feed types such as featured, popular, or recent. It accepts optional parameters for the feed type, item limit, and a cursor for fetching subsequent pages.

### Use cases

- Display curated featured animations on an application dashboard or landing page.
- Populate a media picker with newly published community animations.
- Monitor top-performing animation assets by tracking download and like counts.
- Preview and stream lightweight vector animations using direct JSON, dotLottie, or video URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lottiefiles/list-animations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Pagination cursor from a previous response. |
| `feed` | string | No | Catalog feed to browse (default 'featured'). |
| `limit` | number | No | Number of animations to return (default 20, max 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "has_more": true,
    "next_cursor": "YXJyYXljb25uZWN0aW9uOjE5"
  },
  "feed": "featured",
  "items": [
    {
      "bg_color": "#ffffff",
      "comments_count": 0,
      "created_at": "2026-12-25T02:28:06.099Z",
      "creator": {
        "avatar_url": "https://accounts-assets.lottiefiles.com/avatars/300_profile-photo-1798019699351.jpeg",
        "name": "Ashraf Ainia",
        "username": "/ashraf"
      },
      "description": "One shape flowing from sunny sun to rain cloud to crescent moon",
      "downloads": 11,
      "frame_rate": 60,
      "gif_url": "https://assets-v2.lottiefiles.com/a/085661b4-8f72-4632-8005-f0170fa65bf0/d5264pe4H4.gif",
      "id": 1528139,
      "image_url": "https://assets-v2.lottiefiles.com/a/085661b4-8f72-4632-8005-f0170fa65bf0/7cO3uqvH2N.png",
      "is_canva_compatible": false,
      "json_url": "https://assets-v2.lottiefiles.com/a/085661b4-8f72-4632-8005-f0170fa65bf0/qtTnkSz0yT.json",
      "likes_count": 0,
      "lottie_file_size": 610022,
      "lottie_file_type": "lottie",
      "lottie_url": "https://assets-v2.lottiefiles.com/a/085661b4-8f72-4632-8005-f0170fa65bf0/qtTnkSz0yT.lottie",
      "lottie_version": null,
      "name": "Sun, Cloud and Moon Morph",
      "published_at": "2026-12-25T04:41:40.704Z",
      "slug": "sun-cloud-and-moon-morph",
      "speed": 1,
      "updated_at": "2026-12-25T04:41:40.704Z",
      "url": "https://lottiefiles.com/animations/sun-cloud-and-moon-morph-qtTnkSz0yT",
      "uuid": "085661b4-8f72-4632-8005-f0170fa65bf0",
      "video_url": "https://assets-v2.lottiefiles.com/a/085661b4-8f72-4632-8005-f0170fa65bf0/HL3o9dAJrI.mp4"
    }
  ],
  "total_count": 3419
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.has_more` | Boolean indicating whether additional pages of animations are available. |
| `continuation.next_cursor` | Opaque cursor string to pass into subsequent requests to retrieve the next page. |
| `feed` | The name of the catalog feed returned in the current response. |
| `total_count` | Total number of animation items available in the specified feed. |
| `items[].id` | Unique integer identifier for the animation. |
| `items[].json_url` | Direct URL to download the raw Lottie JSON animation file. |
| `items[].lottie_url` | Direct URL to download the compiled .lottie archive file. |
| `items[].frame_rate` | Playback frame rate of the animation in frames per second. |
| `items[].lottie_file_size` | Size of the animation asset in bytes. |
| `items[].creator.name` | Display name of the user who published the animation. |

### Notes

- The feed parameter defaults to 'featured', and the limit parameter accepts values up to 50 with a default of 20.
- To retrieve the next set of items, pass the string from continuation.next_cursor into the cursor parameter of the next request.
- To fetch detailed metadata for a single item by its ID, use [lottiefiles/get-animation](get-animation.md), or use [lottiefiles/search-animations](search-animations.md) to find assets by query string.
- Data comes from LottieFiles and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lottiefiles/list-animations.json`](../../../catalog/models/lottiefiles/list-animations.json) · Store page: https://www.sandbase.ai/model/lottiefiles/list-animations
