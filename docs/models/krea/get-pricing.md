# Krea AI Video & Image Studio Pricing & Plans API: pricing, parameters and code examples

`krea/get-pricing` · data API · Krea AI Video & Image Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/krea-ai-video-image-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=krea%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current Krea subscription tiers, monthly/annual prices, compute units, and billing FAQ answers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "krea/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('krea/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("krea/get-pricing", {});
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
	result, err := c.Run(ctx, "krea/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/krea/get-pricing` with the body above minus `model`.

## Details

This API returns Krea AI subscription plan details, compute unit limits, and common billing FAQs. It requires no request parameters and returns all current tier configurations in a single payload.

### Use cases

- Displaying current Krea subscription tiers and compute unit allocations inside a cost calculator.
- Comparing monthly versus yearly billing costs across different Krea plans.
- Extracting answers to common billing, credit consumption, and feature allocation questions.
- Monitoring updates to plan names, quotas, and feature inclusions over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/krea/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "AI creative tools for everyone",
  "faqs": [
    {
      "answer": "List prices in US dollars, before any discount or promotion: Free: $0, with 100 compute units per day. Basic: $9 per month billed monthly, or $5.25 per month...",
      "question": "How much does each Krea plan cost?"
    }
  ],
  "name": "Krea",
  "plans": [
    {
      "availability": "InStock",
      "currency": "USD",
      "description": "100 compute units per day",
      "name": "Free",
      "price": 0
    }
  ],
  "url": "https://www.krea.ai/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The name of the service or platform. |
| `description` | A brief overview describing the platform. |
| `url` | The canonical web URL for the pricing page. |
| `plans[].name` | The name of the subscription tier, often including the billing frequency. |
| `plans[].price` | The numeric subscription cost for the tier. |
| `plans[].currency` | The currency code for the plan cost, such as USD. |
| `plans[].description` | A description of compute unit allocations and rate limits for the plan. |
| `plans[].availability` | The availability status of the plan, such as InStock. |
| `faqs[].question` | The pricing or plan question being addressed. |
| `faqs[].answer` | The explanatory answer detailing plan costs, unit consumption, or inclusions. |

### Notes

- This endpoint takes an empty JSON object as its request body and accepts no parameters.
- Plan descriptions specify compute allowances either per day or per month depending on the tier.
- To look up available generation models alongside pricing data, use [krea/list-models](list-models.md).
- Data comes from Krea AI Video & Image Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/krea/get-pricing.json`](../../../catalog/models/krea/get-pricing.json) · Store page: https://www.sandbase.ai/model/krea/get-pricing
