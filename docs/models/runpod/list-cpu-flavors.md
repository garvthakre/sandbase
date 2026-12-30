# RunPod List CPU Flavors API: pricing, parameters and code examples

`runpod/list-cpu-flavors` · data API · RunPod · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/runpod.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=runpod%2Flist-cpu-flavors#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking RunPod CPU pod families (Compute-Optimized, General Purpose, Memory-Optimized).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Flist-cpu-flavors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=runpod%2Flist-cpu-flavors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "runpod/list-cpu-flavors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('runpod/list-cpu-flavors', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("runpod/list-cpu-flavors", {});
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
	result, err := c.Run(ctx, "runpod/list-cpu-flavors", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/runpod/list-cpu-flavors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter across flavor ID, group, or display name.  |

## Details

This API returns a list of RunPod CPU instance flavors along with their configuration limits, including vCPU bounds, memory ratios, and disk caps. It accepts an optional case-insensitive search query to filter flavors by ID, group, or display name. An empty request body returns all available CPU flavor profiles.

### Use cases

- Select an appropriate CPU family based on the required RAM-to-vCPU multiplier.
- Validate minimum and maximum vCPU bounds before requesting an instance deployment.
- Calculate maximum allowable disk storage limits based on target vCPU allocations.
- Filter CPU instance types by group or display name to populate resource configuration menus.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/runpod/list-cpu-flavors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter across flavor ID, group, or display name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "disk_limit_per_vcpu": 10,
      "display_name": "Compute-Optimized",
      "group_name": "CPU3",
      "id": "cpu3c",
      "max_vcpu": 32,
      "min_vcpu": 2,
      "ram_multiplier": 2,
      "vcpu_burstable": false
    }
  ],
  "total_flavors": 6,
  "url": "https://api.runpod.io/graphql"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of available CPU instance flavor profiles. |
| `items[].id` | Unique string identifier for the CPU flavor, such as cpu3c. |
| `items[].display_name` | Descriptive name of the instance profile category, such as Compute-Optimized or General Purpose. |
| `items[].group_name` | Hardware generation or family grouping for the flavor. |
| `items[].min_vcpu` | Minimum number of vCPUs required to provision this flavor. |
| `items[].max_vcpu` | Maximum number of vCPUs that can be assigned to this flavor. |
| `items[].ram_multiplier` | Memory allocation ratio specifying gigabytes of RAM provided per vCPU. |
| `items[].disk_limit_per_vcpu` | Maximum allowable disk storage in gigabytes per allocated vCPU. |
| `items[].vcpu_burstable` | Boolean flag indicating whether CPU performance can burst above baseline allocation. |
| `total_flavors` | Total number of CPU flavors matching the request. |

### Notes

- The optional `query` parameter matches substrings across the `id`, `group_name`, and `display_name` fields without case sensitivity.
- If a search term matches no flavors, the API returns an empty `items` list and `total_flavors` set to 0.
- To look up GPU instance profiles and costs, use [runpod/list-gpu-pricing](list-gpu-pricing.md).
- Data comes from RunPod and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/runpod/list-cpu-flavors.json`](../../../catalog/models/runpod/list-cpu-flavors.json) · Store page: https://www.sandbase.ai/model/runpod/list-cpu-flavors
