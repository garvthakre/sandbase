# WeChat MP Popular Article Rankings API: pricing, parameters and code examples

`wechat-mp/popular-articles` · data API · WeChat MP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-mp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-mp%2Fpopular-articles#inspect)

**Price:** $0.142857 per call · **Modes:** sync

List the top-ranked WeChat Official Account articles from the past three days. Takes a page number parameter to paginate through the ranking results.

## Pricing

- **$0.142857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Fpopular-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Fpopular-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-mp/popular-articles", "page": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-mp/popular-articles', {'page': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-mp/popular-articles", {
  "page": 1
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
	result, err := c.Run(ctx, "wechat-mp/popular-articles", sandbase.Params{
		"page": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-mp/popular-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | Page number, starting at 1. Defaults to 1. default `1` |

## Details

This endpoint returns a three-day leaderboard of trending articles from WeChat Official Accounts. It accepts a single page number to navigate through paginated batches of ranked content. Consumers use it to monitor trending topics and high-performing posts.

### Use cases

- Identify high-performing editorial topics across WeChat Official Accounts.
- Monitor competitive media accounts to see which posts gain the highest engagement.
- Collect trending headlines to inform digital content strategy.
- Feed popular public sentiment into brand monitoring dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-mp/popular-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | integer | No | Page number, starting at 1. Defaults to 1. |

### Notes

- The page parameter accepts integers starting at 1 and defaults to 1 if omitted.
- Results cover popular articles ranked over the previous three days.
- Pagination advances sequentially by incrementing the page integer in subsequent requests.

### Pricing

$0.142857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-mp/popular-articles.json`](../../../catalog/models/wechat-mp/popular-articles.json) · Store page: https://www.sandbase.ai/model/wechat-mp/popular-articles
