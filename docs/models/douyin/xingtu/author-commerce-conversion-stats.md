# Douyin Commerce Conversion Stats API: pricing, parameters and code examples

`douyin/xingtu/author-commerce-conversion-stats` · data API · Douyin · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../../docs/platforms/douyin.md) · [Browse by type](../../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=douyin%2Fxingtu%2Fauthor-commerce-conversion-stats#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Get Douyin Xingtu author commerce conversion and live shopping metrics over the prior 30 days using an author ID.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Fxingtu%2Fauthor-commerce-conversion-stats#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=douyin%2Fxingtu%2Fauthor-commerce-conversion-stats#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "douyin/xingtu/author-commerce-conversion-stats", "oAuthorId": "6870161898013196295"}'
```

**Python** ([sdk/python](../../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('douyin/xingtu/author-commerce-conversion-stats', {'oAuthorId': '6870161898013196295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("douyin/xingtu/author-commerce-conversion-stats", {
  "oAuthorId": "6870161898013196295"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../../sdk/go) and save as `main.go`. Run with `go run .`.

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
	result, err := c.Run(ctx, "douyin/xingtu/author-commerce-conversion-stats", sandbase.Params{
		"oAuthorId": "6870161898013196295",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/douyin/xingtu/author-commerce-conversion-stats` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `oAuthorId` | string | yes | Xingtu creator ID.  |

## Details

This endpoint returns commerce conversion metrics and live shopping performance numbers for a Douyin author over the last 30 days. It provides Xingtu marketplace data detailing product sales indicators and audience engagement during live sessions. Queries require a single Xingtu author identifier.

### Use cases

- Evaluate influencer sales performance before choosing talent for product promotion campaigns.
- Analyze live shopping audience reach and engagement levels across prospective Douyin brand partners.
- Compare historical 30-day conversion figures across multiple talent profiles in the Xingtu marketplace.
- Benchmark e-commerce conversion metrics to assess sales efficiency for merchandise campaigns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/douyin/xingtu/author-commerce-conversion-stats" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"oAuthorId": "6870161898013196295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `oAuthorId` | string | Yes | Xingtu creator ID. |

### Notes

- Provide the Xingtu author identifier as a string in the oAuthorId field.
- Returned statistics aggregate data from the preceding 30-day window.
- Requests accept one author identifier per call.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/douyin/xingtu/author-commerce-conversion-stats.json`](../../../../catalog/models/douyin/xingtu/author-commerce-conversion-stats.json) · Store page: https://www.sandbase.ai/model/douyin/xingtu/author-commerce-conversion-stats
