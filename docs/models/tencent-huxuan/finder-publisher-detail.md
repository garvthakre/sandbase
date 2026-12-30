# Tencent Huxuan Video Account Creator Details API: pricing, parameters and code examples

`tencent-huxuan/finder-publisher-detail` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Ffinder-publisher-detail#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Look up account metrics and profile information for a Tencent Video Account creator using their unique app ID.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-publisher-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Ffinder-publisher-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/finder-publisher-detail", "appId": "sphubNYn8stSgto"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/finder-publisher-detail', {'appId': 'sphubNYn8stSgto'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/finder-publisher-detail", {
  "appId": "sphubNYn8stSgto"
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
	result, err := c.Run(ctx, "tencent-huxuan/finder-publisher-detail", sandbase.Params{
		"appId": "sphubNYn8stSgto",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/finder-publisher-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `appId` | string | yes | Video Account creator app ID.  |

## Details

This endpoint returns profile details and channel information for a specific Tencent Huxuan Video Account. It requires a valid creator application identifier in the request payload. Teams can review individual account attributes before finalizing influencer selections.

### Use cases

- Vet individual video accounts before locking in marketing campaign agreements.
- Ingest creator metadata into an internal influencer database for discovery tracking.
- Verify channel identifiers and account status during vendor qualification reviews.
- Inspect performance and profile characteristics of shortlisted talent.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/finder-publisher-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appId": "sphubNYn8stSgto"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appId` | string | Yes | Video Account creator app ID. |

### Notes

- The appId parameter requires a valid Tencent Video Account creator identifier string, such as 'sphubNYn8stSgto'.
- Each request accepts a single appId and processes one account lookup per query.
- Invalid or unrecognized appId inputs return empty results or an error response.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/finder-publisher-detail.json`](../../../catalog/models/tencent-huxuan/finder-publisher-detail.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/finder-publisher-detail
