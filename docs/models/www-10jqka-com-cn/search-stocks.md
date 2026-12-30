# 10jqka China Stock Fundamentals Search Stocks API: pricing, parameters and code examples

`www-10jqka-com-cn/search-stocks` · data API · 10jqka China Stock Fundamentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/10jqka-china-stock-fundamentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-10jqka-com-cn%2Fsearch-stocks#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Resolving a company name, pinyin abbreviation, or partial ticker into a 10jqka stock code before fetching financial indicators, statements, or daily K-line bars.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fsearch-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-10jqka-com-cn%2Fsearch-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-10jqka-com-cn/search-stocks", "query": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-10jqka-com-cn/search-stocks', {'query': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-10jqka-com-cn/search-stocks", {
  "query": "600519"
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
	result, err := c.Run(ctx, "www-10jqka-com-cn/search-stocks", sandbase.Params{
		"query": "600519",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-10jqka-com-cn/search-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum matches to return.  |
| `query` | string | yes | Stock code, Chinese name, or pinyin initials (e.g. '600519', 'gzmt', '贵州茅台').  |

## Details

This API searches A-share, Hong Kong, and US equities listed on 10jqka (Tonghuashun) and returns matching stock codes, market metadata, and company names. It accepts a search query string containing a 6-digit ticker code, Chinese company name, or pinyin initials, alongside an optional result limit.

### Use cases

- Resolving colloquial Chinese company names or pinyin abbreviations into standardized stock tickers.
- Powering autocomplete input fields for equity research and trading dashboards.
- Identifying the market classification and exchange ID for a given stock symbol.
- Obtaining valid stock codes prior to requesting financial statements or historical price data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-10jqka-com-cn/search-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum matches to return. |
| `query` | string | Yes | Stock code, Chinese name, or pinyin initials (e.g. '600519', 'gzmt', '贵州茅台'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "basic_url": "https://basic.10jqka.com.cn/600519/",
      "code": "600519",
      "market_group": "a_share",
      "market_id": 17,
      "name": "贵州茅台",
      "pinyin": "gzmt"
    }
  ],
  "query": "600519",
  "returned": 1,
  "source_url": "https://news.10jqka.com.cn/public/index_keyboard_600519_stock,hk,usa_5_1_jsonp.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of securities matching the search query. |
| `items[].basic_url` | Web address pointing to the security's fundamentals profile on 10jqka. |
| `items[].code` | Trading symbol or stock code assigned to the security. |
| `items[].market_group` | Market category string representing the exchange tier, such as 'a_share'. |
| `items[].market_id` | Internal numeric identifier used by 10jqka for the exchange or market. |
| `items[].name` | Official Chinese name of the listed company or asset. |
| `items[].pinyin` | Pinyin initials of the company's Chinese name in lowercase. |
| `query` | The exact search string submitted in the request. |
| `returned` | Number of matched records returned in the response array. |
| `source_url` | Original data source URL queried to fulfill the request. |

### Notes

- The `query` parameter supports numeric codes, simplified Chinese characters, and Latin pinyin initials.
- The `limit` parameter controls the maximum number of items returned in the `items[]` array.
- Stock codes returned in `items[].code` can be passed directly to [www-10jqka-com-cn/get-financial-indicators](get-financial-indicators.md) or [www-10jqka-com-cn/get-daily-kline](get-daily-kline.md).
- Data comes from 10jqka China Stock Fundamentals and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-10jqka-com-cn/search-stocks.json`](../../../catalog/models/www-10jqka-com-cn/search-stocks.json) · Store page: https://www.sandbase.ai/model/www-10jqka-com-cn/search-stocks
