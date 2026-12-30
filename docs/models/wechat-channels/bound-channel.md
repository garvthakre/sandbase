# WeChat Channels Bound Channel Details API: pricing, parameters and code examples

`wechat-channels/bound-channel` · data API · WeChat Channels · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-channels.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-channels%2Fbound-channel#inspect)

**Price:** $0.114286 per call · **Modes:** sync

Look up the WeChat Channels account linked to a WeChat Official Account using an original ID or an article URL.

## Pricing

- **$0.114286 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fbound-channel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fbound-channel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-channels/bound-channel", "url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-channels/bound-channel', {'url': 'https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-channels/bound-channel", {
  "url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"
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
	result, err := c.Run(ctx, "wechat-channels/bound-channel", sandbase.Params{
		"url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-channels/bound-channel` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | WeChat Official Account article URL used to find the bound WeChat Channels account. Use either ghid or url.  |
| `ghid` | string |  | WeChat Official Account original id used to find the bound WeChat Channels account. Use either ghid or url.  |

## Details

This endpoint returns profile details for the WeChat Channels account associated with a specific WeChat Official Account. Queries require either the official account original ID or a direct article link. It maps official accounts directly to their corresponding video channels.

### Use cases

- Identify the video channel tied to a specific WeChat Official Account article.
- Map official account identifiers to their linked video profiles for cross-channel tracking.
- Verify whether a brand's WeChat Official Account operates an active video channel.
- Enrich creator databases by linking official text accounts with their video streaming profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-channels/bound-channel" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ghid` | string | No | WeChat Official Account original id used to find the bound WeChat Channels account. Use either ghid or url. |
| `url` | string | No | WeChat Official Account article URL used to find the bound WeChat Channels account. Use either ghid or url. |

### Notes

- Provide either the ghid parameter or the url parameter per request.
- The url parameter requires standard WeChat Official Account article links containing biz and mid parameters.
- Returns empty results if no Channels account is linked to the target official account.

### Pricing

$0.114286 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-channels/bound-channel.json`](../../../catalog/models/wechat-channels/bound-channel.json) · Store page: https://www.sandbase.ai/model/wechat-channels/bound-channel
