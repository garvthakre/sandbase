# Fly.io Resource Pricing API: pricing, parameters and code examples

`fly/get-pricing` · data API · Fly.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fly-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fly%2Fget-pricing#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking current Fly.io Machine CPU/RAM, GPU, storage, or egress pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fly%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fly%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fly/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fly/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fly/get-pricing", {});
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
	result, err := c.Run(ctx, "fly/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fly/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter across pricing categories, items, or notes.  |

## Details

This API returns structured pricing information for Fly.io infrastructure resources, including Machines, GPUs, storage volumes, and data transfer. It takes an optional search string to filter entries across categories, item names, and notes.

### Use cases

- Estimating monthly infrastructure costs for different Fly.io Machine CPU and RAM sizes.
- Comparing GPU hardware tiers and billing rates for machine learning workloads.
- Calculating expected data transfer and egress expenses across application deployments.
- Automating cloud spend projections based on current storage and volume pricing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fly/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter across pricing categories, items, or notes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "category": "What you pay for",
      "item": "Started Machine, shared-cpu-1x with 256MB RAM",
      "notes": "Smallest Machine size. Billed by the second while running",
      "price": "$2.19/month"
    }
  ],
  "total_items": 49,
  "url": "https://docs.fly.io/about/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of pricing entries matching the request filter. |
| `items[].category` | The grouping or section name describing the billing type (for example, "What you pay for"). |
| `items[].item` | Name or specification of the resource tier, such as CPU, RAM, or machine type. |
| `items[].notes` | Additional billing details or conditions, or null if no additional notes apply. |
| `total_items` | The total count of pricing entries returned in the items array. |
| `url` | Web address of the official Fly.io documentation page where the pricing was published. |

### Notes

- Supplying an empty request object `{}` returns all available pricing entries.
- The `query` parameter performs a case-insensitive search across `category`, `item`, and `notes` fields.
- To plan multi-datacenter deployments alongside pricing, query available locations with [fly/list-regions](list-regions.md).
- Data comes from Fly.io and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fly/get-pricing.json`](../../../catalog/models/fly/get-pricing.json) · Store page: https://www.sandbase.ai/model/fly/get-pricing
