# Higgsfield Pricing and Plans API: pricing, parameters and code examples

`higgsfield/get-pricing` · data API · Higgsfield · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/higgsfield.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=higgsfield%2Fget-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what Higgsfield costs, which plan includes a model, how many credits a Kling, Seedance, Veo or Nano Banana generation uses, or which plans are offered for Higgsfield MCP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=higgsfield%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "higgsfield/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('higgsfield/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("higgsfield/get-pricing", {});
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
	result, err := c.Run(ctx, "higgsfield/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/higgsfield/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `plan_set` | string |  | tier_1 (default, US and other tier-1 countries), tier_2, tier_3, or mcp (plans offered for Higgsfield MCP/CLI).  |
| `billing_period` | string |  | monthly (default) or annual.  |

## Details

Returns Higgsfield subscription tiers, monthly credit allocations, seat limits, and a feature matrix detailing per-model credit costs across video, image, and lipsync tools. It accepts an optional billing period and a plan set parameter to view regional or command-line developer tiers.

### Use cases

- Checking credit consumption rates for individual video, image, and lipsync generation models.
- Comparing concurrency limits and monthly credit allowances across subscription tiers.
- Retrieving active plan structures and discount configurations for specific geographic tiers.
- Looking up subscription options and quotas designated for Higgsfield MCP and CLI users.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/higgsfield/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `billing_period` | string | No | monthly (default) or annual. |
| `plan_set` | string | No | tier_1 (default, US and other tier-1 countries), tier_2, tier_3, or mcp (plans offered for Higgsfield MCP/CLI). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "billing_period": "monthly",
  "categories": [
    {
      "description": "Top-tier models to generate short videos from prompts, images, or clips",
      "features": [
        {
          "credit_cost": null,
          "name": "Concurrent Generations",
          "plans": [
            {
              "included": true,
              "plan_type": "free",
              "value": "1 concurrent generation"
            }
          ]
        }
      ],
      "name": "Video",
      "slug": "video"
    }
  ],
  "currency": "usd",
  "observed_at_ms": 1798475023568,
  "plan_set": "tier_1",
  "plan_set_key": "ps_a3",
  "plans": [
    {
      "billed_price": 0,
      "billing_period": "monthly",
      "credits_per_month": 0,
      "discount": null,
      "id": "9adee0f0-0545-41bb-ab38-ed430d13a5e4",
      "list_monthly_price": 0,
      "monthly_price": 0,
      "name": "Free",
      "plan_type": "free",
      "renew_monthly_price": 0,
      "seats": 1
    }
  ],
  "pricing_url": "https://higgsfield.ai/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code used for all plan pricing figures. |
| `plans[].name` | Display name of the subscription plan. |
| `plans[].credits_per_month` | Number of generation credits allocated to the account each month. |
| `plans[].seats` | Total user seats permitted under the subscription tier. |
| `plans[].discount.percent_off` | Percentage reduction applied against the base list price, or null if no discount applies. |
| `categories[].name` | Group name for the feature set, such as Video, Image, or Lipsync Studio. |
| `categories[].features[].credit_cost.credits` | Number of credits charged to run a single generation job on the model. |
| `categories[].features[].credit_cost.per` | Unit of generation measured against the credit cost, such as per image or per 5 seconds of video. |
| `categories[].features[].plans[].value` | Calculated output capacity or permission level available under the specified plan. |

### Notes

- Accepts billing_period ('monthly' or 'annual') and plan_set ('tier_1', 'tier_2', 'tier_3', or 'mcp'), which default to monthly billing for tier-1 countries when left empty.
- All monetary figures exclude value-added tax (VAT), and temporary web-only promotional unlimited generation packages are excluded.
- To track new models or tier changes over time, refer to [higgsfield/get-changelog](get-changelog.md).
- Data comes from Higgsfield and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/higgsfield/get-pricing.json`](../../../catalog/models/higgsfield/get-pricing.json) · Store page: https://www.sandbase.ai/model/higgsfield/get-pricing
