# Texas SmartBuy ESBD List Nigp Codes API: pricing, parameters and code examples

`txsmartbuy/list-nigp-codes` · data API · Texas SmartBuy ESBD · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-smartbuy-esbd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=txsmartbuy%2Flist-nigp-codes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Validating or completing a NIGP code for the nigp_code filter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Flist-nigp-codes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=txsmartbuy%2Flist-nigp-codes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "txsmartbuy/list-nigp-codes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('txsmartbuy/list-nigp-codes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("txsmartbuy/list-nigp-codes", {});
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
	result, err := c.Run(ctx, "txsmartbuy/list-nigp-codes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/txsmartbuy/list-nigp-codes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `prefix` | string |  | Keep codes starting with these digits (e.g. 925). Pattern: ^[0-9]{1,5}$.  |

## Details

This API returns the five-digit National Institute of Governmental Purchasing (NIGP) class-item codes recognized by the Texas Electronic State Business Daily (ESBD). It accepts an optional numeric prefix to filter codes starting with specific digits. The response provides code numbers only without item descriptions.

### Use cases

- Populate auto-complete suggestions for NIGP commodity code input fields.
- Validate user-entered NIGP codes before submitting procurement search queries.
- Retrieve all sub-item codes belonging to a specific three-digit NIGP class prefix.
- Build a local reference cache of all active NIGP codes accepted by ESBD.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/txsmartbuy/list-nigp-codes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | No | Keep codes starting with these digits (e.g. 925). Pattern: ^[0-9]{1,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codes": [
    "00500"
  ],
  "count": 9234,
  "observed_at_ms": 1798441741169,
  "prefix": null,
  "total": 9234
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codes[]` | Five-digit NIGP class-item code string. |
| `count` | Number of NIGP codes returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the code list was retrieved. |
| `prefix` | The digit prefix used to filter the list, or null if no filter was applied. |
| `total` | Total count of matching NIGP codes available for the query. |

### Notes

- The prefix parameter accepts between one and five numeric digits matching the pattern ^[0-9]{1,5}$.
- This endpoint returns codes only; human-readable commodity descriptions are not included.
- Codes retrieved from this endpoint can be passed to the NIGP filter in [txsmartbuy/search-solicitations](search-solicitations.md) and [txsmartbuy/search-awards](search-awards.md).
- Data comes from Texas SmartBuy ESBD and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/txsmartbuy/list-nigp-codes.json`](../../../catalog/models/txsmartbuy/list-nigp-codes.json) · Store page: https://www.sandbase.ai/model/txsmartbuy/list-nigp-codes
