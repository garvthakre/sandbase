# xAI Consumer Plans API: pricing, parameters and code examples

`x-ai/consumer-plans` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Fconsumer-plans#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare SuperGrok and X plans, find what a plan includes (Grok Bot, Imagine video, API access, usage multiple) or its price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fconsumer-plans#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Fconsumer-plans#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/consumer-plans"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/consumer-plans', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/consumer-plans", {});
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
	result, err := c.Run(ctx, "x-ai/consumer-plans", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/consumer-plans` with the body above minus `model`.

## Details

This API returns the current consumer and team subscription plans for Grok, including monthly rates, signup checkout links, and full feature comparison matrices. It requires no request parameters or body.

### Use cases

- Display a side-by-side feature comparison table across Grok subscription tiers.
- Retrieve direct checkout and registration URLs for specific subscription plans.
- Verify feature allocations such as usage multipliers and image generation allowances per plan.
- Audit updates to subscription tier terms, seat billing rules, and pricing conditions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/consumer-plans" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "faq": [],
  "features": [
    {
      "feature": "Usage",
      "group": null,
      "values": [
        {
          "included": null,
          "plan": "Free",
          "text": "Limited"
        }
      ]
    }
  ],
  "notes": "Prices shown do not include applicable taxes or fees (e.g. VAT). View usage charges . Cancel anytime , at least 24 hours prior to renewal to avoid additional...",
  "observed_at_ms": 1798475047095,
  "plans": [
    {
      "monthly_usd": 0,
      "name": "Free",
      "per_user": false,
      "price": "$0 /month",
      "signup_url": "https://grok.com/?referrer=pricing"
    }
  ],
  "url": "https://grok.com/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `plans[].name` | Name of the subscription tier, such as Free, Plus, or Premium. |
| `plans[].monthly_usd` | Monthly base cost converted to US dollars as a numeric value. |
| `plans[].per_user` | Boolean indicating whether billing is calculated on a per-seat basis. |
| `plans[].signup_url` | Direct URL to register or upgrade to the respective tier. |
| `features[].group` | Category header grouping the feature in the comparison matrix, or null if unassigned. |
| `features[].feature` | Name of the specific feature or limit being compared. |
| `features[].values[].text` | Text description of the feature availability or limit for the associated plan. |
| `features[].values[].included` | Boolean indicating whether the feature is included, or null if access is defined purely by text. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the tier data was recorded. |

### Notes

- Requests do not require query parameters or a request body.
- The `faq` array may return empty when the target page does not display expandable FAQ content.
- For token-based API developer rates rather than consumer subscriptions, refer to [x-ai/model-pricing](model-pricing.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/consumer-plans.json`](../../../catalog/models/x-ai/consumer-plans.json) · Store page: https://www.sandbase.ai/model/x-ai/consumer-plans
