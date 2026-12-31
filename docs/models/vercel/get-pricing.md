# Vercel Plan Pricing API: pricing, parameters and code examples

`vercel/get-pricing` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Fget-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what a Vercel plan costs, what usage is included (CDN requests, data transfer, function CPU, ISR, Blob, Sandbox, builds) and the overage price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/get-pricing", {});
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
	result, err := c.Run(ctx, "vercel/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the row's group, section, feature or description, e.g. `active cpu`.  |
| `group` | string |  | Pricing group name or part of it, e.g. `Compute`, `Delivery Network`, `Observability`.  |
| `include_faqs` | boolean |  | Include the pricing FAQs. Defaults to true.  |

## Details

Returns Vercel plan tiers, pricing table entries, and pricing FAQs parsed from Vercel's pricing documentation. It accepts optional filters to search rows by text, narrow entries by group, or toggle whether FAQs are included in the response.

### Use cases

- Look up base subscription rates and target audiences for Hobby, Pro, and Enterprise tiers.
- Inspect included resource allowances and overage rates for compute, CDN, and storage across plans.
- Check Token Pass limits and pricing multipliers for supported AI models.
- Retrieve official answers to frequently asked billing and invoicing questions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `group` | string | No | Pricing group name or part of it, e.g. `Compute`, `Delivery Network`, `Observability`. |
| `include_faqs` | boolean | No | Include the pricing FAQs. Defaults to true. |
| `q` | string | No | Words that must all appear in the row's group, section, feature or description, e.g. `active cpu`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 174,
  "faqs": [
    {
      "answer": "All prices shown are in USD and exclude value-added tax (VAT), goods and services tax (GST), and other applicable taxes. Taxes are calculated based on your b...",
      "question": "What currency are Vercel prices shown in, and do they include taxes?"
    }
  ],
  "groups": [
    "Plans"
  ],
  "items": [
    {
      "description": null,
      "docs_url": null,
      "feature": "GLM 5.3",
      "group": "Plans",
      "section": "Token Pass",
      "values": [
        {
          "included": null,
          "plan": "Token Pass ($5/mo)",
          "price": "$100 (20×)",
          "text": "$100 (20×)"
        }
      ]
    }
  ],
  "listed_count": 174,
  "observed_at_ms": 1798475370047,
  "plan_names": [
    "Hobby"
  ],
  "plans": [
    {
      "best_for": "The perfect starting place for your web app.",
      "name": "Hobby",
      "price": "$0/mo."
    }
  ],
  "query": {
    "group": null,
    "include_faqs": true,
    "q": null
  },
  "source_url": "https://vercel.com/pricing.md"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of pricing feature rows matching the request query. |
| `plans[].name` | Name of the subscription tier, such as Hobby, Pro, or Enterprise. |
| `plans[].price` | Monthly base cost string for the plan, including currency symbol and cadence (or 'Custom'). |
| `items[].feature` | Name of the specific service feature or resource row being priced. |
| `items[].group` | Top-level category name for the feature row, such as 'Plans' or 'Compute'. |
| `items[].section` | Subcategory within the group that the pricing row belongs to. |
| `items[].values[].plan` | Plan or pass name associated with this specific pricing metric. |
| `items[].values[].price` | Overage or usage rate string for the feature under the specified plan, or null if not applicable. |
| `faqs[].question` | The billing or platform question addressed in the FAQ section. |
| `observed_at_ms` | Unix timestamp in milliseconds when the pricing data was captured. |

### Notes

- Setting `include_faqs` to false omits the `faqs` array from the output.
- The `q` parameter performs a substring search across the `group`, `section`, `feature`, and `description` fields.
- To explore model parameters for AI Gateway features listed under Token Pass, use [vercel/get-ai-gateway-model](get-ai-gateway-model.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/get-pricing.json`](../../../catalog/models/vercel/get-pricing.json) · Store page: https://www.sandbase.ai/model/vercel/get-pricing
