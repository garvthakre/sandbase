# WeChat MP Account Original ID and Profile API: pricing, parameters and code examples

`wechat-mp/account-original-id` · data API · WeChat MP · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wechat-mp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wechat-mp%2Faccount-original-id#inspect)

**Price:** $0.142857 per call · **Modes:** sync

Look up a WeChat Official Account's original gh_ identifier, account name, profile description, and avatar using its business ID.

## Pricing

- **$0.142857 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Faccount-original-id#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wechat-mp%2Faccount-original-id#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wechat-mp/account-original-id", "biz": "MjM5MjAxNDM4MA=="}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wechat-mp/account-original-id', {'biz': 'MjM5MjAxNDM4MA=='})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wechat-mp/account-original-id", {
  "biz": "MjM5MjAxNDM4MA=="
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
	result, err := c.Run(ctx, "wechat-mp/account-original-id", sandbase.Params{
		"biz": "MjM5MjAxNDM4MA==",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wechat-mp/account-original-id` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `biz` | string | yes | Business ID of the WeChat Official Account. Use wx_biz from Account Search V3 or the __biz parameter of a full WeChat article URL.  |

## Details

This endpoint retrieves the original gh_ identifier for a WeChat Official Account along with its display name, bio description, and avatar. It requires the account's base64-encoded business ID as the input parameter. You can use the returned gh_ identifier to perform subsequent account history and content lookups.

### Use cases

- Resolve WeChat article URL business IDs into persistent gh_ system identifiers for database storage.
- Retrieve an official account's display name and avatar image URL for profile previews.
- Prepare system account identifiers required by subsequent historical post lookup endpoints.
- Verify and map external account references to their internal WeChat system IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wechat-mp/account-original-id" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"biz": "MjM5MjAxNDM4MA=="}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `biz` | string | Yes | Business ID of the WeChat Official Account. Use wx_biz from Account Search V3 or the __biz parameter of a full WeChat article URL. |

### Notes

- The biz parameter expects the base64-encoded business ID, typically extracted from the __biz query parameter in WeChat article URLs.
- Profile details such as the account name, description, and avatar are included only when available.
- An invalid or nonexistent business ID returns empty account results.

### Pricing

$0.142857 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wechat-mp/account-original-id.json`](../../../catalog/models/wechat-mp/account-original-id.json) · Store page: https://www.sandbase.ai/model/wechat-mp/account-original-id
