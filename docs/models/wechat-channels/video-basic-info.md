# WeChat Channels Video Details API: pricing, parameters and code examples

`wechat-channels/video-basic-info` · data API · WeChat Channels · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-channels.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-channels%2Fvideo-basic-info#inspect)

**Price:** $0.114286 per call · **Modes:** sync

Look up basic video details for a WeChat Channels post using a copied video link, preview URL, or feed ID.

## Pricing

- **$0.114286 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fvideo-basic-info#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fvideo-basic-info#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-channels/video-basic-info", "feedInfo": "export/UzFfBgAAxNuCbEAoaFONk8zT4DCKQA_XKca_aXvLDm97NtOzoQ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-channels/video-basic-info', {'feedInfo': 'export/UzFfBgAAxNuCbEAoaFONk8zT4DCKQA_XKca_aXvLDm97NtOzoQ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-channels/video-basic-info", {
  "feedInfo": "export/UzFfBgAAxNuCbEAoaFONk8zT4DCKQA_XKca_aXvLDm97NtOzoQ"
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
	result, err := c.Run(ctx, "wechat-channels/video-basic-info", sandbase.Params{
		"feedInfo": "export/UzFfBgAAxNuCbEAoaFONk8zT4DCKQA_XKca_aXvLDm97NtOzoQ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-channels/video-basic-info` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feedInfo` | string | yes | WeChat Channels copied video link, finder-preview URL, or short feed id.  |

## Details

This endpoint returns basic video metadata for a specific WeChat Channels post. It requires a single input string containing a copied video link, a finder-preview URL, or a short feed identifier. Use it to identify and inspect shared video posts before performing deeper lookups.

### Use cases

- Resolve copied WeChat Channels share links into structured video metadata.
- Extract standardized feed identifiers from finder-preview URLs for internal cataloging.
- Verify video availability and retrieve base attributes before requesting detailed metrics.
- Identify specific video posts shared across team chats or customer communication channels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-channels/video-basic-info" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feedInfo": "export/UzFfBgAAxNuCbEAoaFONk8zT4DCKQA_XKca_aXvLDm97NtOzoQ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feedInfo` | string | Yes | WeChat Channels copied video link, finder-preview URL, or short feed id. |

### Notes

- Accepts full share links, finder-preview URLs, or short feed identifier strings in the feedInfo parameter.
- Resolves one video per request and does not use pagination.
- Malformed strings or unavailable video links yield an error or null result.

### Pricing

$0.114286 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-channels/video-basic-info.json`](../../../catalog/models/wechat-channels/video-basic-info.json) · Store page: https://www.sandbase.ai/model/wechat-channels/video-basic-info
