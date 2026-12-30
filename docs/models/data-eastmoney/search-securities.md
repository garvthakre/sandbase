# Eastmoney data center Search Securities API: pricing, parameters and code examples

`data-eastmoney/search-securities` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fsearch-securities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you only know a company name or a partial code; then call quote, leaderboard_stock_history or announcements with the returned code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fsearch-securities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fsearch-securities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/search-securities", "query": "贵州茅台"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/search-securities', {'query': '贵州茅台'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/search-securities", {
  "query": "贵州茅台"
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
	result, err := c.Run(ctx, "data-eastmoney/search-securities", sandbase.Params{
		"query": "贵州茅台",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/search-securities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `count` | number |  | Maximum matches to return.  |
| `query` | string | yes | Company name (Chinese), pinyin initials (GZMT) or a code prefix.  |

## Details

This API resolves company names, pinyin initials, or partial codes to matching A-share securities. It returns matching records with their 6-digit stock codes, company names, and market-prefixed quote identifiers. Requests require a search query string and accept an optional match limit.

### Use cases

- Resolving user search input into exact 6-digit A-share stock codes for portfolio tracking.
- Retrieving the quote_id needed to request real-time pricing from [data-eastmoney/quote](quote.md).
- Powering search autocomplete fields using pinyin abbreviations or numeric ticker prefixes.
- Mapping company names found in financial reports to stock codes to query [data-eastmoney/announcements](announcements.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/search-securities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "贵州茅台"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `count` | number | No | Maximum matches to return. |
| `query` | string | Yes | Company name (Chinese), pinyin initials (GZMT) or a code prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798474677911,
  "query": "贵州茅台",
  "results": [
    {
      "classify": "AStock",
      "code": "600519",
      "exchange_code": "2",
      "market": "1",
      "name": "贵州茅台",
      "pinyin": "GZMT",
      "quote_id": "1.600519",
      "quote_url": "https://quote.eastmoney.com/unify/r/1.600519",
      "security_type": "1",
      "security_type_name": "沪A"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of matching security records returned in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the search query was executed. |
| `query` | The search term provided in the request. |
| `results[].classify` | Security classification string, such as AStock. |
| `results[].code` | Standard 6-digit stock code assigned by the exchange. |
| `results[].market` | Numeric market identifier code representing the listing exchange. |
| `results[].name` | Company name in simplified Chinese characters. |
| `results[].pinyin` | Uppercase pinyin abbreviation for the company name. |
| `results[].quote_id` | Qualified quote identifier formatted as market.code for downstream market data endpoints. |
| `results[].security_type_name` | Localized label describing the board and share category, such as 沪A. |

### Notes

- The query parameter accepts Chinese company names, capitalized pinyin initials (such as GZMT), or partial numeric ticker prefixes.
- Set count to cap the total number of suggestions returned.
- Use the returned quote_id as the primary identifier when calling [data-eastmoney/quote](quote.md).
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/search-securities.json`](../../../catalog/models/data-eastmoney/search-securities.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/search-securities
