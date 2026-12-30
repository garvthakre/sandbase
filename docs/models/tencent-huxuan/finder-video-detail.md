# Tencent Huxuan Video Account Video Metrics API: pricing, parameters and code examples

`tencent-huxuan/finder-video-detail` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Ffinder-video-detail#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Get performance metrics for an individual QQ Huxuan video using its export identifier.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-video-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-video-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<exportId>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/finder-video-detail", "exportId": "<exportId>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/finder-video-detail', {'exportId': '<exportId>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/finder-video-detail", {
  "exportId": "<exportId>"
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
	result, err := c.Run(ctx, "tencent-huxuan/finder-video-detail", sandbase.Params{
		"exportId": "<exportId>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/finder-video-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `exportId` | string | yes | Video export ID from QQ Huxuan Video Account Recent Videos. Include the export/ prefix.  |

## Details

This endpoint retrieves performance metrics for an individual video hosted on a QQ Huxuan Video Account. It requires the video export identifier, which includes the standard export prefix. Teams can inspect interaction statistics and viewership counts for a specific media item.

### Use cases

- Audit audience engagement metrics for an individual video post.
- Track view counts and engagement numbers for a selected media asset.
- Compare performance statistics across distinct video assets in a marketing campaign.
- Extract specific video analytics into internal reporting dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/finder-video-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exportId` | string | Yes | Video export ID from QQ Huxuan Video Account Recent Videos. Include the export/ prefix. |

### Notes

- The exportId parameter must include the export/ prefix as obtained from recent video listings.
- Requests accept exactly one video export identifier at a time.
- An invalid or nonexistent export identifier yields empty result data.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/finder-video-detail.json`](../../../catalog/models/tencent-huxuan/finder-video-detail.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/finder-video-detail
