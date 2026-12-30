# Boursorama Search Instruments API: pricing, parameters and code examples

`boursorama/search-instruments` · data API · Boursorama · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boursorama.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boursorama%2Fsearch-instruments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a name or ISIN to a Boursorama symbol, then call get_quote / get_bond / get_history with it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fsearch-instruments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boursorama%2Fsearch-instruments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boursorama/search-instruments", "query": "credit agricole"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boursorama/search-instruments', {'query': 'credit agricole'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boursorama/search-instruments", {
  "query": "credit agricole"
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
	result, err := c.Run(ctx, "boursorama/search-instruments", sandbase.Params{
		"query": "credit agricole",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boursorama/search-instruments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page (10 rows per page).  |
| `query` | string | yes | Free text: name, ticker or ISIN.  |
| `country` | string |  | Site country filter code: 33 France, 1 États-Unis, 49 Allemagne, 44 Royaume-Uni, 39 Italie, 41 Suisse, 34 Espagne, 32 Belgique, 31 Pays-Bas, 35 Portugal, 2 Canada.  |
| `category` | string |  | Site category filter: STK action, WNT warrant/certificat, FND OPCVM, ETF tracker, BND obligation, FCP FCPI, FUT future, IND indice, PIN introduction, SPI devises/matières premières, OPT options.  |

## Details

This API searches for financial instruments across Boursorama using a free-text name, ticker, or ISIN code. It returns a paginated list of up to 10 matching assets per page with their symbol identifier, asset category, market name, and latest trading quotes. Queries can be optionally filtered by instrument category and country code.

### Use cases

- Resolve a company name or ISIN to an internal Boursorama symbol for downstream quote lookup.
- Filter debt instruments by entity name using the BND category filter to locate corporate or government bonds.
- Restrict equity searches to specific exchanges using listing country codes such as 33 for France or 1 for the United States.
- Paginate through matching ETFs and mutual funds to display search results in an investment portal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boursorama/search-instruments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "credit agricole"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Site category filter: STK action, WNT warrant/certificat, FND OPCVM, ETF tracker, BND obligation, FCP FCPI, FUT future, IND indice, PIN introduction, SPI devises/matières premières, OPT options. |
| `country` | string | No | Site country filter code: 33 France, 1 États-Unis, 49 Allemagne, 44 Royaume-Uni, 39 Italie, 41 Suisse, 34 Espagne, 32 Belgique, 31 Pays-Bas, 35 Portugal, 2 Canada. |
| `page` | number | No | 1-based page (10 rows per page). |
| `query` | string | Yes | Free text: name, ticker or ISIN. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 10,
  "country": null,
  "has_next_page": true,
  "next_page": 2,
  "observed_at_ms": 1798474673647,
  "page": 1,
  "query": "credit agricole",
  "results": [
    {
      "category": "STK",
      "exchange_code": "PAR",
      "high": 15.83,
      "high_limit": 16.28,
      "last": 15.81,
      "low": 15.765,
      "low_limit": 15.34,
      "market": "Euronext Paris",
      "name": "CREDIT AGRICOLE SA",
      "open": null,
      "previous_close": 15.72,
      "price_text": "15,81 EUR",
      "symbol": "1rPACA",
      "trade_date": "2026-12-28 16:44:52",
      "url": "https://www.boursorama.com/cours/1rPACA/",
      "variation_pct": 0.5725,
      "volume": 853091
    }
  ],
  "source_url": "https://www.boursorama.com/recherche/_instruments/credit%20agricole?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].symbol` | Internal instrument symbol used to query detailed quotes or historical prices. |
| `results[].name` | Official display name of the security or instrument. |
| `results[].category` | Instrument category code, such as STK for stocks, BND for bonds, or ETF for trackers. |
| `results[].market` | Exchange or market where the instrument is traded, such as Euronext Paris. |
| `results[].last` | Last traded price as a decimal number, expressed in local currency or percentage of par for bonds. |
| `results[].price_text` | Formatted string representing the last price alongside its currency or percentage symbol. |
| `results[].variation_pct` | Percentage price change relative to the previous trading session's close. |
| `results[].trade_date` | Timestamp of the last recorded trade in YYYY-MM-DD HH:MM:SS format. |
| `has_next_page` | Boolean flag indicating whether more search result pages exist. |
| `page` | Current 1-based page number of the search results. |

### Notes

- Each page yields a maximum of 10 rows; increment the 1-based `page` parameter when `has_next_page` is true to retrieve more results.
- Common category filters include `STK` (equities), `BND` (bonds), `ETF` (trackers), `FND` (mutual funds), and `IND` (indices).
- Pass the returned `results[].symbol` to [boursorama/get-quote](get-quote.md) for full market depth or [boursorama/get-bond](get-bond.md) for fixed-income details.
- Data comes from Boursorama and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boursorama/search-instruments.json`](../../../catalog/models/boursorama/search-instruments.json) · Store page: https://www.sandbase.ai/model/boursorama/search-instruments
