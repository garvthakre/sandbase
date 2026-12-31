# ElevenLabs Plan Pricing API: pricing, parameters and code examples

`elevenlabs/get-pricing` · data API · ElevenLabs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/elevenlabs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=elevenlabs%2Fget-pricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what an ElevenLabs plan costs, how many credits or agent minutes it includes, annual pricing, or the per-character and per-minute API rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=elevenlabs%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "elevenlabs/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('elevenlabs/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("elevenlabs/get-pricing", {});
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
	result, err := c.Run(ctx, "elevenlabs/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/elevenlabs/get-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | string |  | `all› (default), `plans›, `api› or `agents›.  |

## Details

This API retrieves pricing structures, tier details, and FAQ data directly from ElevenLabs pricing pages. It returns information across standard subscription plans, per-product API usage rates, and conversational agent allocations. Requests accept a single parameter to target a specific pricing category or retrieve all categories at once.

### Use cases

- Look up standard subscription tiers to find monthly costs, included credits, and annual billing discounts.
- Check per-character and per-minute usage rates across different text-to-speech and speech-to-text API models.
- Determine included call minutes, concurrency limits, and overage rates for conversational agent plans.
- Retrieve structured pricing FAQ content to display common billing answers or credit conversion rules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/elevenlabs/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | string | No | `all› (default), `plans›, `api› or `agents›. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475158949,
  "page": "all",
  "pages": [
    {
      "faqs": [
        {
          "answer": "On <a href=\"/creative\">ElevenCreative</a>, Free is $0 with 10,000 credits. Starter is $6 per month with 30,000 credits, Creator $22 with 121,000, Pro $99 wit...",
          "question": "How much does each ElevenCreative plan cost and what is included?"
        }
      ],
      "page": "plans",
      "plans": [
        {
          "annual_monthly_price_usd": null,
          "concurrent_calls": null,
          "included_minutes": null,
          "monthly_credits": 10000,
          "monthly_price_usd": 0,
          "name": "Free",
          "notes": [],
          "raw": "Free is $0 with 10,000 credits",
          "seats": null
        }
      ],
      "title": "Pricing",
      "url": "https://elevenlabs.io/pricing"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the pricing information was captured. |
| `page` | The requested pricing scope, which can be 'all', 'plans', 'api', or 'agents'. |
| `pages[].url` | URL of the specific pricing page represented in the current section. |
| `pages[].faqs` | List of question-and-answer objects addressing common billing and credit inquiries for the page. |
| `pages[].plans[].name` | Name of the subscription tier, such as 'Free', 'Starter', or 'Creator'. |
| `pages[].plans[].monthly_price_usd` | Standard monthly subscription price in US dollars. |
| `pages[].plans[].annual_monthly_price_usd` | Effective monthly cost in US dollars when billed on an annual cycle. |
| `pages[].plans[].monthly_credits` | Number of platform usage credits allocated per billing cycle. |
| `pages[].plans[].included_minutes` | Number of call minutes bundled into conversational agent subscription plans. |
| `pages[].plans[].concurrent_calls` | Maximum number of simultaneous active phone or web calls allowed under the agent plan. |

### Notes

- The `page` parameter defaults to `all`, but can be explicitly set to `plans`, `api`, or `agents` to narrow the response.
- Depending on the section, some plan metrics will be null; for example, API pages return an empty `plans` array with details stored inside `faqs`, while agent tiers track `included_minutes` instead of `monthly_credits`.
- For technical model specifications associated with these pricing tiers, query [elevenlabs/list-models](list-models.md).
- Data comes from ElevenLabs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/elevenlabs/get-pricing.json`](../../../catalog/models/elevenlabs/get-pricing.json) · Store page: https://www.sandbase.ai/model/elevenlabs/get-pricing
