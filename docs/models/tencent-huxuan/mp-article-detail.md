# Tencent Huxuan Official Account Article Details API: pricing, parameters and code examples

`tencent-huxuan/mp-article-detail` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Fmp-article-detail#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Get detailed content and metadata for a single QQ Huxuan official account article using its unique article identifier.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-article-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-article-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<articleId>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/mp-article-detail", "articleId": "<articleId>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/mp-article-detail', {'articleId': '<articleId>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/mp-article-detail", {
  "articleId": "<articleId>"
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
	result, err := c.Run(ctx, "tencent-huxuan/mp-article-detail", sandbase.Params{
		"articleId": "<articleId>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/mp-article-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `articleId` | string | yes | Article ID from QQ Huxuan Official Account Article List, in appId_msgId_index format.  |

## Details

This API returns the full text and metadata for a single QQ Huxuan official account article. It requires an article ID parameter formatted as appId_msgId_index, which identifies a specific post from an account. Callers can inspect individual entries found when browsing an account's article feed.

### Use cases

- Archive individual official account posts for offline compliance reviews.
- Extract article text and linked media for external content analysis.
- Verify message identifiers and author metadata for a specific article.
- Inspect post details discovered while querying an account article directory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/mp-article-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `articleId` | string | Yes | Article ID from QQ Huxuan Official Account Article List, in appId_msgId_index format. |

### Notes

- The articleId parameter must follow the appId_msgId_index string format.
- Article identifiers are typically obtained from the official account article list endpoint.
- Requests with invalid or missing articleId values yield an error response.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/mp-article-detail.json`](../../../catalog/models/tencent-huxuan/mp-article-detail.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/mp-article-detail
