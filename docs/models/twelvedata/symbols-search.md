# Twelve Data Symbols Search API: pricing, parameters and code examples

`twelvedata/symbols-search` · data API · Twelve Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twelve-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twelvedata%2Fsymbols-search#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Resolve a company name or ticker fragment to Twelve Data symbols, with exchange, MIC, currency, and instrument type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fsymbols-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twelvedata%2Fsymbols-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<symbol>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twelvedata/symbols-search", "symbol": "<symbol>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twelvedata/symbols-search', {'symbol': '<symbol>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twelvedata/symbols-search", {
  "symbol": "<symbol>"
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
	result, err := c.Run(ctx, "twelvedata/symbols-search", sandbase.Params{
		"symbol": "<symbol>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twelvedata/symbols-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Ticker, name fragment, or one identifier. One search string. A comma-separated list is not accepted.  |
| `show_plan` | boolean |  | Include access.plan on each match. Default false.  |
| `outputsize` | number |  | Matches to return, from 1 to 120. Default 30. The credit is per request, not per match.  |

## Details

The Twelve Data Symbols Search API resolves company names or partial ticker strings into matching symbols, sorted by relevance. It requires a search query string and supports optional parameters to control result count and plan visibility. Responses include instrument metadata such as country, currency, exchange, MIC code, and instrument type.

### Use cases

- Look up the correct ticker symbol for an asset using a partial company name.
- Identify the exchange and MIC code associated with a specific stock.
- Verify the trading currency and timezone for international financial instruments.
- Retrieve valid symbols to pass into downstream pricing endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twelvedata/symbols-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "<symbol>"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | Ticker, name fragment, or one identifier. One search string. A comma-separated list is not accepted. |
| `outputsize` | number | No | Matches to return, from 1 to 120. Default 30. The credit is per request, not per match. |
| `show_plan` | boolean | No | Include access.plan on each match. Default false. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "country": "United Kingdom",
      "currency": "EUR",
      "exchange": "CBOE",
      "exchange_timezone": "Europe/London",
      "instrument_name": "XAMS TEST SYMBOL",
      "instrument_type": "Common Stock",
      "mic_code": "BCXE",
      "symbol": "TESTA"
    }
  ],
  "status": "ok"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[]` | List of matching instrument objects ordered from most relevant to least relevant. |
| `data[].country` | The country where the instrument is traded or registered. |
| `data[].currency` | The three-letter currency code used for trading the instrument. |
| `data[].exchange` | The name or abbreviation of the exchange listing the instrument. |
| `data[].exchange_timezone` | The IANA timezone identifier for the listing exchange. |
| `data[].instrument_name` | The full name or title of the financial instrument. |
| `data[].instrument_type` | The asset class or security type, such as Common Stock. |
| `data[].mic_code` | The four-character Market Identifier Code (MIC) for the trading venue. |
| `data[].symbol` | The trading symbol identifier assigned to the instrument. |
| `status` | The execution status of the API request, returning 'ok' on success. |

### Notes

- The `symbol` parameter accepts only a single query string; comma-separated identifiers are not supported.
- The `outputsize` parameter controls the number of returned matches, ranging from 1 to 120 (defaults to 30).
- An empty `data` array indicates no matching symbols were found for the query.
- Use the returned `symbol` value to request market data from [twelvedata/prices-quote](prices-quote.md) or historical data from [twelvedata/prices-series](prices-series.md).
- Data comes from Twelve Data and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twelvedata/symbols-search.json`](../../../catalog/models/twelvedata/symbols-search.json) · Store page: https://www.sandbase.ai/model/twelvedata/symbols-search
