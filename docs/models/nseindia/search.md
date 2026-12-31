# NSE India Symbol Search API: pricing, parameters and code examples

`nseindia/search` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you have a company name and need its NSE symbol for every other function.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/search", "query": "tata motors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/search', {'query': 'tata motors'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/search", {
  "query": "tata motors"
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
	result, err := c.Run(ctx, "nseindia/search", sandbase.Params{
		"query": "tata motors",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Company name or symbol fragment, 1-100 characters.  |

## Details

This API searches National Stock Exchange of India (NSE) equity listings using a company name or ticker fragment. It requires a text query between 1 and 100 characters and returns matching company records with their trading symbols, security series, and quote URLs. Use this endpoint to look up the exact NSE symbol needed for downstream equity data requests.

### Use cases

- Resolving a user-entered business name into its official NSE trading symbol.
- Powering autocomplete search inputs in financial dashboards and trading tools.
- Distinguishing between ordinary equity shares and differential voting rights (DVR) issues for the same issuer.
- Obtaining the exact symbol required to fetch detailed prices via [nseindia/quote](quote.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "tata motors"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Company name or symbol fragment, 1-100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 3,
  "country": "IN",
  "exchange": "NSE",
  "observed_at_ms": 1798474538231,
  "query": "tata motors",
  "results": [
    {
      "company_name": "Tata Motors Limited",
      "segment": "in equity",
      "series": "EQ",
      "symbol": "TMCV",
      "url": "https://www.nseindia.com/get-quote/equity/TMCV/Tata-Motors-Limited"
    }
  ],
  "source_url": "https://www.nseindia.com/api/NextApi/globalSearch/equity?symbol=tata+motors"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of equity results matched by the query. |
| `observed_at_ms` | Unix timestamp in milliseconds when the search query was executed. |
| `query` | Search text submitted in the request. |
| `results[].company_name` | Full registered corporate name of the issuer. |
| `results[].symbol` | NSE ticker symbol used to identify the equity across exchange operations. |
| `results[].series` | NSE trading series code, such as EQ for standard equity or BE for trade-for-trade settlement. |
| `results[].segment` | Market segment classification for the asset, such as 'in equity'. |
| `results[].url` | Direct URL to the company's quote overview page on the NSE website. |

### Notes

- The `query` parameter accepts strings ranging from 1 to 100 characters.
- A single query can return multiple entries for an issuer if it has multiple listed share classes, such as standard equity (EQ) and DVR shares (BE).
- Pass the retrieved `results[].symbol` value into [nseindia/quote](quote.md) or [nseindia/historical-prices](historical-prices.md) to view market data.
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/search.json`](../../../catalog/models/nseindia/search.json) · Store page: https://www.sandbase.ai/model/nseindia/search
