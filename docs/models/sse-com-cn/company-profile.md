# Shanghai Stock Exchange Company Profile API: pricing, parameters and code examples

`sse-com-cn/company-profile` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fcompany-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details of one listed company after finding its code with listed_stocks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fcompany-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fcompany-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/company-profile", "company_code": "600000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/company-profile', {'company_code': '600000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/company-profile", {
  "company_code": "600000"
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
	result, err := c.Run(ctx, "sse-com-cn/company-profile", sandbase.Params{
		"company_code": "600000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/company-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `company_code` | string | yes | 6-digit company / A-share code, e.g. 600000.  |

## Details

This API returns profile and registration details for a single company listed on the Shanghai Stock Exchange based on its 6-digit company code. Returned data includes company names in Chinese and English, listing dates, CSRC industry classifications, key personnel and contact details, share capital structure, and the latest top-10 shareholders. It aggregates information from four underlying exchange queries into a single response.

### Use cases

- Look up registered office addresses, legal representatives, and investor contact information for a specific issuer.
- Inspect the breakdown of restricted versus unrestricted domestic share capital in units of 10,000 shares.
- Retrieve the top-10 shareholders, their respective ownership ratios, and reporting dates.
- Determine A-share and B-share listing codes, listing dates, and trading status for an entity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/company-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_code": "600000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_code` | string | Yes | 6-digit company / A-share code, e.g. 600000. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "a_list_date": "1999-11-10",
  "a_status": "上市",
  "a_stock_code": "600000",
  "b_list_date": null,
  "b_status": null,
  "b_stock_code": null,
  "board_secretary": "张健",
  "capital_structure": {
    "a_restricted_shares_10k": 0,
    "a_unrestricted_shares_10k": 3330583.83,
    "as_of": "2026-12-28",
    "b_shares_10k": 0,
    "cdr_10k": 0,
    "special_shares_10k": null,
    "total_domestic_shares_10k": 3330583.83,
    "total_unrestricted_shares_10k": 3330583.83
  },
  "city_code": "310000",
  "company_abbr": "浦发银行",
  "company_abbr_en": "SPD BANK",
  "company_code": "600000",
  "company_name": "上海浦东发展银行股份有限公司",
  "company_name_en": "Shanghai Pudong Development Bank Co.,Ltd.",
  "convertible_bond_abbr": null,
  "convertible_bond_code": null,
  "differentiated_voting_rights": "N",
  "email": "SHAzhdjshbgs@spdb.com.cn",
  "foreign_listing": "否",
  "foreign_listing_address": null,
  "industry": "金融业",
  "industry_class": "货币金融服务",
  "industry_class_code": "66",
  "industry_code": "J",
  "investor_phone": "63611226",
  "legal_representative": "张为忠",
  "list_board": "1",
  "name": "浦发银行",
  "name_b": null,
  "observed_at_ms": 1798474817918,
  "office_address": "上海市中山东一路12号",
  "office_postcode": "200002",
  "other_abbr": "浦发转债",
  "other_code": "110059",
  "product_status": "D  F  N",
  "profit_flag": "Y",
  "province_code": "310000",
  "region": "上海市",
  "registered_address": "上海市黄浦区中山东一路12号",
  "security": {
    "name": "浦发银行",
    "sub_type": "ASH",
    "type": "ES"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_code` | The 6-digit Shanghai Stock Exchange company identifier as a string. |
| `a_list_date` | The A-share listing date formatted as YYYY-MM-DD, or null if not applicable. |
| `industry` | The top-level CSRC industry category name in Chinese. |
| `capital_structure.a_unrestricted_shares_10k` | The volume of unrestricted A-shares expressed in units of 10,000 shares. |
| `capital_structure.as_of` | The effective date for the share capital structure record in YYYY-MM-DD format. |
| `top_shareholders[].name` | The full name of the shareholder entity or investment account. |
| `top_shareholders[].rank` | The shareholder ranking position ordered by shareholding size. |
| `top_shareholders[].ratio_pct` | The percentage of total equity held by the shareholder. |
| `top_shareholders[].shares` | The absolute number of individual shares held by the shareholder. |

### Notes

- The input company_code must be a 6-digit string; invalid or unlisted codes return a not_found response.
- To obtain valid 6-digit company codes, consult [sse-com-cn/listed-stocks](listed-stocks.md).
- Each call aggregates four underlying exchange queries into a unified profile.
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/company-profile.json`](../../../catalog/models/sse-com-cn/company-profile.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/company-profile
