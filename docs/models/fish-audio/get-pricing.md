# Fish Audio Pricing Plans API: pricing, parameters and code examples

`fish-audio/get-pricing` · data API · Fish Audio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fish-audio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fish-audio%2Fget-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving Fish Audio Free, Plus, and Pro plan prices, billing options, descriptions, and user ratings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fget-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fish-audio%2Fget-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fish-audio/get-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fish-audio/get-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fish-audio/get-pricing", {});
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
	result, err := c.Run(ctx, "fish-audio/get-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fish-audio/get-pricing` with the body above minus `model`.

## Details

This API returns current subscription plans for Fish Audio, including tier names, descriptions, billing offers, and aggregated user ratings. It requires no input parameters or request body fields.

### Use cases

- Displaying up-to-date Fish Audio tier descriptions and costs in a software comparison tool.
- Comparing monthly and yearly billing options across different subscription tiers.
- Monitoring plan pricing changes and feature adjustments over time.
- Extracting user rating values and review counts for each subscription plan.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fish-audio/get-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "organization": "Fish Audio",
  "plans": [
    {
      "description": "Experience realistic AI voice technology.",
      "name": "Fish Audio Free Tier",
      "offers": [
        {
          "currency": "USD",
          "name": null,
          "price": "0"
        }
      ],
      "rating_count": 28000,
      "rating_value": "4.3"
    }
  ],
  "url": "https://fish.audio/plan/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `organization` | The name of the service provider offering the subscription plans. |
| `url` | The source webpage URL where the plan details are published. |
| `plans[].name` | The display name of the subscription plan tier. |
| `plans[].description` | A summary of features, limits, and usage rights included with the plan. |
| `plans[].rating_count` | The total number of user ratings recorded for the tier. |
| `plans[].rating_value` | The average user rating score for the tier, represented as a decimal string. |
| `plans[].offers[].name` | The label identifying the billing cycle, such as monthly or yearly, or null for free tiers. |
| `plans[].offers[].price` | The cost associated with the offer, represented as a numeric string. |
| `plans[].offers[].currency` | The three-letter ISO currency code used for the offer price, such as USD. |

### Notes

- The request body must be an empty JSON object.
- Prices are returned as numeric strings rather than numbers.
- The free tier's offer name field is null as it does not have a recurring billing interval.
- To browse available voice assets instead of plans, use [fish-audio/search-voices](search-voices.md).
- Data comes from Fish Audio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fish-audio/get-pricing.json`](../../../catalog/models/fish-audio/get-pricing.json) · Store page: https://www.sandbase.ai/model/fish-audio/get-pricing
