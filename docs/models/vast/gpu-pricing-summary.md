# Vast.ai Gpu Pricing Summary API: pricing, parameters and code examples

`vast/gpu-pricing-summary` · data API · Vast.ai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vast-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vast%2Fgpu-pricing-summary#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing live market pricing across GPU tiers on Vast.ai without scanning individual host listings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fgpu-pricing-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fgpu-pricing-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vast/gpu-pricing-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vast/gpu-pricing-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vast/gpu-pricing-summary", {});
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
	result, err := c.Run(ctx, "vast/gpu-pricing-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vast/gpu-pricing-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of GPU tiers to return (default 20, max 100).  |
| `gpu_name` | string |  | Optional exact GPU model name to summarize.  |
| `offer_type` | string |  | Rental type: 'on-demand' (default) or 'bid'.  |

## Details

This API returns aggregated hourly USD pricing metrics—including minimum, median, mean, and maximum rates—across live GPU tiers grouped by model and GPU count. It accepts optional parameters to filter by GPU model name, select between on-demand and bid rental types, and limit the number of tiers returned.

### Use cases

- Benchmarking current hourly market rental rates across multiple GPU hardware tiers.
- Estimating operational compute budgets for machine learning training or inference tasks.
- Identifying the lowest-cost GPU models currently available for provisioning.
- Comparing price distributions between on-demand and bid pricing models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vast/gpu-pricing-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `gpu_name` | string | No | Optional exact GPU model name to summarize. |
| `limit` | number | No | Maximum number of GPU tiers to return (default 20, max 100). |
| `offer_type` | string | No | Rental type: 'on-demand' (default) or 'bid'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "gpu_name": null,
  "offer_type": "on-demand",
  "sampled_offers": 64,
  "source_url": "https://console.vast.ai/api/v0/bundles/",
  "tiers": [
    {
      "avg_dph": 0.1414,
      "gpu_name": "RTX 5060 Ti",
      "gpu_ram_gb": 7.96,
      "max_dph": 0.1969,
      "median_dph": 0.1311,
      "min_dph": 0.0963,
      "num_gpus": 1,
      "offer_count": 3
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `gpu_name` | The filtered GPU model name specified in the request, or null if all models are included. |
| `offer_type` | The rental agreement type analyzed, such as on-demand or bid. |
| `sampled_offers` | Total number of live host offers aggregated to produce the summary. |
| `tiers[].gpu_name` | The specific GPU model name for this aggregation tier. |
| `tiers[].gpu_ram_gb` | VRAM capacity per individual GPU in gigabytes. |
| `tiers[].num_gpus` | Number of GPUs present in the aggregated instance tier. |
| `tiers[].offer_count` | Number of active machine listings matching this tier configuration. |
| `tiers[].min_dph` | Lowest observed rental rate in dollars per hour. |
| `tiers[].median_dph` | Median observed rental rate in dollars per hour. |
| `tiers[].avg_dph` | Mean observed rental rate in dollars per hour. |

### Notes

- The limit parameter accepts integer values from 1 to 100 and defaults to 20 returned tiers.
- The offer_type parameter only accepts 'on-demand' or 'bid'.
- To browse and filter individual machine listings rather than aggregate pricing tiers, use [vast/search-gpu-offers](search-gpu-offers.md).
- Data comes from Vast.ai and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vast/gpu-pricing-summary.json`](../../../catalog/models/vast/gpu-pricing-summary.json) · Store page: https://www.sandbase.ai/model/vast/gpu-pricing-summary
