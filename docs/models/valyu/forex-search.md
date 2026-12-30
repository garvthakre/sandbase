# Valyu Forex Search API: pricing, parameters and code examples

`valyu/forex-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fforex-search#inspect)

**Price:** variable (reference: $0.12) · **Modes:** sync

Find currency-pair exchange rates and their history in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.12)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fforex-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fforex-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/forex-search", "query": "USD EUR exchange rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/forex-search', {'query': 'USD EUR exchange rate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/forex-search", {
  "query": "USD EUR exchange rate"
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
	result, err := c.Run(ctx, "valyu/forex-search", sandbase.Params{
		"query": "USD EUR exchange rate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/forex-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "USD EUR exchange rate".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |

## Details

The Valyu Forex Search API returns currency-pair exchange rate records and historical rate data matching natural-language queries. Requests require a query string and can optionally specify a result limit between 1 and 10. Returned records are sorted by relevance and contain markdown-formatted content.

### Use cases

- Look up current and historical conversion rates between specific currency pairs.
- Retrieve historical exchange rate movements for multi-currency financial reporting.
- Provide foreign exchange reference data for cross-border billing and commerce systems.
- Query currency valuation changes to evaluate international macro trends.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/forex-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "USD EUR exchange rate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "USD EUR exchange rate". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "error_type": "no_data_available",
  "query": "USD EUR exchange rate",
  "results": [],
  "retryable": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `error_type` | Identifier indicating the reason data was not returned, such as no_data_available. |
| `query` | The natural-language search term submitted in the request. |
| `results` | List of matching foreign exchange records ranked in descending order of relevance. |
| `retryable` | Boolean indicating whether resending the query could produce successful data. |

### Notes

- The max_num_results parameter accepts integers from 1 to 10 and defaults to 5.
- When no records match the query, the API returns an empty results array and sets retryable to false.
- Each returned record's content is truncated to at most 25,000 characters.
- For other asset classes, query [valyu/crypto-search](crypto-search.md) or [valyu/economic-indicators-search](economic-indicators-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.12 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/forex-search.json`](../../../catalog/models/valyu/forex-search.json) · Store page: https://www.sandbase.ai/model/valyu/forex-search
