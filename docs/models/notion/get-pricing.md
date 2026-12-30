# Notion Docs, Help Center, Get Pricing API: pricing, parameters and code examples

`notion/get-pricing` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fget-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what Notion costs, compare plans, or check plan limits (file uploads, page history, guests, AI features, admin and security controls) without clicking the monthly/annual toggle.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/get-pricing", {});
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
	result, err := c.Run(ctx, "notion/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `include_features` | boolean |  | Include the feature comparison grid. Defaults to true.  |

## Details

This API returns subscription plan tiers, billing structures, add-on products, and feature comparison tables from Notion's pricing page. It provides both monthly and annualized list rates for each tier alongside specific quota limits. The endpoint accepts an optional boolean flag to include or exclude the detailed feature comparison matrix.

### Use cases

- Track changes to base subscription rates and billing options across Notion tiers over time.
- Compare workspace storage caps, file upload limits, and permissions between Free, Plus, and Business tiers.
- Retrieve current billing rates for standalone add-ons such as Notion AI credit packs.
- Power internal software procurement dashboards with up-to-date plan feature matrices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_features` | boolean | No | Include the feature comparison grid. Defaults to true. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "US",
  "currency": "USD",
  "feature_columns": [
    "Free"
  ],
  "feature_count": 59,
  "features": [
    {
      "description": "Blocks are pieces of content you add to a page (e.g. to-do checkboxes, paragraphs, bullet points, etc.).",
      "feature": "Block storage",
      "section": "Content",
      "values": [
        {
          "included": true,
          "plan": "Free",
          "value": "Limited"
        }
      ]
    }
  ],
  "observed_at_ms": 1798475104633,
  "other_products": [
    {
      "annual_price": 96,
      "annual_price_id": "ai_add_on_standard_yearly_96",
      "monthly_price": 10,
      "monthly_price_id": "ai_add_on_standard_monthly_10",
      "product": "ai"
    }
  ],
  "plans": [
    {
      "annual_price": 0,
      "annual_price_id": null,
      "annual_price_per_month": 0,
      "description": "For individuals to organize personal projects and life.",
      "display_price": "$0",
      "display_unit": "per seat / month",
      "key": "free",
      "monthly_price": 0,
      "monthly_price_id": null,
      "plan": "Free",
      "recommended": false
    }
  ],
  "source_url": "https://www.notion.com/pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO currency code representing the currency used for all returned pricing amounts. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the pricing data was captured. |
| `plans[].plan` | Name of the subscription tier, such as Free, Plus, or Business. |
| `plans[].monthly_price` | Cost per billing unit when billed month-to-month. |
| `plans[].annual_price_per_month` | Effective monthly cost per seat when paying as an annual upfront total. |
| `other_products[].product` | Identifier for supplementary add-ons and packs outside standard tiers, such as AI features. |
| `features[].section` | Category name grouping related capabilities within the feature grid, such as Content. |
| `features[].feature` | Name of the specific capability, entitlement, or limit being evaluated. |
| `features[].values[].value` | Specific limit or text descriptor for a plan, or null if the feature is defined strictly by inclusion. |
| `features[].values[].included` | Boolean indicating whether the feature or allowance is active for the associated plan. |

### Notes

- Setting the `include_features` request parameter to `false` omits the `features` array and `feature_columns` from the payload.
- Pricing amounts reflect the default United States locale configuration in USD.
- When researching specific tier capabilities, you can find full functional explanations using [notion/search-docs](search-docs.md) or [notion/help-article](help-article.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/get-pricing.json`](../../../catalog/models/notion/get-pricing.json) · Store page: https://www.sandbase.ai/model/notion/get-pricing
