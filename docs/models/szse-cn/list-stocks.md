# Shenzhen Stock Exchange Equities Directory API: pricing, parameters and code examples

`szse-cn/list-stocks` · data API · Shenzhen Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shenzhen-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szse-cn%2Flist-stocks#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up Shenzhen-listed A-share equities by 6-digit stock code, company short name, or browsing the SZSE stock directory.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Flist-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Flist-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szse-cn/list-stocks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szse-cn/list-stocks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szse-cn/list-stocks", {});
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
	result, err := c.Run(ctx, "szse-cn/list-stocks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szse-cn/list-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Maximum rows to return from the page (1-20).  |
| `query` | string |  | Optional 6-digit stock code (e.g. '000001', '300750') or Chinese company short name.  |

## Details

This API retrieves a directory of listed A-share companies on the Shenzhen Stock Exchange (SZSE), covering both the Main Board and ChiNext. Users can paginate through all listings or search for specific equities using a 6-digit stock code or Chinese company short name. Responses include stock codes, names, listing dates, trading boards, industry classifications, and share capital figures.

### Use cases

- Looking up company metadata and listing details by a 6-digit SZSE stock code.
- Searching for listed Shenzhen equities using their Chinese company short name.
- Paginating through all active Main Board and ChiNext stocks to build an A-share equity master list.
- Extracting industry classifications and outstanding share capital metrics for Shenzhen-listed firms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szse-cn/list-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return from the page (1-20). |
| `page` | number | No | 1-based page number. |
| `query` | string | No | Optional 6-digit stock code (e.g. '000001', '300750') or Chinese company short name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "board": "主板",
      "code": "000001",
      "float_shares_100m": 194.05,
      "industry": "J 金融业",
      "listing_date": "1991-04-03",
      "name": "平安银行",
      "total_shares_100m": 194.05,
      "url": "https://www.szse.cn/certificate/individual/index.html?code=000001"
    }
  ],
  "page": 1,
  "page_count": 146,
  "query": null,
  "returned": 20,
  "source_url": "https://www.szse.cn/api/report/ShowReport/data?SHOWTYPE=JSON&CATALOGID=1110&TABKEY=tab1&PAGENO=1",
  "total_records": 2906,
  "trade_date": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].code` | The 6-digit stock ticker code assigned to the listed equity. |
| `items[].name` | The official abbreviated company name in Chinese. |
| `items[].board` | The market segment where the stock trades, such as the Main Board (主板). |
| `items[].industry` | The industry sector code and name assigned to the company. |
| `items[].listing_date` | The initial public listing date formatted as YYYY-MM-DD. |
| `items[].total_shares_100m` | The total number of issued shares, expressed in units of 100 million shares. |
| `items[].float_shares_100m` | The number of freely floating shares available for trading, in units of 100 million shares. |
| `items[].url` | The official SZSE disclosure portal URL for the individual company. |
| `page` | The 1-based page number returned in the current response. |
| `total_records` | The total count of listed stock records matching the request. |

### Notes

- Pagination is controlled by the `page` parameter (1-based) and `limit` parameter, which accepts values between 1 and 20.
- The `query` parameter accepts either an exact 6-digit stock code (such as '000001' or '300750') or a Chinese company name string.
- For high-level exchange statistics and aggregate trading metrics, see [szse-cn/get-market-overview](get-market-overview.md).
- Data comes from Shenzhen Stock Exchange and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szse-cn/list-stocks.json`](../../../catalog/models/szse-cn/list-stocks.json) · Store page: https://www.sandbase.ai/model/szse-cn/list-stocks
