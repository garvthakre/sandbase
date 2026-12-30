# B3 listed companies and indices Cash Dividends API: pricing, parameters and code examples

`b3-com-br/cash-dividends` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fcash-dividends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get historical cash dividend and interest on capital (JCP) distribution records for B3-listed companies using a company trading name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcash-dividends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fcash-dividends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/cash-dividends", "trading_name": "PETROBRAS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/cash-dividends', {'trading_name': 'PETROBRAS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/cash-dividends", {
  "trading_name": "PETROBRAS"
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
	result, err := c.Run(ctx, "b3-com-br/cash-dividends", sandbase.Params{
		"trading_name": "PETROBRAS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/cash-dividends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `page_size` | number |  | Rows per page; B3 returns an empty page above 120.  |
| `trading_name` | string | yes | B3 trading name, e.g. `PETROBRAS`; case-insensitive.  |

## Details

Returns a paginated history of cash distributions, including dividends and interest on capital (JCP), for a company listed on the B3 exchange. It requires the company's B3 trading name, with optional parameters to control pagination.

### Use cases

- Track historical dividend payment amounts and yields for Brazilian equities.
- Verify approval dates and last trading dates prior to ex-dividend status for corporate action tracking.
- Compare payout values across common (ON) and preferred (PN) share classes.
- Calculate adjusted historical stock prices using pre-ex-date closing values and distribution amounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/cash-dividends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"trading_name": "PETROBRAS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Rows per page; B3 returns an empty page above 120. |
| `trading_name` | string | Yes | B3 trading name, e.g. `PETROBRAS`; case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "BR",
  "dividends": [
    {
      "approval_date": "2026-08-06",
      "closing_price_date": "2026-08-21",
      "closing_price_prior_ex_brl": 49.34,
      "closing_price_prior_ex_brl_text": "49,34",
      "corporate_action": "JRS CAP PROPRIO",
      "last_date_prior_ex": "2026-08-21",
      "quoted_per_shares": 1,
      "quoted_per_shares_text": "1",
      "ratio": 1,
      "ratio_text": "1",
      "stock_type": "ON",
      "value_per_share_brl": 0.67407131,
      "value_per_share_brl_text": "0,67407131",
      "yield_pct": 1.366176,
      "yield_pct_text": "1,366176"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474756304,
  "page": 1,
  "page_size": 20,
  "source": "b3.com.br",
  "total_pages": 18,
  "total_records": 343,
  "trading_name": "PETROBRAS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trading_name` | The B3 trading name of the company queried. |
| `dividends[].corporate_action` | Type of distribution, such as DIVIDENDO (dividends) or JRS CAP PROPRIO (interest on equity). |
| `dividends[].stock_type` | Share classification eligible for the payout, such as ON (common) or PN (preferred). |
| `dividends[].approval_date` | Date when the cash distribution was approved, formatted as YYYY-MM-DD. |
| `dividends[].last_date_prior_ex` | Final trading date for shares to qualify for the payout prior to the ex-dividend date, formatted as YYYY-MM-DD. |
| `dividends[].value_per_share_brl` | Cash distribution amount per share denominated in Brazilian Real (BRL). |
| `dividends[].closing_price_prior_ex_brl` | Closing share price in BRL on the last trading date prior to the ex-dividend date. |
| `dividends[].yield_pct` | Distribution yield percentage calculated relative to the pre-ex-date closing share price. |
| `total_records` | Total number of dividend and distribution events found across all pages. |

### Notes

- The required `trading_name` parameter is case-insensitive and can be resolved using [b3-com-br/search-companies](search-companies.md) or [b3-com-br/company](company.md).
- Pagination uses 1-based indexing via `page` and accepts a `page_size` up to 120; requesting more than 120 items per page results in an empty response.
- For other corporate events such as splits, reverse splits, or rights offerings, refer to [b3-com-br/corporate-actions](corporate-actions.md).
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/cash-dividends.json`](../../../catalog/models/b3-com-br/cash-dividends.json) · Store page: https://www.sandbase.ai/model/b3-com-br/cash-dividends
