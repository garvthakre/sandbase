# Sarvam AI Pricing and Plans API: pricing, parameters and code examples

`sarvam/get-pricing` · data API · Sarvam AI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sarvam-ai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sarvam%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current Sarvam AI plans (salary as you go, Pro, Growth, Business, Enterprise) and per-model INR token pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sarvam%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sarvam/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sarvam/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sarvam/get-pricing", {});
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
	result, err := c.Run(ctx, "sarvam/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sarvam/get-pricing` with the body above minus `model`.

## Details

This API returns current subscription plan details and per-million-token rate schedules for Sarvam AI language models in Indian Rupees (INR). It provides model identifiers, deployment statuses, token processing costs, and tier support channels. The endpoint requires an empty request body with no input parameters.

### Use cases

- Estimating token processing expenses for application development and budget forecasting.
- Evaluating subscription plan options against required support channels and platform usage needs.
- Looking up current input, output, and cache rates for specific model identifiers prior to routing traffic.
- Populating internal cost-tracking dashboards with current tier and token pricing tables.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sarvam/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "INR",
  "language_models": [
    {
      "cached_input_inr_per_1m": "₹0.25",
      "category": "sarvam",
      "input_inr_per_1m": "₹10",
      "model_id": "sarvam-105b",
      "model_name": "Sarvam 105B (sarvam-105b)",
      "output_inr_per_1m": "₹25",
      "status": "Serverless · Introductory pricing"
    }
  ],
  "plans": [
    {
      "best_for": "Prototyping & testing",
      "monthly_fee": "None",
      "plan": "Pay as you go",
      "support": "Community"
    }
  ],
  "source_url": "https://docs.sarvam.ai/api/getting-started/pricing.md",
  "summary": "What Sarvam AI APIs cost, how credits work, and the rate limits on each plan: per-token, per-minute and per-page prices in Indian Rupees, and free credits. R...",
  "title": "Pricing and credits"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The currency code applied across all pricing structures, reported as INR. |
| `language_models[].model_id` | The exact identifier string passed in inference requests to select the model. |
| `language_models[].input_inr_per_1m` | The processing rate per one million input tokens, returned as a formatted string with currency symbol. |
| `language_models[].output_inr_per_1m` | The processing rate per one million generated output tokens, returned as a formatted string with currency symbol. |
| `language_models[].cached_input_inr_per_1m` | The rate per one million input tokens when prompt caching applies, or an em dash when unsupported. |
| `language_models[].status` | The hosting availability and release tier status, such as serverless or introductory pricing. |
| `plans[].plan` | The tier name of the subscription plan. |
| `plans[].monthly_fee` | The recurring monthly base subscription fee for the tier as a formatted string. |
| `plans[].support` | The primary customer assistance channel provided with the subscription tier. |

### Notes

- The request body is empty and accepts no filter or pagination parameters.
- Monetary rates are returned as formatted strings containing currency symbols rather than raw numeric data types.
- Cross-reference model identifiers with [sarvam/list-models](list-models.md) to confirm functional capabilities alongside token rates.
- Data comes from Sarvam AI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sarvam/get-pricing.json`](../../../catalog/models/sarvam/get-pricing.json) · Store page: https://www.sandbase.ai/model/sarvam/get-pricing
