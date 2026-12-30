# Xiaohongshu Share Link Redirects API: pricing, parameters and code examples

`xiaohongshu/share-url-resolve` · data API · Xiaohongshu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xiaohongshu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=xiaohongshu%2Fshare-url-resolve#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Resolve a Xiaohongshu short share link to obtain its full public redirect URL. Supply a standard xhslink.com share URL to retrieve the final web address.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=xiaohongshu%2Fshare-url-resolve#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=xiaohongshu%2Fshare-url-resolve#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "xiaohongshu/share-url-resolve", "shareUrl": "http://xhslink.com/a/HFNEzlEk7tP3"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('xiaohongshu/share-url-resolve', {'shareUrl': 'http://xhslink.com/a/HFNEzlEk7tP3'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("xiaohongshu/share-url-resolve", {
  "shareUrl": "http://xhslink.com/a/HFNEzlEk7tP3"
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
	result, err := c.Run(ctx, "xiaohongshu/share-url-resolve", sandbase.Params{
		"shareUrl": "http://xhslink.com/a/HFNEzlEk7tP3",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/xiaohongshu/share-url-resolve` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `shareUrl` | string | yes | A Xiaohongshu (RedNote) short share URL beginning with http://xhslink.com/ or https://xhslink.com/.  |

## Details

This endpoint takes a Xiaohongshu short share URL and returns its expanded destination link. It requires a short web address starting with xhslink.com as input. Use the resulting full URL to extract note identifiers or user identifiers for downstream data lookups.

### Use cases

- Extract canonical note identifiers from mobile share links for post analysis.
- Normalize shortened tracking links gathered from chat apps or message boards before ingestion.
- Inspect the destination web address of shared links stored in internal databases.
- Prepare short links for subsequent endpoints that require standard post URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/xiaohongshu/share-url-resolve" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"shareUrl": "http://xhslink.com/a/HFNEzlEk7tP3"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `shareUrl` | string | Yes | A Xiaohongshu (RedNote) short share URL beginning with http://xhslink.com/ or https://xhslink.com/. |

### Notes

- The shareUrl input must begin with http://xhslink.com/ or https://xhslink.com/.
- Each request resolves a single URL; batch submissions are not supported.
- Expired or invalid share links will fail to expand to an active note.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/xiaohongshu/share-url-resolve.json`](../../../catalog/models/xiaohongshu/share-url-resolve.json) · Store page: https://www.sandbase.ai/model/xiaohongshu/share-url-resolve
