# CNBC Symbol Suggest API: pricing, parameters and code examples

`cnbc/symbol-suggest` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fsymbol-suggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the CNBC symbol for a company or instrument before calling quotes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsymbol-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsymbol-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/symbol-suggest", "prefix": "micro"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/symbol-suggest', {'prefix': 'micro'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/symbol-suggest", {
  "prefix": "micro"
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
	result, err := c.Run(ctx, "cnbc/symbol-suggest", sandbase.Params{
		"prefix": "micro",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/symbol-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `prefix` | string | yes | Prefix.  |

## Details

The CNBC Symbol Suggest API returns ticker and security suggestions matching a search term. It requires a query prefix and accepts an optional limit to return matching instruments with their exchange, asset type, and unique issue ID. Use this endpoint to resolve company names or partial tickers into valid symbols for market data lookups.

### Use cases

- Powering autocompletion and typeahead menus in financial search bars.
- Resolving company names into standardized ticker symbols and CNBC issue IDs.
- Looking up the primary exchange and country of origin for a traded security.
- Fetching valid symbol identifiers to query live market pricing endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/symbol-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prefix": "micro"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `prefix` | string | Yes | Prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 8,
  "observed_at_ms": 1798437229522,
  "prefix": "micro",
  "symbols": [
    {
      "country_code": "US",
      "exchange": "NASDAQ",
      "issue_id": 205778,
      "name": "Microsoft Corporation",
      "score": 45,
      "short_name": "Microsoft",
      "symbol": "MSFT",
      "type": "STOCK"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of matching symbols returned in the response array. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the search query was processed. |
| `prefix` | The query prefix string submitted in the request. |
| `symbols[].symbol` | The ticker symbol assigned to the financial instrument. |
| `symbols[].name` | Full corporate or instrument name. |
| `symbols[].short_name` | Abbreviated or common name of the entity. |
| `symbols[].issue_id` | Unique numeric identifier assigned to the security by CNBC. |
| `symbols[].exchange` | Name of the stock exchange where the security is listed, such as NASDAQ. |
| `symbols[].country_code` | Two-letter ISO country code associated with the security. |
| `symbols[].type` | Security classification type, such as STOCK. |

### Notes

- The `prefix` parameter matches against both ticker symbols and company names.
- Use the `limit` parameter to constrain the maximum number of returned results.
- Symbols retrieved from this endpoint can be queried for current pricing via [cnbc/quotes](quotes.md).
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/symbol-suggest.json`](../../../catalog/models/cnbc/symbol-suggest.json) · Store page: https://www.sandbase.ai/model/cnbc/symbol-suggest
