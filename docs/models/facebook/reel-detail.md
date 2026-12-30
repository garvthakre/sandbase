# Facebook Reel Details API: pricing, parameters and code examples

`facebook/reel-detail` · data API · Facebook · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/facebook.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Freel-detail#inspect)

**Price:** $0.028571 per call · **Modes:** sync

Get video information and engagement metrics for a public Facebook Reel using its unique Reel ID.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Freel-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Freel-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/reel-detail", "reelId": "1393461115481927"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/reel-detail', {'reelId': '1393461115481927'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/reel-detail", {
  "reelId": "1393461115481927"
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
	result, err := c.Run(ctx, "facebook/reel-detail", sandbase.Params{
		"reelId": "1393461115481927",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/reel-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `reelId` | string | yes | The Facebook Reel ID.  |

## Details

This endpoint retrieves metadata and performance metrics for an individual public Facebook Reel. It requires a single Reel ID passed in the request body. The response provides details about the video and its audience engagement.

### Use cases

- Track view counts and engagement metrics for branded social video campaigns.
- Monitor competitor video performance by evaluating engagement numbers on specific Reels.
- Collect video metadata for media asset management and archival libraries.
- Verify influencer deliverables and audience reach using public Reel identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/reel-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reelId": "1393461115481927"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reelId` | string | Yes | The Facebook Reel ID. |

### Notes

- The `reelId` parameter requires a valid numeric identifier formatted as a string.
- Data retrieval is limited to publicly accessible Facebook Reels.
- Private or restricted Reels will not return details.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/reel-detail.json`](../../../catalog/models/facebook/reel-detail.json) · Store page: https://www.sandbase.ai/model/facebook/reel-detail
