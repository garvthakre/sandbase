# Tencent Huxuan Official Account Details API: pricing, parameters and code examples

`tencent-huxuan/mp-publisher-detail` · data API · Tencent Huxuan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tencent-huxuan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tencent-huxuan%2Fmp-publisher-detail#inspect)

**Price:** $0.071429 per call · **Modes:** sync

Look up profile metrics and account information for a Tencent Huxuan Official Account using its unique app ID.

## Pricing

- **$0.071429 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-publisher-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tencent-huxuan%2Fmp-publisher-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tencent-huxuan/mp-publisher-detail", "appId": "wxa06332d586319f7b"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tencent-huxuan/mp-publisher-detail', {'appId': 'wxa06332d586319f7b'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tencent-huxuan/mp-publisher-detail", {
  "appId": "wxa06332d586319f7b"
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
	result, err := c.Run(ctx, "tencent-huxuan/mp-publisher-detail", sandbase.Params{
		"appId": "wxa06332d586319f7b",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tencent-huxuan/mp-publisher-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `appId` | string | yes | Official Account creator app ID.  |

## Details

This endpoint returns profile specifications and performance details for Tencent Huxuan Official Accounts. The query requires a specific official account app ID. Teams use this data to inspect shortlisted accounts before finalizing campaign agreements.

### Use cases

- Inspect account specifications to assess brand suitability prior to campaign placement.
- Verify profile data for shortlisted official accounts using their app ID.
- Audit official account audience fit during marketing research and partner screening.
- Aggregate official account profile attributes into an internal reporting dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tencent-huxuan/mp-publisher-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"appId": "wxa06332d586319f7b"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appId` | string | Yes | Official Account creator app ID. |

### Notes

- The appId parameter must match a valid Tencent app identifier string.
- Queries for non-existent or inactive app IDs yield empty responses or lookup errors.
- Each API request accepts a single appId string and returns data for that individual account.

### Pricing

$0.071429 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tencent-huxuan/mp-publisher-detail.json`](../../../catalog/models/tencent-huxuan/mp-publisher-detail.json) · Store page: https://www.sandbase.ai/model/tencent-huxuan/mp-publisher-detail
