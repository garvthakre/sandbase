# Kuaishou Resolved Share Links API: pricing, parameters and code examples

`kuaishou/share-url-resolve` · data API · Kuaishou · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kuaishou.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kuaishou%2Fshare-url-resolve#inspect)

**Price:** $0.014286 per call (free daily quota) · **Modes:** sync

Look up the full redirect destination for a Kuaishou short share link. Takes a shortened share URL and outputs its expanded public target address.

## Pricing

- **$0.014286 per call** (USD)
- Free quota: 100 calls/day per organization (shared across free-quota APIs).

[Check eligibility and remaining calls](https://sandbaseai.github.io/cli/api-quota/?model=kuaishou%2Fshare-url-resolve) · [查询适用条件和剩余额度](https://sandbaseai.github.io/cli/zh/api-quota/?model=kuaishou%2Fshare-url-resolve)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kuaishou%2Fshare-url-resolve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kuaishou%2Fshare-url-resolve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kuaishou/share-url-resolve", "shareUrl": "https://v.kuaishou.com/5i7XWC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kuaishou/share-url-resolve', {'shareUrl': 'https://v.kuaishou.com/5i7XWC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kuaishou/share-url-resolve", {
  "shareUrl": "https://v.kuaishou.com/5i7XWC"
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
	result, err := c.Run(ctx, "kuaishou/share-url-resolve", sandbase.Params{
		"shareUrl": "https://v.kuaishou.com/5i7XWC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kuaishou/share-url-resolve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `shareUrl` | string | yes | A Kuaishou short share URL beginning with https://v.kuaishou.com/.  |

## Details

This endpoint accepts a Kuaishou short share link and resolves it to the final redirect destination. It requires a valid shortened share link as input. The resulting expanded URL allows downstream systems to inspect standard content paths and parameters.

### Use cases

- Extract standard post identifiers from mobile share links prior to fetching video metadata.
- Normalize shortened user-submitted URLs before storing them in content databases.
- Inspect the final destination of social share links gathered during automated monitoring.
- Verify whether a short link directs to an accessible post or account.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kuaishou/share-url-resolve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"shareUrl": "https://v.kuaishou.com/5i7XWC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `shareUrl` | string | Yes | A Kuaishou short share URL beginning with https://v.kuaishou.com/. |

### Notes

- The input link must begin with https://v.kuaishou.com/.
- Each request accepts exactly one share URL for resolution.
- Malformed or unsupported link structures will not resolve to a destination URL.

### Pricing

$0.014286 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kuaishou/share-url-resolve.json`](../../../catalog/models/kuaishou/share-url-resolve.json) · Store page: https://www.sandbase.ai/model/kuaishou/share-url-resolve
