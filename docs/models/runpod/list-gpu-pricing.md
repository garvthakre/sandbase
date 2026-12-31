# RunPod GPU Cloud Pricing API: pricing, parameters and code examples

`runpod/list-gpu-pricing` · data API · RunPod · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/runpod.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=runpod%2Flist-gpu-pricing#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Comparing RunPod GPU cloud pricing (H100, A100, MI300X, RTX 4090, etc.) by VRAM or cloud tier.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Flist-gpu-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Flist-gpu-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "runpod/list-gpu-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('runpod/list-gpu-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("runpod/list-gpu-pricing", {});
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
	result, err := c.Run(ctx, "runpod/list-gpu-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/runpod/list-gpu-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cloud` | string |  | Optional cloud tier availability filter.  |
| `query` | string |  | Optional case-insensitive GPU name/ID filter (e.g. 'H100', 'A100').  |
| `min_memory_gb` | number |  | Optional minimum GPU VRAM in GB.  |

## Details

This API returns a list of RunPod cloud GPU types along with their VRAM capacity, cloud tier availability, and hourly rates. It accepts optional filter parameters for specific cloud tiers, minimum VRAM in gigabytes, or text search matching GPU model names and IDs. Passing an empty request body returns all available GPU configurations.

### Use cases

- Identify GPU models that meet a specific minimum VRAM requirement for deploying large machine learning models.
- Compare hourly pricing differences between Community Cloud and Secure Cloud deployments.
- Search for specific hardware lines, such as H100, A100, or MI300X, to check current tier availability.
- Monitor spot market bid prices and lowest uninterruptible rates across GPU models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/runpod/list-gpu-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cloud` | string | No | Optional cloud tier availability filter. |
| `min_memory_gb` | number | No | Optional minimum GPU VRAM in GB. |
| `query` | string | No | Optional case-insensitive GPU name/ID filter (e.g. 'H100', 'A100'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "community_cloud": false,
      "community_price": 0.5,
      "display_name": "MI300X",
      "id": "AMD Instinct MI300X OAM",
      "lowest_bid_price": null,
      "lowest_uninterruptable_price": null,
      "memory_gb": 192,
      "secure_cloud": true,
      "secure_price": 2.39
    }
  ],
  "total_gpus": 46,
  "url": "https://api.runpod.io/graphql"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of GPU models and their deployment specifications. |
| `items[].id` | The full hardware identifier of the GPU. |
| `items[].display_name` | The shorthand display name of the GPU model. |
| `items[].memory_gb` | Total GPU video memory per card, in gigabytes. |
| `items[].community_cloud` | Boolean indicating whether the GPU is available on the Community Cloud tier. |
| `items[].community_price` | Hourly rate for the GPU on the Community Cloud tier. |
| `items[].secure_cloud` | Boolean indicating whether the GPU is available on the Secure Cloud tier. |
| `items[].secure_price` | Hourly rate for the GPU on the Secure Cloud tier. |
| `items[].lowest_uninterruptable_price` | The lowest active hourly rate for an on-demand, non-preemptible instance, or null if unavailable. |
| `total_gpus` | The total count of GPU models returned by the query. |

### Notes

- All request parameters are optional; submitting an empty JSON object returns all GPU options.
- The query parameter matches case-insensitively against GPU names and IDs.
- Fields such as lowest_bid_price and lowest_uninterruptable_price return null when no instances of that type are available.
- For non-GPU virtual machines, see [runpod/list-cpu-flavors](list-cpu-flavors.md).
- Data comes from RunPod and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/runpod/list-gpu-pricing.json`](../../../catalog/models/runpod/list-gpu-pricing.json) · Store page: https://www.sandbase.ai/model/runpod/list-gpu-pricing
