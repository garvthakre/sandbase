# Marketstack Exchanges List API: pricing, parameters and code examples

`marketstack/exchanges-list` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Fexchanges-list#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

Find a stock exchange and its MIC code, country, city, and website, or page through all of them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fexchanges-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Fexchanges-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/exchanges-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/exchanges-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/exchanges-list", {});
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
	result, err := c.Run(ctx, "marketstack/exchanges-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketstack/exchanges-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count.  |
| `offset` | number |  | Rows to skip for the next page. Default 0.  |
| `search` | string |  | Exchange name, acronym, or MIC fragment, such as nasdaq.  |

## Details

This API returns a paginated list of global stock exchanges along with their Market Identifier Codes (MIC), operational status, and geographic details. It accepts optional parameters for text search as well as limit and offset for pagination.

### Use cases

- Find the operational MIC code for a stock exchange to query market data.
- Look up an exchange's official website, city, and country code.
- Page through the master directory of all supported global exchanges.
- Verify whether a specific exchange or trading segment is currently active.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/exchanges-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Exchange name, acronym, or MIC fragment, such as nasdaq. |
| `limit` | number | No | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count. |
| `offset` | number | No | Rows to skip for the next page. Default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "acronym": "NASDAQ",
      "city": "NEW YORK",
      "comments": "",
      "country": null,
      "country_code": "US",
      "date_creation": "2005-06-27",
      "date_expiry": null,
      "date_last_update": "2026-04-27",
      "date_last_validation": "2026-04-27",
      "exchange_lei": "549300L8X1Q78ERXFD06",
      "exchange_status": "ACTIVE",
      "legal_entity_name": "NASDAQ, INC.",
      "market_category_code": "RMKT",
      "mic": "XNAS",
      "name": "NASDAQ - ALL MARKETS",
      "operating_mic": "XNAS",
      "oprt_sgmt": "OPRT",
      "website": "www.nasdaq.com"
    }
  ],
  "pagination": {
    "count": 100,
    "limit": 100,
    "offset": 0,
    "total": 2904
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].mic` | The four-character Market Identifier Code (ISO 10383) representing the exchange. |
| `data[].operating_mic` | The operational Market Identifier Code that oversees this exchange or market segment. |
| `data[].name` | The full official name of the stock exchange. |
| `data[].acronym` | The standard abbreviation or acronym for the exchange, such as NASDAQ or NYSE. |
| `data[].country_code` | The two-letter ISO country code where the exchange is based. |
| `data[].city` | The city where the exchange's primary operations or headquarters are located. |
| `data[].exchange_status` | The operational state of the exchange, such as ACTIVE. |
| `data[].website` | The official website URL of the exchange. |
| `pagination.limit` | The maximum number of exchange records requested per page. |
| `pagination.total` | The total number of exchange records matching the query. |

### Notes

- Pagination is controlled using the `limit` (between 1 and 100, default 100) and `offset` parameters.
- You can use the resulting `mic` value to filter requests in [marketstack/prices-eod](prices-eod.md) or [marketstack/tickers-search](tickers-search.md).
- Not all listed exchanges have active historical price coverage in the dataset.
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/exchanges-list.json`](../../../catalog/models/marketstack/exchanges-list.json) · Store page: https://www.sandbase.ai/model/marketstack/exchanges-list
