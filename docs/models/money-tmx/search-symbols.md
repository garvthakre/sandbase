# TMX Money Search Symbols API: pricing, parameters and code examples

`money-tmx/search-symbols` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fsearch-symbols#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step: resolve a company name to the `symbol` the other functions take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fsearch-symbols#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fsearch-symbols#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/search-symbols", "query": "royal bank"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/search-symbols', {'query': 'royal bank'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/search-symbols", {
  "query": "royal bank"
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
	result, err := c.Run(ctx, "money-tmx/search-symbols", sandbase.Params{
		"query": "royal bank",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/search-symbols` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Company name or ticker fragment, e.g. `royal bank`, `shopify`, `BAM`.  |
| `include_alternate_venues` | boolean |  | Keep `:CC` and alternative-trading-system listings (OMEGA, PURE, CXD, CHIX, CXB, CX2, ALPHA, LYNX, ...) of the same security.  |

## Details

The TMX Money Search Symbols API searches TSX, TSXV, and US-listed financial instruments by company name or ticker fragment. It requires a text query and returns a list of matching securities with their ticker symbol, formal name, exchange, and instrument type. You can also specify whether to include alternative trading system venues and consolidated quote symbols in the output.

### Use cases

- Resolving user-entered company names into valid ticker symbols for stock search interfaces.
- Mapping Canadian preferred share series and dual-listed US tickers to their primary exchange symbols.
- Building real-time autocomplete suggestions for financial search bars and investment dashboards.
- Looking up the primary symbol needed to query downstream quote and company profile endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/search-symbols" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "royal bank"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_alternate_venues` | boolean | No | Keep `:CC` and alternative-trading-system listings (OMEGA, PURE, CXD, CHIX, CXB, CX2, ALPHA, LYNX, ...) of the same security. |
| `query` | string | Yes | Company name or ticker fragment, e.g. `royal bank`, `shopify`, `BAM`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 7,
  "observed_at_ms": 1798474608911,
  "query": "royal bank",
  "results": [
    {
      "exchange": "TSX",
      "instrument_type": "equity",
      "name": "Royal Bank of Canada",
      "source_url": "https://money.tmx.com/en/quote/RY",
      "symbol": "RY"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching instruments returned in the current response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the search query was executed. |
| `query` | The original text search string submitted in the request. |
| `results[]` | A list of matching instrument records matching the search criteria. |
| `results[].exchange` | The trading venue or stock exchange code where the security is listed, such as TSX or NYE. |
| `results[].instrument_type` | The asset class or security category, such as equity. |
| `results[].name` | The full legal or corporate name of the issuing company or specific share class. |
| `results[].source_url` | The direct web address for the quote page on money.tmx.com. |
| `results[].symbol` | The standardized ticker symbol used to identify the instrument across market data endpoints. |

### Notes

- An empty `results` array with a `count` of 0 indicates that no matching symbols were found for the query.
- Set `include_alternate_venues` to `true` if you require consolidated (`:CC`) listings or ATS venues like OMEGA, PURE, CXD, and ALPHA.
- Use the returned `results[].symbol` values as input parameters for endpoints like [money-tmx/quotes](quotes.md) and [money-tmx/company-profile](company-profile.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/search-symbols.json`](../../../catalog/models/money-tmx/search-symbols.json) · Store page: https://www.sandbase.ai/model/money-tmx/search-symbols
