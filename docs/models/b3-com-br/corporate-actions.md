# B3 listed companies and indices Corporate Actions API: pricing, parameters and code examples

`b3-com-br/corporate-actions` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fcorporate-actions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Track B3 corporate actions, stock splits, dividends, subscriptions, and share counts for any issuer by passing a four-letter issuing company code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcorporate-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcorporate-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/corporate-actions", "issuing_company": "PETR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/corporate-actions', {'issuing_company': 'PETR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/corporate-actions", {
  "issuing_company": "PETR"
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
	result, err := c.Run(ctx, "b3-com-br/corporate-actions", sandbase.Params{
		"issuing_company": "PETR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/corporate-actions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `issuing_company` | string | yes | Issuer code, e.g. `PETR`.  |

## Details

This endpoint provides corporate actions and share structure details for an issuer listed on B3. It accepts a four-letter issuer code and returns historical and announced cash dividends, stock dividends, splits, reverse splits, subscriptions, share counts, and capital stock figures.

### Use cases

- Adjust historical share prices and trading volumes for stock splits, reverse splits, and bonus issues.
- Calculate total dividend yields and track scheduled cash distributions such as regular dividends and interest on equity.
- Monitor changes in an issuer's total share counts across common and preferred share classes.
- Verify the official registrar and round lot sizes for B3 equity trading operations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/corporate-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issuing_company": "PETR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `issuing_company` | string | Yes | Issuer code, e.g. `PETR`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bookkeeper_common": "BRADESCO",
  "bookkeeper_preferred": "BRADESCO",
  "cash_dividends": [
    {
      "approved_on": "2026-12-02",
      "asset_isin": "BRPETRACNOR9",
      "label": "DIVIDENDO",
      "last_date_prior": "2026-12-21",
      "payment_date": "2027-03-22",
      "rate": 0.3619396,
      "rate_text": "0,36193960000",
      "related_to": "Anual/2026",
      "remarks": null
    }
  ],
  "code_cvm": "9512",
  "common_shares": 7442231382,
  "common_shares_form": "Escritural",
  "common_shares_text": "7.442.231.382",
  "country": "BR",
  "issuing_company": "PETR",
  "observed_at_ms": 1798474757268,
  "preferred_shares": 5446501379,
  "preferred_shares_form": "Escritural",
  "preferred_shares_text": "5.446.501.379",
  "quoted_per_share_since": "2000-06-23",
  "round_lot": 100,
  "round_lot_text": "100",
  "segment": "N2",
  "source": "b3.com.br",
  "stock_capital_brl": 205431960490.52,
  "stock_capital_brl_text": "205.431.960.490,52",
  "stock_dividends": [
    {
      "approved_on": "2008-04-25",
      "asset_isin": "BRPETRACNOR9",
      "factor": 100,
      "factor_text": "100,00000000000",
      "label": "DESDOBRAMENTO",
      "last_date_prior": "2008-04-25",
      "remarks": null
    }
  ],
  "subscriptions": [
    {
      "approved_on": "1974-08-15",
      "asset_isin": "BRPETRACPPR1",
      "label": "SUBSCRICAO",
      "last_date_prior": "1974-11-14",
      "percentage": 20,
      "percentage_text": "20,00000000000",
      "remarks": null,
      "subscription_date": null,
      "trading_period": "01/01/1900 a 01/01/1900",
      "unit_price": 1,
      "unit_price_text": "1,00000000000"
    }
  ],
  "total_shares": 12888732761,
  "total_shares_text": "12.888.732.761",
  "trading_name": "PETROBRAS",
  "url": "https://sistemaswebb3-listados.b3.com.br/listedCompaniesPage/main/9512/PETR/corporate-actions?language=pt-br"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `issuing_company` | The four-letter B3 identifier for the issuing company (e.g., PETR). |
| `code_cvm` | The company's registration number with the Brazilian Securities and Exchange Commission (CVM). |
| `stock_capital_brl` | Total nominal capital stock value of the issuer expressed as a floating-point number in Brazilian Reais (BRL). |
| `total_shares` | Total number of shares issued across all classes, including common and preferred shares. |
| `cash_dividends[].payment_date` | Scheduled or effective payment date for the cash dividend or interest on equity, formatted as YYYY-MM-DD. |
| `cash_dividends[].rate` | Per-share cash payout value in Brazilian Reais. |
| `cash_dividends[].asset_isin` | Twelve-character ISIN representing the specific share class receiving the cash payout. |
| `stock_dividends[].factor` | Multiplier applied per share for corporate events such as splits (greater than 1) or reverse splits (less than 1). |
| `subscriptions[].percentage` | Subscription rights percentage granted to existing shareholders. |
| `round_lot` | Standard trading lot size in shares for standard market orders. |

### Notes

- Requires the four-letter issuer code `issuing_company` (e.g., `PETR`), which can be obtained via [b3-com-br/search-companies](search-companies.md) or [b3-com-br/company](company.md).
- Numeric metrics like `rate`, `stock_capital_brl`, and `factor` are provided both as parsed floating-point numbers and as Brazilian-formatted raw text strings with comma decimal separators.
- Corporate action arrays like `cash_dividends`, `stock_dividends`, and `subscriptions` contain full historical records as well as announced future distributions.
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/corporate-actions.json`](../../../catalog/models/b3-com-br/corporate-actions.json) · Store page: https://www.sandbase.ai/model/b3-com-br/corporate-actions
