# WeChat MP Article Content and Engagement Metrics API: pricing, parameters and code examples

`wechat-mp/article-detail-metrics` · data API · WeChat MP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-mp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-mp%2Farticle-detail-metrics#inspect)

**Price:** $0.142857 per call · **Modes:** sync

Get article body content and engagement counts such as reads, likes, shares, and comments using a standard WeChat Official Account post link. Requires a long article URL containing biz, mid, idx, and sn query parameters.

## Pricing

- **$0.142857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Farticle-detail-metrics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Farticle-detail-metrics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-mp/article-detail-metrics", "articleUrl": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-mp/article-detail-metrics', {'articleUrl': 'https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-mp/article-detail-metrics", {
  "articleUrl": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"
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
	result, err := c.Run(ctx, "wechat-mp/article-detail-metrics", sandbase.Params{
		"articleUrl": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-mp/article-detail-metrics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `articleUrl` | string | yes | Standard WeChat Official Account article long URL on mp.weixin.qq.com with __biz, mid, idx, and sn query parameters.  |

## Details

This endpoint retrieves the text content and interaction statistics for a designated WeChat Official Account post. It requires a standard canonical URL hosted on mp.weixin.qq.com with complete identifier parameters. The resulting data contains both the body text and live metrics including reads, likes, and comments.

### Use cases

- Track read and like counts on specific WeChat posts to measure audience reach.
- Extract article text content from Official Account links for archival and compliance records.
- Monitor share volumes and comment totals across competitor publications.
- Correlate article body topics with overall engagement metrics for content research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-mp/article-detail-metrics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"articleUrl": "https://mp.weixin.qq.com/s?__biz=MjM5MjAxNDM4MA==&mid=2667053128&idx=1&sn=46ac0f5440167739fabbb29c723a6f05"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `articleUrl` | string | Yes | Standard WeChat Official Account article long URL on mp.weixin.qq.com with __biz, mid, idx, and sn query parameters. |

### Notes

- The articleUrl parameter must contain the standard long link structure with __biz, mid, idx, and sn query arguments.
- Shortened WeChat links must be converted to the full canonical URL format before making a request.
- Invalid or non-existent URLs return an error rather than empty engagement counts.

### Pricing

$0.142857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-mp/article-detail-metrics.json`](../../../catalog/models/wechat-mp/article-detail-metrics.json) · Store page: https://www.sandbase.ai/model/wechat-mp/article-detail-metrics
