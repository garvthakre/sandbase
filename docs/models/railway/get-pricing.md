# Railway Pricing and Plans API: pricing, parameters and code examples

`railway/get-pricing` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what Railway costs: plan fees (Free, Hobby, Pro, Enterprise), what is included, per-GB and per-vCPU rates, and plan limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-pricing", {});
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
	result, err := c.Run(ctx, "railway/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-pricing` with the body above minus `model`.

## Details

Returns Railway's current pricing plans, usage-based resource rates, platform limits, and frequently asked questions. It takes no request parameters and outputs structured pricing data as published on Railway's pricing page.

### Use cases

- Compare subscription tiers and resource allocations across Free, Hobby, and Pro plans.
- Calculate estimated infrastructure costs using per-second memory, vCPU, and storage rates.
- Verify project quotas such as concurrent builds, custom domain allowances, and maximum volume sizes.
- Fetch answers to common billing and plan transition questions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Pay only for what your app uses, by the second. No overprovisioning, no idle markup.",
  "faq": [
    {
      "answer": "Free is for trying Railway and running a small app at no cost. Hobby is for indie hackers and developers to build and deploy personal projects. Pro is for pr...",
      "question": "Which plan is right for me?"
    }
  ],
  "observed_at_ms": 1798475313712,
  "plans": [
    {
      "included_usage": "$5 one-time credit (30 days)",
      "log_history": "7 days",
      "max_per_service": "2 vCPU / 1 GB",
      "monthly_fee": "$0",
      "plan": "Free Trial",
      "replicas": "2"
    }
  ],
  "platform_limits": [
    {
      "concurrent_builds": "3",
      "custom_domains": "1",
      "max_volume_size": "500 MB",
      "members_per_project": "3",
      "plan": "Free Trial",
      "projects": "2",
      "services": "5"
    }
  ],
  "sandbox_rates": [],
  "source_url": "https://railway.com/pricing.md",
  "tables": [
    {
      "columns": [
        "Plan"
      ],
      "rows": [
        [
          "Free Trial"
        ]
      ],
      "section": "Plans"
    }
  ],
  "title": "Railway Pricing",
  "url": "https://railway.com/pricing",
  "usage_rates": [
    {
      "per_month": "$10 per GB",
      "rate": "$0.00000386 per GB/s",
      "resource": "Memory"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `plans[].plan` | The name of the subscription plan. |
| `plans[].monthly_fee` | Base recurring cost charged per month for the plan. |
| `plans[].included_usage` | Credit amount or usage allowance bundled with the plan. |
| `plans[].max_per_service` | Maximum CPU and memory resources allowed per individual service. |
| `platform_limits[].concurrent_builds` | Maximum number of simultaneous image builds permitted under the plan. |
| `platform_limits[].max_volume_size` | Storage limit for persistent volumes attached to services. |
| `usage_rates[].rate` | Per-second billing unit cost for the specified resource. |
| `usage_rates[].per_month` | Estimated approximate monthly cost for one unit of continuous resource consumption. |
| `faq[].question` | Text of the pricing or plan-related question. |
| `tables[].rows` | Raw grid data representing formatted pricing tables from the source documentation. |

### Notes

- The endpoint accepts an empty JSON object as its request body.
- Timestamps are expressed as millisecond Unix epochs in observed_at_ms.
- For detailed narrative explanations of billing mechanics, use [railway/get-doc-page](get-doc-page.md) with the path 'pricing/plans'.
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-pricing.json`](../../../catalog/models/railway/get-pricing.json) · Store page: https://www.sandbase.ai/model/railway/get-pricing
