# Atlassian Marketplace Pricing API: pricing, parameters and code examples

`marketplace-atlassian/pricing` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fpricing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pricing tiers for a known app_id (or app_key).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fpricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fpricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/pricing", "app_id": "1210933"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/pricing', {'app_id': '1210933'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/pricing", {
  "app_id": "1210933"
});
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
	result, err := c.Run(ctx, "marketplace-atlassian/pricing", sandbase.Params{
		"app_id": "1210933",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `app_id` | string |  | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$.  |
| `app_key` | string |  | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |
| `hosting` | string |  | cloud (default), server or data_center.  |
| `country_code` | string |  | ISO 3166-1 alpha-2 country for the price list; default US (USD). Other countries are passed through unverified. Pattern: ^[A-Z]{2}$.  |

## Details

This API returns the current pricing tiers and plans for an Atlassian Marketplace app based on a specific hosting option and country. It accepts an app identifier along with optional parameters to select the hosting platform and country-specific currency list. The response details annual and monthly plan structures, including fee brackets, billing policies, and user tier ranges.

### Use cases

- Calculating subscription costs for specific user counts across Cloud, Server, or Data Center deployments.
- Tracking price changes and tier adjustments across competing marketplace listings.
- Comparing annual upfront block pricing against monthly per-unit graduated tiers.
- Auditing localization and currency variations for apps across different regional markets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "1210933"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | string | No | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$. |
| `app_key` | string | No | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `country_code` | string | No | ISO 3166-1 alpha-2 country for the price list; default US (USD). Other countries are passed through unverified. Pattern: ^[A-Z]{2}$. |
| `hosting` | string | No | cloud (default), server or data_center. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": "1210933",
  "app_key": "com.mxgraph.confluence.plugins.diagramly",
  "country_code": "US",
  "has_pricing_plan": true,
  "hosting": "cloud",
  "hosting_offered": true,
  "name": "draw.io Diagrams | UML, BPMN, AWS, ERD, & Flowcharts",
  "observed_at_ms": 1798477937735,
  "plans": {
    "annual": {
      "currency": "USD",
      "status": "LIVE",
      "tier_type": "USER_TIERED",
      "tiers": [
        {
          "amount": 0,
          "ceiling": 10,
          "floor": 1,
          "policy": "BLOCK"
        }
      ],
      "tiers_mode": "VOLUME"
    },
    "monthly": {
      "currency": "USD",
      "status": "LIVE",
      "tier_type": "USER_TIERED",
      "tiers": [
        {
          "amount": 0,
          "ceiling": 10,
          "floor": 1,
          "policy": "BLOCK"
        }
      ],
      "tiers_mode": "GRADUATED"
    }
  },
  "source_url": "https://marketplace.atlassian.com/apps/1210933/draw-io-diagrams-uml-bpmn-aws-erd-flowcharts?hosting=cloud&tab=pricing"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_pricing_plan` | Boolean flag indicating whether a paid pricing plan exists for the requested hosting option. |
| `hosting_offered` | Boolean flag indicating whether the app is available for the specified hosting type. |
| `observed_at_ms` | Unix timestamp in milliseconds when the pricing data was retrieved. |
| `plans.annual.currency` | Three-letter ISO currency code used for the annual billing plan. |
| `plans.annual.tiers_mode` | Pricing calculation mode for the plan, such as VOLUME or GRADUATED. |
| `plans.annual.tiers[].floor` | Minimum user count required to enter this pricing band. |
| `plans.annual.tiers[].ceiling` | Maximum user count covered by this pricing band. |
| `plans.annual.tiers[].amount` | Cost assigned to this tier in the plan's currency. |
| `plans.annual.tiers[].policy` | Charging model applied to the tier, such as a fixed flat rate (BLOCK) or rate per user (PER_UNIT). |
| `source_url` | Direct URL to the public Atlassian Marketplace pricing tab for this app and hosting configuration. |

### Notes

- You must identify the app using either `app_id` (numeric string) or `app_key`; if unknown, the request returns a not_found error.
- Free apps or unsupported hosting options return `null` for `plans` with a warning message.
- Server and Data Center deployments generally provide only annual plans, whereas Cloud deployments typically support both monthly and annual plans.
- To discover valid app keys or numeric IDs to query this endpoint, use [marketplace-atlassian/search](search.md) or inspect listing details via [marketplace-atlassian/app](app.md).
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/pricing.json`](../../../catalog/models/marketplace-atlassian/pricing.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/pricing
