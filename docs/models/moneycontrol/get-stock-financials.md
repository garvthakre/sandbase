# Moneycontrol Get Stock Financials API: pricing, parameters and code examples

`moneycontrol/get-stock-financials` · data API · Moneycontrol · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/moneycontrol.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=moneycontrol%2Fget-stock-financials#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Revenue, profit, assets, cash flow or financial ratios over several years.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-stock-financials#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-stock-financials#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "moneycontrol/get-stock-financials", "sc_id": "RI", "statement": "profit-loss"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('moneycontrol/get-stock-financials', {'sc_id': 'RI', 'statement': 'profit-loss'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("moneycontrol/get-stock-financials", {
  "sc_id": "RI",
  "statement": "profit-loss"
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
	result, err := c.Run(ctx, "moneycontrol/get-stock-financials", sandbase.Params{
		"sc_id": "RI",
		"statement": "profit-loss",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/moneycontrol/get-stock-financials` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `basis` | string |  | Basis.  |
| `sc_id` | string | yes | Moneycontrol stock id from `search` (`id`), e.g. `RI`.  |
| `years` | number |  | Years.  |
| `statement` | string | yes | Statement.  |

## Details

This API returns multi-year annual financial statement data for Indian public companies, including profit and loss, balance sheets, cash flows, and key ratios. Requests require a Moneycontrol stock ID (`sc_id`) and the target statement type, with optional parameters to toggle between consolidated and standalone reporting and limit the number of years.

### Use cases

- Tracking historical revenue and profit margins over multiple fiscal years.
- Analyzing multi-year balance sheet trends to evaluate leverage and asset growth.
- Reviewing historical cash flow statements to assess operating cash generation and capital expenditure.
- Comparing standalone versus consolidated company financial metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/moneycontrol/get-stock-financials" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sc_id": "RI", "statement": "profit-loss"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `basis` | string | No | Basis. |
| `sc_id` | string | Yes | Moneycontrol stock id from `search` (`id`), e.g. `RI`. |
| `statement` | string | Yes | Statement. |
| `years` | number | No | Years. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "basis": "consolidated",
  "line_items": [
    {
      "key": "RevenueFromOperationsGross",
      "label": "Revenue From Operations [Gross]",
      "section": "INCOME",
      "values": [
        1175919
      ]
    }
  ],
  "observed_at_ms": 1798474614340,
  "periods": [
    "Mar 26"
  ],
  "requested_basis": "consolidated",
  "sc_id": "RI",
  "source_url": "https://www.moneycontrol.com/markets/financials/profit-loss/",
  "statement": "profit-loss",
  "unit": "INR crore"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sc_id` | The Moneycontrol stock identifier for the company. |
| `statement` | The financial statement type returned, such as profit-loss. |
| `basis` | The reporting basis used for the statement, typically consolidated or standalone. |
| `unit` | The reporting currency and denomination scale, such as INR crore. |
| `periods[]` | List of fiscal period endings corresponding by index to the values array, ordered newest first. |
| `line_items[].section` | The category or grouping of the line item, such as INCOME. |
| `line_items[].label` | The human-readable display title for the financial line item. |
| `line_items[].values[]` | Array of numerical values for the line item, matching the order of periods[]. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the financial data was recorded. |

### Notes

- Company stock identifiers (`sc_id`) can be found using [moneycontrol/search](search.md).
- Each entry in `line_items[].values` aligns by array index with the fiscal years listed in `periods`.
- Financial figures default to consolidated results unless `basis` is explicitly set to standalone.
- Data comes from Moneycontrol and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/moneycontrol/get-stock-financials.json`](../../../catalog/models/moneycontrol/get-stock-financials.json) · Store page: https://www.sandbase.ai/model/moneycontrol/get-stock-financials
