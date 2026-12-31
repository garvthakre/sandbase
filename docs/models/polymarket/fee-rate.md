# Polymarket Token Fee Rate API: pricing, parameters and code examples

`polymarket/fee-rate` · data API · Polymarket · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/polymarket.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=polymarket%2Ffee-rate#inspect)

**Price:** $0.012 per call · **Modes:** sync

Retrieves the base fee rate for a specific token ID. The fee rate can be provided either as a query parameter or as a path parameter.

## Pricing

- **$0.012 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Ffee-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=polymarket%2Ffee-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "polymarket/fee-rate", "token_id": "32338220190071351435772801779725302244575775216413325951443816017994629993401"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('polymarket/fee-rate', {'token_id': '32338220190071351435772801779725302244575775216413325951443816017994629993401'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("polymarket/fee-rate", {
  "token_id": "32338220190071351435772801779725302244575775216413325951443816017994629993401"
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
	result, err := c.Run(ctx, "polymarket/fee-rate", sandbase.Params{
		"token_id": "32338220190071351435772801779725302244575775216413325951443816017994629993401",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/polymarket/fee-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `token_id` | string |  | Token ID (asset ID)  |

## Details

Returns the base fee rate for one Polymarket outcome token. You pass the token ID (asset ID) as `token_id`.

### Use cases

- Check the fee rate for a token before you build an order for it.
- Compare the fee rate across several outcome tokens in a trading bot.
- Include the fee in a cost or profit estimate for a Polymarket trade.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/polymarket/fee-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"token_id": "32338220190071351435772801779725302244575775216413325951443816017994629993401"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `token_id` | string | No | Token ID (asset ID) |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_fee": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `base_fee` | The base fee rate for the token ID you sent. This is the only field in the response. |
| `base_fee` | A whole number. The sample request returned `1000`. |
| `base_fee` | The response shows no unit label, so check the Polymarket documentation before you convert it to a percentage. |

### Notes

- `token_id` is a long numeric string in the sample request. Send it as a string.
- [Polymarket Get fee rate by path parameter](fee-rate-by-token-id.md) returns the fee rate with the token ID in the path instead of the request body.

### Pricing

$0.012 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/polymarket/fee-rate.json`](../../../catalog/models/polymarket/fee-rate.json) · Store page: https://www.sandbase.ai/model/polymarket/fee-rate
