# HKEXnews Stock ID Lookup API: pricing, parameters and code examples

`hkexnews-hk/lookup-stock` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Flookup-stock#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before search_announcements when you know a stock code or company name but not the HKEXnews stock_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flookup-stock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flookup-stock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/lookup-stock", "query": "700"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/lookup-stock', {'query': '700'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/lookup-stock", {
  "query": "700"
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
	result, err := c.Run(ctx, "hkexnews-hk/lookup-stock", sandbase.Params{
		"query": "700",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/lookup-stock` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Stock code (digits, e.g. 700 or 00700) or a company name fragment (e.g. Tencent).  |
| `status` | string |  | Which securities to search: active (default, currently listed) or inactive (delisted).  |
| `language` | string |  | Language of the returned names: en (default) or zh (Traditional Chinese).  |

## Details

This API resolves a stock code prefix or company name fragment into matching HKEXnews securities, returning their internal stock identifier, normalized five-digit code, and short name. It requires a search query and optionally accepts language preference and listing status filters.

### Use cases

- Look up the internal stock_id needed to search corporate filings in the announcement search endpoint.
- Normalize short stock tickers into padded five-digit HKEX stock codes.
- Power autocomplete search bars for listed Hong Kong equities by company name fragment.
- Locate historical identifiers for delisted securities by filtering for inactive status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/lookup-stock" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "700"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language of the returned names: en (default) or zh (Traditional Chinese). |
| `query` | string | Yes | Stock code (digits, e.g. 700 or 00700) or a company name fragment (e.g. Tencent). |
| `status` | string | No | Which securities to search: active (default, currently listed) or inactive (delisted). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "language": "en",
  "market": "SEHK",
  "observed_at_ms": 1798474724459,
  "query": "700",
  "results": [
    {
      "name": "TENCENT",
      "stock_code": "00700",
      "stock_id": 7609
    }
  ],
  "source_url": "https://www1.hkexnews.hk/search/prefix.do?callback=callback&lang=EN&type=A&name=700&market=SEHK",
  "status": "active",
  "truncated": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of security matches returned in the results array. |
| `query` | The search term supplied in the request, such as a partial stock code or name. |
| `status` | The listing status filter applied to the search, either "active" or "inactive". |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the lookup was executed. |
| `results[].stock_id` | Internal HKEXnews numeric identifier for the security, used as a filter in subsequent API requests. |
| `results[].stock_code` | Five-digit Hong Kong stock exchange security code formatted as a zero-padded string. |
| `results[].name` | Company or security short name displayed in the requested language. |
| `truncated` | Boolean flag indicating whether the result set was capped because matching securities exceeded the maximum limit. |

### Notes

- A numeric `query` evaluates as a stock code prefix, while any non-digit characters trigger a company name partial match.
- Pass the returned `results[].stock_id` to [hkexnews-hk/search-announcements](search-announcements.md) to retrieve corporate filings for that entity.
- Set `status` to `inactive` to look up delisted or suspended securities; omitted or `active` only returns current listings.
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/lookup-stock.json`](../../../catalog/models/hkexnews-hk/lookup-stock.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/lookup-stock
