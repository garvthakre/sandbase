# Shanghai Stock Exchange Delisted Stocks API: pricing, parameters and code examples

`sse-com-cn/delisted-stocks` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fdelisted-stocks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Delisted Shanghai companies and their delisting dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fdelisted-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fdelisted-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/delisted-stocks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/delisted-stocks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/delisted-stocks", {});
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
	result, err := c.Run(ctx, "sse-com-cn/delisted-stocks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/delisted-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `board` | string |  | main_board = STOCK_TYPE 1,2; star = 8.  |
| `page_size` | number |  | Page size.  |

## Details

This API retrieves records of companies whose listings on the Shanghai Stock Exchange were terminated across the Main Board and STAR Market. It provides identifiers, company names, original listing dates, and formal delisting dates. Queries can optionally filter by market board and support standard pagination parameters.

### Use cases

- Auditing historical ticker lifespans and exchange delisting timelines.
- Cleaning and reconciling master security reference databases to remove inactive instruments.
- Calculating historical exchange listing counts when paired with active listed stock records.
- Conducting academic research on corporate failure rates and market exit trends on the SSE.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/delisted-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | main_board = STOCK_TYPE 1,2; star = 8. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "main_board",
  "count": 25,
  "next_page": 2,
  "observed_at_ms": 1798474817950,
  "page": 1,
  "page_count": 7,
  "page_size": 25,
  "page_url": "https://www.sse.com.cn/assortment/stock/list/delisting/",
  "source_url": "https://query.sse.com.cn/commonQuery.do?sqlId=COMMON_SSE_CP_GPJCTPZ_GPLB_ZZGP_L&STOCK_TYPE=1%2C2&REG_PROVINCE=&CSRC_CODE=&STOCK_CODE=&COMPANY_STATUS=3&type=i...",
  "stocks": [
    {
      "a_stock_code": "600001",
      "b_stock_code": null,
      "change_date": null,
      "company_abbr": "邯郸钢铁",
      "company_abbr_en": "HDIS",
      "company_code": "600001",
      "company_name": "邯郸钢铁股份有限公司",
      "delist_date": "2009-12-29",
      "list_board": "1",
      "list_date": "1998-01-22",
      "name": null,
      "name_full": null,
      "url": "https://www.sse.com.cn/assortment/stock/list/info/company/index.shtml?COMPANY_CODE=600001"
    }
  ],
  "total": 158
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The market board queried, such as 'main_board' or 'star'. |
| `total` | Total number of delisted stock records matching the query criteria. |
| `next_page` | The page number for the next page of results, or null if on the final page. |
| `stocks[].company_code` | The primary exchange identifier assigned to the delisted company. |
| `stocks[].a_stock_code` | The A-share stock ticker code, or null if not applicable. |
| `stocks[].b_stock_code` | The B-share stock ticker code, or null if not applicable. |
| `stocks[].company_name` | The full legal Chinese name of the delisted company. |
| `stocks[].company_abbr_en` | The abbreviated English name of the company. |
| `stocks[].list_date` | The original listing date on the exchange in YYYY-MM-DD format. |
| `stocks[].delist_date` | The official termination or delisting date in YYYY-MM-DD format. |

### Notes

- Supports filtering via the `board` parameter using `main_board` (Main Board A and B shares) or `star` (STAR Market).
- Pagination is controlled using the `page` and `page_size` parameters, and upcoming pages can be checked via `next_page`.
- To track active listings instead of terminated ones, use the [sse-com-cn/listed-stocks](listed-stocks.md) API.
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/delisted-stocks.json`](../../../catalog/models/sse-com-cn/delisted-stocks.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/delisted-stocks
