# WeChat MP Breakout Article Rankings API: pricing, parameters and code examples

`wechat-mp/low-follower-viral-articles` · data API · WeChat MP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-mp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-mp%2Flow-follower-viral-articles#inspect)

**Price:** $0.142857 per call · **Modes:** sync

List WeChat Official Account articles that exceed typical account readership based on an evaluation date and time window.

## Pricing

- **$0.142857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Flow-follower-viral-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Flow-follower-viral-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-mp/low-follower-viral-articles", "range": "7d"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-mp/low-follower-viral-articles', {'range': '7d'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-mp/low-follower-viral-articles", {
  "range": "7d"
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
	result, err := c.Run(ctx, "wechat-mp/low-follower-viral-articles", sandbase.Params{
		"range": "7d",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-mp/low-follower-viral-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Ranking date in YYYY-MM-DD format. Defaults to yesterday.  |
| `page` | integer |  | Page number. Defaults to 1. Values outside 1 through 500 are clamped to the nearest limit. default `1` |
| `range` | string |  | Article publication window ending on and including the ranking date. Available Values: - `3d`: The last three days through the ranking date. - `7d`: The last seven days through the ranking date. - `30d`: The last… one of: `3d`, `7d`, `30d`; default `"7d"` |

## Details

This endpoint returns a ranked list of articles from WeChat Official Accounts that achieved higher read counts than their usual baselines. Requests take an evaluation date, a window of 3, 7, or 30 days, and a page index. Results help surface overperforming content across smaller or mid-tier accounts.

### Use cases

- Identify emerging topic trends from smaller WeChat Official Accounts.
- Monitor articles that exceed their host account's historical average engagement.
- Track niche stories gaining unexpected traction over 3-day, 7-day, or 30-day intervals.
- Benchmark audience interest by analyzing top-performing content across specific dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-mp/low-follower-viral-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"range": "7d"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Ranking date in YYYY-MM-DD format. Defaults to yesterday. |
| `range` | string | No | Article publication window ending on and including the ranking date.

Available Values:
- `3d`: The last three days through the ranking date.
- `7d`: The last seven days through the ranking date.
- `30d`: The last thirty days through the ranking date. |
| `page` | integer | No | Page number. Defaults to 1. Values outside 1 through 500 are clamped to the nearest limit. |

### Notes

- The date parameter accepts YYYY-MM-DD strings and defaults to yesterday if omitted.
- The range parameter only accepts 3d, 7d, or 30d to define the duration ending on the evaluation date.
- Pagination is controlled via page, which defaults to 1 and clamps values outside the 1 to 500 range.

### Pricing

$0.142857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-mp/low-follower-viral-articles.json`](../../../catalog/models/wechat-mp/low-follower-viral-articles.json) · Store page: https://www.sandbase.ai/model/wechat-mp/low-follower-viral-articles
