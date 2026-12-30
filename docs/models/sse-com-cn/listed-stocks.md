# Shanghai Stock Exchange Listed Stocks API: pricing, parameters and code examples

`sse-com-cn/listed-stocks` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Flisted-stocks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate or look up listed Shanghai stocks; the company_code feeds company_profile, company_announcements and quote.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Flisted-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Flisted-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/listed-stocks", "board": "main_board_a"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/listed-stocks', {'board': 'main_board_a'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/listed-stocks", {
  "board": "main_board_a"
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
	result, err := c.Run(ctx, "sse-com-cn/listed-stocks", sandbase.Params{
		"board": "main_board_a",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/listed-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `board` | string | yes | STOCK_TYPE 1 (A), 2 (B) or 8 (STAR).  |
| `status` | string |  | listed = the site's default status family (COMPANY_STATUS 2,4,5,7,8); suspended = 5 only.  |
| `industry` | string |  | One-letter CSRC industry class, e.g. J finance.  |
| `province` | string |  | 6-digit administrative region code, e.g. 310000 Shanghai.  |
| `page_size` | number |  | Page size.  |
| `stock_code` | string |  | Restrict to one 6-digit stock code; an unknown code is `not_found`.  |

## Details

This API returns a paginated directory of companies listed on the Shanghai Stock Exchange for a specific trading board, including Main Board A shares, Main Board B shares, and the STAR Market. Requests require a board identifier and support optional filters such as stock code, CSRC industry class letter, geographic province code, and listing status.

### Use cases

- Enumerate active A-share, B-share, or STAR Market listings to initialize a regional market universe.
- Filter listed equities by CSRC industry classification letter to build sector-specific company rosters.
- Identify companies registered within a specific province using six-digit administrative region codes.
- Resolve a single six-digit stock code to retrieve its primary company code and official bilingual names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/listed-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"board": "main_board_a"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | Yes | STOCK_TYPE 1 (A), 2 (B) or 8 (STAR). |
| `industry` | string | No | One-letter CSRC industry class, e.g. J finance. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `province` | string | No | 6-digit administrative region code, e.g. 310000 Shanghai. |
| `status` | string | No | listed = the site's default status family (COMPANY_STATUS 2,4,5,7,8); suspended = 5 only. |
| `stock_code` | string | No | Restrict to one 6-digit stock code; an unknown code is `not_found`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "main_board_a",
  "count": 25,
  "filters": {
    "industry": null,
    "province": null,
    "stock_code": null
  },
  "next_page": 2,
  "observed_at_ms": 1798474816430,
  "page": 1,
  "page_count": 68,
  "page_size": 25,
  "page_url": "https://www.sse.com.cn/assortment/stock/list/share/",
  "source_url": "https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_CP_GPJCTPZ_GPLB_GP_L&STOCK_TYPE=1&REG_PROVINCE=&CSRC_CODE=&STOCK_CODE=&COMPANY_STATUS=2%2C4%2C5%2C7%...",
  "status": "listed",
  "stocks": [
    {
      "a_stock_code": "600000",
      "b_stock_code": null,
      "company_abbr": "浦发银行",
      "company_abbr_en": "SPD BANK",
      "company_code": "600000",
      "company_name": "上海浦东发展银行股份有限公司",
      "company_name_en": "Shanghai Pudong Development Bank Co.,Ltd.",
      "company_state_code": "2",
      "delist_date": null,
      "industry": "金融业",
      "industry_code": "J",
      "list_board": "1",
      "list_date": "1999-11-10",
      "name": "浦发银行",
      "name_full": "浦发银行",
      "product_status": "D  F  N",
      "region": "上海市",
      "region_code": "310000",
      "stock_state_code": "4",
      "stock_type": "1",
      "url": "https://www.sse.com.cn/assortment/stock/list/info/company/index.shtml?COMPANY_CODE=600000"
    }
  ],
  "total": 1700
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The listing board identifier queried, such as main_board_a. |
| `total` | Total number of stock records matching the specified filters across all pages. |
| `next_page` | The index of the subsequent page, or null if on the final page. |
| `stocks[].company_code` | The six-digit unique identifier assigned to the listed company by the exchange. |
| `stocks[].a_stock_code` | The six-digit ticker code for the company's A-shares, or null if not applicable. |
| `stocks[].company_name` | Full registered legal name of the company in simplified Chinese. |
| `stocks[].company_name_en` | Full registered legal name of the company in English. |
| `stocks[].industry_code` | Single-letter CSRC industry classification code, such as J for financial intermediation. |
| `stocks[].region_code` | Six-digit standard administrative division code for the company's registered province or municipality. |
| `stocks[].list_date` | Date the stock was officially listed on the exchange, formatted as YYYY-MM-DD. |

### Notes

- Results are paginated up to 100 items per page; advance through pages using the `page` parameter alongside the returned `next_page` value.
- Filtering by `stock_code` accepts a single 6-digit code, and queries for unknown codes return a `not_found` indicator.
- The `company_code` returned for each entity can be used directly as an identifier in [sse-com-cn/company-profile](company-profile.md) and [sse-com-cn/quote](quote.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/listed-stocks.json`](../../../catalog/models/sse-com-cn/listed-stocks.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/listed-stocks
