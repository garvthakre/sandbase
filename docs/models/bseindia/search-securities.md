# BSE India Security Directory API: pricing, parameters and code examples

`bseindia/search-securities` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Fsearch-securities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a company name or ticker to a 6-digit scrip code; every other function needs one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fsearch-securities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Fsearch-securities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/search-securities", "query": "tata motors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/search-securities', {'query': 'tata motors'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/search-securities", {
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
	result, err := c.Run(ctx, "bseindia/search-securities", sandbase.Params{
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

Same call via the path form: `POST /v1/api/bseindia/search-securities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Company name, ticker (security id), scrip code or ISIN.  |

## Details

This API searches Bombay Stock Exchange (BSE) listings by company name, security ID, scrip code, or ISIN. It returns matching securities across equity, derivative, and debt segments alongside their unique scrip codes and quote URLs.

### Use cases

- Resolve a company name or ticker into a 6-digit scrip code required by downstream BSE endpoints.
- Look up a security's BSE listing and segment details using its 12-character ISIN.
- Differentiate between equity, debt, and derivative listings for the same issuer.
- Retrieve direct BSE website quote URLs for specific securities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/search-securities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "tata motors"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Company name, ticker (security id), scrip code or ISIN. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "observed_at_ms": 1798474668159,
  "query": "tata motors",
  "results": [
    {
      "isin": "INE155A01022",
      "name": "Tata Motors Passenger Vehicles Ltd",
      "scripcode": "500570",
      "security_id": "TMPV",
      "segment": "in Equity T+1",
      "url": "https://www.bseindia.com/stock-share-price/tata-motors-passenger-vehicles-ltd/tmpv/500570/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching security records returned for the query. |
| `observed_at_ms` | Timestamp when the search response was generated, expressed in Unix milliseconds. |
| `query` | The raw search string submitted in the request. |
| `results[].isin` | The 12-character International Securities Identification Number assigned to the security. |
| `results[].name` | The official registered name of the company or instrument. |
| `results[].scripcode` | The unique 6-digit numeric identifier assigned by the BSE. |
| `results[].security_id` | The short trading symbol or ticker code used on the exchange. |
| `results[].segment` | The market segment where the instrument trades, such as equity settlement or derivatives. |
| `results[].url` | The full canonical URL for the security's quote and detail page on the BSE India website. |

### Notes

- The input query accepts partial company names, ticker symbols, 6-digit scrip codes, or 12-character ISINs.
- Securities may appear multiple times in the results array if they trade across different market segments, such as cash equity and derivatives.
- Use the returned `scripcode` to query downstream endpoints such as [bseindia/get-quote](get-quote.md) or [bseindia/get-price-history](get-price-history.md).
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/search-securities.json`](../../../catalog/models/bseindia/search-securities.json) · Store page: https://www.sandbase.ai/model/bseindia/search-securities
