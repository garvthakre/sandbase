# Taiwan Stock Exchange Security Code Lookup API: pricing, parameters and code examples

`twse-com-tw/search-securities` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Fsearch-securities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a company or ETF name to its TWSE security code before calling a per-security function; also validates that a code exists.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fsearch-securities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Fsearch-securities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/search-securities", "query": "00632"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/search-securities', {'query': '00632'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/search-securities", {
  "query": "00632"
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
	result, err := c.Run(ctx, "twse-com-tw/search-securities", sandbase.Params{
		"query": "00632",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/search-securities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Name language: zh = Traditional Chinese short name, en = English short name.  |
| `query` | string | yes | Code prefix (e.g. 0063) or name fragment.  |

## Details

This API returns matching Taiwan Stock Exchange (TWSE) security codes and names based on a search term. It accepts a code prefix or name fragment via the query parameter, along with an optional language selector for Chinese or English results.

### Use cases

- Implement autocomplete input fields for Taiwan stock and ETF symbol searches.
- Resolve user-submitted company names to official TWSE ticker symbols prior to fetching price data.
- Validate whether a given stock or ETF symbol currently exists on the exchange.
- Retrieve English and Traditional Chinese display names for a known security code prefix.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/search-securities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "00632"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Name language: zh = Traditional Chinese short name, en = English short name. |
| `query` | string | Yes | Code prefix (e.g. 0063) or name fragment. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "exchange": "TWSE",
  "lang": "zh",
  "observed_at_ms": 1798474892684,
  "query": "00632",
  "securities": [
    {
      "code": "00632R",
      "name": "元大台灣50反1"
    }
  ],
  "source_url": "https://www.twse.com.tw/rwd/zh/api/codeQuery?query=00632",
  "truncated": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of securities returned in the search response. |
| `exchange` | Identifier of the stock exchange, fixed as TWSE. |
| `lang` | Language code used for security names, such as 'zh' for Traditional Chinese or 'en' for English. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the search was executed. |
| `query` | The search string or prefix passed in the request. |
| `securities[].code` | The official TWSE ticker symbol or security code, such as '00632R'. |
| `securities[].name` | The short name of the stock or ETF in the requested language. |
| `truncated` | Boolean flag indicating whether the result list was capped because the query matched too many securities. |

### Notes

- The query parameter accepts numeric ticker prefixes as well as text fragments from security names.
- When truncated is true, submit a longer or more specific query string to narrow down results.
- Resolved security codes can be passed directly to security-specific endpoints such as [twse-com-tw/daily-prices](daily-prices.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/search-securities.json`](../../../catalog/models/twse-com-tw/search-securities.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/search-securities
