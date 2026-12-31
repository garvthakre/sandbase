# Reserve Bank of India Policy and FX Rates API: pricing, parameters and code examples

`rbi-org-in/get-current-rates` · data API · Reserve Bank of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rbi-org-in%2Fget-current-rates#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Checking current RBI monetary policy rates, CRR/SLR ratios, or official INR reference exchange rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Fget-current-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Fget-current-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rbi-org-in/get-current-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rbi-org-in/get-current-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rbi-org-in/get-current-rates", {});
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
	result, err := c.Run(ctx, "rbi-org-in/get-current-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rbi-org-in/get-current-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string |  | Optional category substring filter (e.g. 'Policy', 'Reserve', 'Exchange', 'Lending').  |

## Details

This API retrieves current monetary rates and ratios published by the Reserve Bank of India, including policy rates, reserve ratios, and foreign exchange reference rates. It accepts an optional category filter string to limit results to specific sections like policy or exchange rates. When called without parameters, it returns all available rate categories.

### Use cases

- Checking active RBI policy repo and standing facility rates for financial modeling.
- Monitoring mandated Cash Reserve Ratio (CRR) and Statutory Liquidity Ratio (SLR) requirements.
- Fetching official RBI reference exchange rates for the Indian Rupee against major currencies.
- Auditing banking compliance metrics against current benchmark lending and deposit rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rbi-org-in/get-current-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category substring filter (e.g. 'Policy', 'Reserve', 'Exchange', 'Lending'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "sections": [
    {
      "category": "Policy Rates",
      "rates": [
        {
          "name": "Policy Repo Rate",
          "value": "6.00%"
        }
      ]
    }
  ],
  "source_url": "https://www.rbi.org.in/",
  "total_rates": 19
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sections` | List of rate groups classified by functional category. |
| `sections[].category` | The name of the rate group, such as 'Policy Rates', 'Reserve Ratios', or 'Exchange Rates'. |
| `sections[].rates` | List of individual metrics and their current values within the category. |
| `sections[].rates[].name` | The title or identifier of the specific rate, ratio, or currency pair. |
| `sections[].rates[].value` | The current rate value, formatted either as a percentage string (e.g., '6.00%') or a decimal string for exchange rates. |
| `source_url` | The official web URL where the source data is maintained. |
| `total_rates` | The total count of individual rate metrics returned across all sections. |

### Notes

- The optional `category` parameter accepts partial string filters such as 'Policy', 'Reserve', or 'Exchange'.
- Rate values are returned as formatted strings containing percentage signs or decimal points rather than raw numeric types.
- To track regulatory notifications alongside current rate adjustments, refer to [rbi-org-in/list-feed](list-feed.md).
- Data comes from Reserve Bank of India and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rbi-org-in/get-current-rates.json`](../../../catalog/models/rbi-org-in/get-current-rates.json) · Store page: https://www.sandbase.ai/model/rbi-org-in/get-current-rates
