# FINRA bond, equity short Bond Detail API: pricing, parameters and code examples

`finra/bond-detail` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbond-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The CUSIP-matched quote: identity, coupon, maturity, ratings, callability and the last sale price/yield.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/bond-detail", "cusip_or_symbol": "594918BB9"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/bond-detail', {'cusip_or_symbol': '594918BB9'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/bond-detail", {
  "cusip_or_symbol": "594918BB9"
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
	result, err := c.Run(ctx, "finra/bond-detail", sandbase.Params{
		"cusip_or_symbol": "594918BB9",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/bond-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A finra.org fixed-income bond or trade-history page URL carrying ?cusip= or ?symbol=.  |
| `cusip_or_symbol` | string |  | A 9-character CUSIP (e.g. 594918BB9) or a FINRA TRACE symbol (e.g. MSFT4211185). Pattern: ^[A-Za-z0-9.]+$.  |

## Details

Returns security master metadata and the most recent TRACE transaction details for an individual corporate or agency bond. Looks up records using either a 9-character CUSIP, a FINRA TRACE symbol, or a FINRA fixed-income page URL.

### Use cases

- Look up contract terms such as coupon rate, coupon type, maturity date, and callability for a known CUSIP.
- Retrieve the most recent reported TRACE execution price and calculated yield for valuation checks.
- Verify agency credit ratings and rating effective dates from Moody's and S&P.
- Resolve a FINRA TRACE symbol into its corresponding CUSIP and issuer details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/bond-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cusip_or_symbol": "594918BB9"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cusip_or_symbol` | string | No | A 9-character CUSIP (e.g. 594918BB9) or a FINRA TRACE symbol (e.g. MSFT4211185). Pattern: ^[A-Za-z0-9.]+$. |
| `url` | string | No | A finra.org fixed-income bond or trade-history page URL carrying ?cusip= or ?symbol=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bond_type": "CA",
  "callable": true,
  "convertible": false,
  "coupon_rate": 2.7,
  "coupon_type": "FXPV",
  "cusip": "594918BB9",
  "finra_security_id": 4211185,
  "industry_group": "INFO",
  "is_144a": false,
  "issuer_name": "MICROSOFT CORP",
  "last_sale_price": 100,
  "last_sale_yield": 2.664233,
  "last_trade_date": "2025-02-11",
  "maturity_date": "2025-02-12",
  "moodys_rating": "NR",
  "moodys_rating_date": "2025-02-12",
  "next_call_date": null,
  "observed_at_ms": 1798477685665,
  "perpetual": false,
  "price_change": 0.044,
  "price_change_percent": 0.00044,
  "product_sub_type": "CORP",
  "source": "FixedIncomeMarket/CorporateAndAgencySecurities",
  "sp_rating": "NR",
  "sp_rating_date": "2025-02-13",
  "symbol": "MSFT4211185",
  "trace_grade": "H",
  "trade_history_url": "https://www.finra.org/finra-data/fixed-income/trade-history?symbol=MSFT4211185&bondType=CA",
  "url": "https://www.finra.org/finra-data/fixed-income/bond?cusip=594918BB9&bondType=CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cusip` | The 9-character alphanumeric CUSIP identifier for the bond. |
| `symbol` | The FINRA TRACE trading symbol associated with the bond issue. |
| `coupon_rate` | The annual interest rate of the bond expressed as a percentage. |
| `maturity_date` | The date when the principal amount of the bond is due to be repaid, formatted as YYYY-MM-DD. |
| `callable` | A boolean indicating whether the issuer can redeem the bond prior to its scheduled maturity date. |
| `last_sale_price` | The execution price of the most recent reported trade, quoted as a percentage of par value. |
| `last_sale_yield` | The calculated annual yield to maturity of the last sale, expressed as a percentage. |
| `last_trade_date` | The date on which the last sale occurred, formatted as YYYY-MM-DD. |
| `moodys_rating` | The credit rating assigned to the bond issue by Moody's, or 'NR' if not rated. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the record was retrieved. |

### Notes

- Supply either `cusip_or_symbol` (matching standard alphanumeric characters) or a full FINRA bond page `url` carrying the query parameter.
- This endpoint provides only the latest trade quote; for time-series pricing or transaction-level records, refer to [finra/bond-price-history](bond-price-history.md) or [finra/bond-trades](bond-trades.md).
- Fields like `next_call_date` return `null` if the bond has no upcoming call dates or is non-callable.
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/bond-detail.json`](../../../catalog/models/finra/bond-detail.json) · Store page: https://www.sandbase.ai/model/finra/bond-detail
