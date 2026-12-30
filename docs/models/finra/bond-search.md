# FINRA bond, equity short Bond Search API: pricing, parameters and code examples

`finra/bond-search` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbond-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here when you only have a ticker-like symbol prefix (AAPL) or a partial CUSIP; then call bond_detail with a returned cusip or symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/bond-search", "query": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/bond-search', {'query': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/bond-search", {
  "query": "AAPL"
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
	result, err := c.Run(ctx, "finra/bond-search", sandbase.Params{
		"query": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/bond-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page (1-100).  |
| `query` | string | yes | Prefix of a TRACE symbol (AAPL) or CUSIP (037833). FINRA's BondSearch matches symbol and CUSIP prefixes only, not issuer names. Pattern: ^[A-Za-z0-9. ]+$.  |
| `offset` | number |  | Zero-based offset into the result list.  |

## Details

This API searches FINRA's TRACE database for corporate and agency bonds using a TRACE symbol prefix or partial CUSIP. It accepts an alphanumeric search query alongside pagination parameters and returns matching bond symbols, CUSIPs, and bond category codes. Use this endpoint to resolve an equity ticker or issuer prefix into specific bond identifiers before querying downstream instrument endpoints.

### Use cases

- Resolving a stock ticker prefix into a list of active corporate bond identifiers.
- Looking up full nine-character CUSIPs from a six-character issuer prefix.
- Collecting bond symbols to use as inputs for bond trade and price history queries.
- Verifying TRACE bond types and web reference links for fixed income security masters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/bond-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page (1-100). |
| `offset` | number | No | Zero-based offset into the result list. |
| `query` | string | Yes | Prefix of a TRACE symbol (AAPL) or CUSIP (037833). FINRA's BondSearch matches symbol and CUSIP prefixes only, not issuer names. Pattern: ^[A-Za-z0-9. ]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 20,
  "next_offset": 20,
  "observed_at_ms": 1798474709964,
  "offset": 0,
  "query": "AAPL",
  "results": [
    {
      "bond_type": "CA",
      "cusip": "037833AK6",
      "symbol": "AAPL4001809",
      "url": "https://www.finra.org/finra-data/fixed-income/bond?cusip=037833AK6&bondType=CA"
    }
  ],
  "source": "FixedIncomeMarket/BondSearch",
  "total": 108
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search prefix string matched against bond symbols and CUSIPs. |
| `total` | The total count of bond records matching the search query. |
| `limit` | The maximum number of bond records returned in the current response. |
| `offset` | The zero-based index indicating the start of the current page of results. |
| `next_offset` | The offset value to provide in the subsequent request to fetch the next page of results. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the search data was generated. |
| `results[].cusip` | The standard nine-character CUSIP identifier for the bond. |
| `results[].symbol` | The full TRACE market symbol assigned to the bond. |
| `results[].bond_type` | The classification code of the security, such as CA for corporate and agency bonds. |
| `results[].url` | Direct FINRA web page URL displaying details for the given CUSIP and bond type. |

### Notes

- The query parameter matches only prefixes of TRACE symbols or CUSIPs and does not search company or issuer names.
- Pagination is controlled via offset and limit parameters, where limit accepts integers from 1 to 100.
- Take the returned cusip or symbol values to look up instrument terms in [finra/bond-detail](bond-detail.md) or historical trade prints in [finra/bond-trades](bond-trades.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/bond-search.json`](../../../catalog/models/finra/bond-search.json) · Store page: https://www.sandbase.ai/model/finra/bond-search
