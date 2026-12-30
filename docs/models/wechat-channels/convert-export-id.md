# WeChat Channels Export ID Conversion API: pricing, parameters and code examples

`wechat-channels/convert-export-id` · data API · WeChat Channels · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-channels.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-channels%2Fconvert-export-id#inspect)

**Price:** $0.021429 per call · **Modes:** sync

Convert an encrypted WeChat Channels export ID from search results into a usable video object identity. Use it to prepare the identifier required by video lookup endpoints.

## Pricing

- **$0.021429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fconvert-export-id#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-channels%2Fconvert-export-id#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-channels/convert-export-id", "exportId": "export/UzFfAgtgekIEAQAAAAAA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-channels/convert-export-id', {'exportId': 'export/UzFfAgtgekIEAQAAAAAA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-channels/convert-export-id", {
  "exportId": "export/UzFfAgtgekIEAQAAAAAA"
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
	result, err := c.Run(ctx, "wechat-channels/convert-export-id", sandbase.Params{
		"exportId": "export/UzFfAgtgekIEAQAAAAAA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-channels/convert-export-id` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `exportId` | string | yes | Encrypted WeChat Channels exportId returned by video search results.  |

## Details

Convert an encrypted WeChat Channels export ID from search results into a usable video object identity. Use it to prepare the identifier required by video lookup endpoints.

The response is the platform's original data structure.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-channels/convert-export-id" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"exportId": "export/UzFfAgtgekIEAQAAAAAA"}'
```

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `exportId` | string | Yes | Encrypted WeChat Channels exportId returned by video search results. |

### Pricing

Flat price per call. Failed calls and empty results are not charged.

---
Machine-readable: [`catalog/models/wechat-channels/convert-export-id.json`](../../../catalog/models/wechat-channels/convert-export-id.json) · Store page: https://www.sandbase.ai/model/wechat-channels/convert-export-id
