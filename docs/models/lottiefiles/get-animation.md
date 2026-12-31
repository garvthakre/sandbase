# LottieFiles Animation Details API: pricing, parameters and code examples

`lottiefiles/get-animation` · data API · LottieFiles · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lottiefiles.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lottiefiles%2Fget-animation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific LottieFiles animation's JSON/dotLottie URLs, frame rate, file size, likes, downloads, and creator profile.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Fget-animation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lottiefiles%2Fget-animation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lottiefiles/get-animation", "id": 1527168}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lottiefiles/get-animation', {'id': 1527168})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lottiefiles/get-animation", {
  "id": 1527168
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
	result, err := c.Run(ctx, "lottiefiles/get-animation", sandbase.Params{
		"id": 1527168,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lottiefiles/get-animation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Numeric LottieFiles public animation ID (e.g. 1527168).  |

## Details

This API retrieves metadata and direct asset download URLs for a single public Lottie animation using its numeric ID. It returns file URLs for JSON, dotLottie, GIF, MP4, and PNG formats, along with animation specifications and creator information.

### Use cases

- Retrieve direct JSON or dotLottie asset URLs to render animations in web or mobile applications.
- Check animation dimensions, frame rate, and file size before downloading assets into an application bundle.
- Display author attribution, download counts, and engagement metrics for a specific animation.
- Fetch fallback MP4 or GIF preview files for environments that do not support vector Lottie rendering.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lottiefiles/get-animation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 1527168}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Numeric LottieFiles public animation ID (e.g. 1527168). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bg_color": "#0a0e1a",
  "comments_count": 0,
  "created_at": "2026-11-11T08:50:57.805Z",
  "creator": {
    "avatar_url": "https://accounts-assets.lottiefiles.com/avatars/300_620ddb15a1d5b.jpg",
    "name": "Inad",
    "username": "/inad."
  },
  "description": "A cute skater glides in a figure-eight inside a glossy holiday snow globe, with swirling snow and glitter, a glowing lamppost, and soft festive lights behind.",
  "downloads": 128,
  "frame_rate": 30,
  "gif_url": "https://assets-v2.lottiefiles.com/a/d7b76730-f79a-4e24-8372-36cea2b03842/ZStNNL1zhC.gif",
  "id": 1527168,
  "image_url": "https://assets-v2.lottiefiles.com/a/d7b76730-f79a-4e24-8372-36cea2b03842/nXeAx3gdFO.png",
  "is_canva_compatible": false,
  "json_url": "https://assets-v2.lottiefiles.com/a/d7b76730-f79a-4e24-8372-36cea2b03842/bRd8GYazmT.json",
  "likes_count": 0,
  "lottie_file_size": 731962,
  "lottie_file_type": "lottie",
  "lottie_url": "https://assets-v2.lottiefiles.com/a/d7b76730-f79a-4e24-8372-36cea2b03842/bRd8GYazmT.lottie",
  "lottie_version": null,
  "name": "Snow Globe Skater",
  "published_at": "2026-11-11T13:03:49.632Z",
  "slug": "snow-globe-skater",
  "speed": 1,
  "updated_at": "2026-11-11T13:03:49.632Z",
  "url": "https://lottiefiles.com/animations/snow-globe-skater-bRd8GYazmT",
  "uuid": "d7b76730-f79a-4e24-8372-36cea2b03842",
  "video_url": "https://assets-v2.lottiefiles.com/a/d7b76730-f79a-4e24-8372-36cea2b03842/xPqwUV0f3d.mp4"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the animation on LottieFiles. |
| `name` | Title of the animation. |
| `creator.name` | Display name of the user who created and uploaded the animation. |
| `json_url` | Direct URL to download the raw Lottie JSON animation file. |
| `lottie_url` | Direct URL to download the optimized .lottie archive file. |
| `gif_url` | Direct URL to a rendered animated GIF preview of the animation. |
| `video_url` | Direct URL to an MP4 video render of the animation. |
| `frame_rate` | Animation playback speed measured in frames per second. |
| `lottie_file_size` | Size of the animation file in bytes. |
| `bg_color` | Hex color code representing the default background color configured for the animation. |

### Notes

- Requires a valid numeric animation ID, which can be discovered using [lottiefiles/search-animations](search-animations.md) or [lottiefiles/list-animations](list-animations.md).
- Asset URLs point directly to hosted files across multiple formats, including `.json`, `.lottie`, `.gif`, `.png`, and `.mp4`.
- Timestamps such as `created_at`, `published_at`, and `updated_at` are provided in ISO 8601 UTC format.
- Data comes from LottieFiles and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lottiefiles/get-animation.json`](../../../catalog/models/lottiefiles/get-animation.json) · Store page: https://www.sandbase.ai/model/lottiefiles/get-animation
