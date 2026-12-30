# FINRA bond, equity short Most Active Bonds API: pricing, parameters and code examples

`finra/most-active-bonds` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fmost-active-bonds#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market overview for a day rather than one bond.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fmost-active-bonds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fmost-active-bonds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/most-active-bonds"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/most-active-bonds', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/most-active-bonds", {});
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
	result, err := c.Run(ctx, "finra/most-active-bonds", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/most-active-bonds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `report_date` | string |  | YYYY-MM-DD trading day. Default: the most recent day with a published list (today back to 7 days ago). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `security_type` | string |  | inv investment grade, hy high yield, conv convertible.  |

## Details

This API returns FINRA's daily list of the ten most actively traded corporate bonds for a given trading session. Requests can be filtered by trading day and security classification, including investment grade, high yield, and convertible bonds. Leaving parameters empty returns the latest available trading day.

### Use cases

- Monitor daily aggregate trading activity across major corporate debt securities.
- Track day-to-day yield and price movements for high-volume benchmark bonds.
- Screen top liquid corporate bonds by credit rating categories.
- Identify specific active bond symbols to query for deeper trade history using related fixed income endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/most-active-bonds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `report_date` | string | No | YYYY-MM-DD trading day. Default: the most recent day with a published list (today back to 7 days ago). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `security_type` | string | No | inv investment grade, hy high yield, conv convertible. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bonds": [
    {
      "coupon_rate": 5.705,
      "high_price": 95.568,
      "issuer_name": "BOEING CO",
      "last_price": 95.568,
      "low_price": 95.368,
      "maturity_date": "2040-05-01",
      "moodys_rating": "Baa3",
      "price_change": -0.236,
      "sp_rating": "BBB-",
      "symbol": "BA4983329",
      "url": "https://www.finra.org/finra-data/fixed-income/bond?symbol=BA4983329&bondType=CA",
      "yield": 6.197026
    }
  ],
  "observed_at_ms": 1798474723914,
  "report_date": "2026-12-24",
  "security_type": "inv",
  "source": "FixedIncomeMarket/MostActiveCorporateSecurities"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `report_date` | The trading date of the published active bonds list in YYYY-MM-DD format. |
| `security_type` | The bond classification code, such as 'inv' for investment grade, 'hy' for high yield, or 'conv' for convertible. |
| `bonds[].symbol` | The unique FINRA identifier symbol for the bond security. |
| `bonds[].issuer_name` | The legal business name of the bond issuer. |
| `bonds[].maturity_date` | The maturity date of the bond formatted as YYYY-MM-DD. |
| `bonds[].coupon_rate` | The annual interest rate paid by the bond expressed as a percentage. |
| `bonds[].last_price` | The most recent traded price of the bond per 100 units of par value. |
| `bonds[].price_change` | The absolute change in price compared to the previous trading day's closing level. |
| `bonds[].yield` | The calculated annual yield to maturity based on the last traded price, expressed as a percentage. |
| `bonds[].sp_rating` | The credit rating assigned to the bond by S&P Global Ratings. |

### Notes

- Dates must be formatted as YYYY-MM-DD; if omitted, the API defaults to the most recent published trading day within the past seven days.
- The 'security_type' accepts three values: 'inv' (investment grade), 'hy' (high yield), and 'conv' (convertible).
- Use the returned bond symbol to inspect individual issues using [finra/bond-detail](bond-detail.md) or retrieve historical executions via [finra/bond-price-history](bond-price-history.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/most-active-bonds.json`](../../../catalog/models/finra/most-active-bonds.json) · Store page: https://www.sandbase.ai/model/finra/most-active-bonds
