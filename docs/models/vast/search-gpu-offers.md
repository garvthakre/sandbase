# Vast.ai GPU Instance Offers API: pricing, parameters and code examples

`vast/search-gpu-offers` · data API · Vast.ai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vast-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vast%2Fsearch-gpu-offers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding real-time GPU cloud instances, hourly prices, VRAM, DLPerf, bandwidth, and locations on Vast.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fsearch-gpu-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vast%2Fsearch-gpu-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vast/search-gpu-offers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vast/search-gpu-offers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vast/search-gpu-offers", {});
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
	result, err := c.Run(ctx, "vast/search-gpu-offers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vast/search-gpu-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort order (default 'price_asc').  |
| `limit` | number |  | Maximum number of offers to return (default 20, max 100).  |
| `gpu_name` | string |  | Optional exact GPU model name (e.g. 'RTX 4090', 'H100 SXM', 'A100 SXM4', 'RTX 3090').  |
| `num_gpus` | number |  | Optional exact number of GPUs per instance.  |
| `offer_type` | string |  | Rental type: 'on-demand' (default) or 'bid' (interruptible).  |
| `verified_only` | boolean |  | Restrict to verified hosts only (default true).  |
| `min_gpu_ram_gb` | number |  | Optional minimum VRAM per GPU in GB.  |
| `max_price_per_hour` | number |  | Optional maximum total hourly price in USD.  |

## Details

The Vast.ai Search Gpu Offers API returns currently available GPU rental instances along with their hardware specifications, network speeds, and hourly rates. It accepts optional filtering criteria such as GPU model name, GPU count, minimum VRAM, maximum price per hour, and rental type. When called without parameters, it returns verified on-demand instances sorted by ascending price.

### Use cases

- Locate available instances equipped with a specific GPU model such as an RTX 4090 or A100.
- Filter rentable machines by minimum VRAM and disk space thresholds for training machine learning models.
- Identify instances below a target hourly rate using fixed on-demand or interruptible bid pricing.
- Select high-bandwidth host machines in specific geographic regions to reduce data transfer latency.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vast/search-gpu-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `gpu_name` | string | No | Optional exact GPU model name (e.g. 'RTX 4090', 'H100 SXM', 'A100 SXM4', 'RTX 3090'). |
| `limit` | number | No | Maximum number of offers to return (default 20, max 100). |
| `max_price_per_hour` | number | No | Optional maximum total hourly price in USD. |
| `min_gpu_ram_gb` | number | No | Optional minimum VRAM per GPU in GB. |
| `num_gpus` | number | No | Optional exact number of GPUs per instance. |
| `offer_type` | string | No | Rental type: 'on-demand' (default) or 'bid' (interruptible). |
| `sort` | string | No | Sort order (default 'price_asc'). |
| `verified_only` | boolean | No | Restrict to verified hosts only (default true). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "gpu_name": null,
  "offer_type": "on-demand",
  "offers": [
    {
      "cpu_cores": 5,
      "cpu_ram_gb": 6.83,
      "cuda_max_good": 13,
      "disk_space_gb": 19.34,
      "dlperf": 1.02,
      "dlperf_per_dollar": 33.51,
      "dph_base": 0.0267,
      "dph_total": 0.0304,
      "flops_per_dollar": 92.84,
      "geolocation": "Nevada, US",
      "gpu_name": "Quadro P2000",
      "gpu_ram_gb": 5,
      "id": 60729326,
      "inet_down_mbps": 563.9,
      "inet_up_mbps": 488.9,
      "is_bid": false,
      "num_gpus": 1,
      "reliability": 0.9933,
      "verified": true
    }
  ],
  "source_url": "https://console.vast.ai/api/v0/bundles/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of offers returned in the current response. |
| `offers[].id` | Unique integer identifier for the specific host machine offer. |
| `offers[].gpu_name` | Hardware model name of the installed graphics card. |
| `offers[].num_gpus` | Count of GPUs provisioned on the machine. |
| `offers[].gpu_ram_gb` | Video memory per GPU measured in gigabytes. |
| `offers[].dph_total` | Total hourly cost to rent the instance, including storage and base host fees. |
| `offers[].dlperf` | Deep learning performance benchmark score relative to baseline hardware. |
| `offers[].geolocation` | Geographic location of the host machine, typically formatted as region and country code. |
| `offers[].inet_down_mbps` | Measured internet download bandwidth in megabits per second. |
| `offers[].reliability` | Historical uptime and connection reliability score for the host, expressed as a decimal up to 1.0. |

### Notes

- The `limit` parameter controls the number of results returned, supporting up to a maximum of 100 offers.
- The `offer_type` parameter accepts either 'on-demand' for guaranteed instances or 'bid' for interruptible instances.
- Use [vast/gpu-pricing-summary](gpu-pricing-summary.md) if you need aggregated market rates across GPU types rather than individual machine listings.
- Data comes from Vast.ai and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vast/search-gpu-offers.json`](../../../catalog/models/vast/search-gpu-offers.json) · Store page: https://www.sandbase.ai/model/vast/search-gpu-offers
