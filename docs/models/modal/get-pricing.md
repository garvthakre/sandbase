# Modal GPU Compute Pricing API: pricing, parameters and code examples

`modal/get-pricing` · data API · Modal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/modal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=modal%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking Modal's current GPU compute prices (B200, H200, H100, A100, L40S, A10, L4, T4) in USD per second and per hour.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=modal%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "modal/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('modal/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("modal/get-pricing", {});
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
	result, err := c.Run(ctx, "modal/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/modal/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional substring filter for GPU model name (e.g. 'H100', 'A100', 'B200', 'T4').  |

## Details

This API returns current serverless GPU compute rates from Modal, providing costs in USD per second and per hour. It accepts an optional substring query to filter by GPU model name or returns all pricing tiers if omitted.

### Use cases

- Estimating cloud compute budgets for machine learning training and inference runs.
- Comparing hourly and per-second expenses across different hardware architectures.
- Selecting appropriate GPU tiers programmatically before dispatching serverless workloads.
- Monitoring real-time cost variations across supported GPU hardware.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/modal/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional substring filter for GPU model name (e.g. 'H100', 'A100', 'B200', 'T4'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 11,
  "gpus": [
    {
      "name": "Nvidia B300",
      "price_per_hour_usd": 8.9892,
      "price_per_second_usd": 0.002497,
      "unit": "/ sec"
    }
  ],
  "query": null,
  "source_url": "https://modal.com/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of GPU pricing entries returned in the response. |
| `gpus[]` | List of GPU models and their associated compute rates. |
| `gpus[].name` | Hardware name and model of the GPU. |
| `gpus[].price_per_hour_usd` | Calculated rate to run the GPU for one hour, represented in USD. |
| `gpus[].price_per_second_usd` | Base rate to run the GPU for one second, represented in USD. |
| `gpus[].unit` | Billing time unit associated with the base charge, such as '/ sec'. |
| `query` | The search substring applied to filter the GPU list, or null if no filter was passed. |
| `source_url` | Web page URL where the underlying pricing data is published. |

### Notes

- Send an empty JSON object in the request body to receive the complete list of available GPUs.
- The `query` parameter matches against model names as a substring (such as 'H100' or 'B200').
- To look up implementation details and GPU setup guides, refer to [modal/search-docs](search-docs.md) or [modal/get-doc](get-doc.md).
- Data comes from Modal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/modal/get-pricing.json`](../../../catalog/models/modal/get-pricing.json) · Store page: https://www.sandbase.ai/model/modal/get-pricing
