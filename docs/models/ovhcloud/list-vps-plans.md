# OVHcloud List Vps Plans API: pricing, parameters and code examples

`ovhcloud/list-vps-plans` · data API · OVHcloud · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ovhcloud.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ovhcloud%2Flist-vps-plans#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing OVHcloud VPS tiers, plan codes, and monthly pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-vps-plans#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ovhcloud%2Flist-vps-plans#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ovhcloud/list-vps-plans"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ovhcloud/list-vps-plans', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ovhcloud/list-vps-plans", {});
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
	result, err := c.Run(ctx, "ovhcloud/list-vps-plans", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ovhcloud/list-vps-plans` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum plans to return (default 20).  |
| `query` | string |  | Optional filter on planCode, invoiceName, or product.  |
| `subsidiary` | string |  | OVHcloud subsidiary code (default FR).  |

## Details

This API returns a list of OVHcloud Virtual Private Server (VPS) plans, product identifiers, and monthly pricing for a specified subsidiary. It accepts optional inputs to filter by keyword, select a subsidiary country code, or adjust the result limit. Responses provide plan codes and billing metadata for comparing server configurations.

### Use cases

- Compare monthly recurring costs and specifications across different VPS tiers.
- Retrieve exact plan codes required for provisioning servers via OVHcloud order APIs.
- Filter available VPS models by specific product strings or invoice names.
- Inspect catalog offerings and currency localized to specific regional subsidiaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ovhcloud/list-vps-plans" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum plans to return (default 20). |
| `query` | string | No | Optional filter on planCode, invoiceName, or product. |
| `subsidiary` | string | No | OVHcloud subsidiary code (default FR). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "EUR",
  "items": [
    {
      "currency": "EUR",
      "invoice_name": "VPS-4 2026",
      "monthly_price": 56.1,
      "plan_code": "vps-elite-8-32-160-vps-2025-model4-degressivity24",
      "price_description": "Monthly fees",
      "product": "vps-2020v2-model4"
    }
  ],
  "matched": 198,
  "returned": 20,
  "subsidiary": "FR",
  "total_plans": 198,
  "url": "https://eu.api.ovh.com/v1/order/catalog/public/vps?ovhSubsidiary=FR"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | The primary currency code (such as EUR) applied to the catalog. |
| `items[].invoice_name` | The billing display name associated with the VPS plan. |
| `items[].monthly_price` | The recurring monthly fee as a numeric value. |
| `items[].plan_code` | The specific ordering identifier for the VPS tier and commitment term. |
| `items[].price_description` | Description of the billing interval or fee type. |
| `items[].product` | The internal hardware model or product family identifier. |
| `matched` | The total number of plans matching the search query before limit truncation. |
| `returned` | The number of plan items included in the response array. |
| `subsidiary` | The two-letter country code of the OVHcloud subsidiary catalog that was queried. |

### Notes

- The subsidiary parameter defaults to FR and the limit defaults to 20 when not specified.
- The query parameter checks against plan_code, invoice_name, and product fields.
- To view general public cloud catalog items instead of dedicated VPS plans, consult [ovhcloud/list-cloud-catalog](list-cloud-catalog.md).
- Data comes from OVHcloud and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ovhcloud/list-vps-plans.json`](../../../catalog/models/ovhcloud/list-vps-plans.json) · Store page: https://www.sandbase.ai/model/ovhcloud/list-vps-plans
