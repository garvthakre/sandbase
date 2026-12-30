# Bloomberg OpenFIGI Search Instruments API: pricing, parameters and code examples

`openfigi/search-instruments` · data API · Bloomberg OpenFIGI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bloomberg-openfigi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=openfigi%2Fsearch-instruments#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When you have a company name or keyword and want matching FIGIs, tickers, and exchange listings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Fsearch-instruments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=openfigi%2Fsearch-instruments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "openfigi/search-instruments", "query": "Apple"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('openfigi/search-instruments', {'query': 'Apple'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("openfigi/search-instruments", {
  "query": "Apple"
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
	result, err := c.Run(ctx, "openfigi/search-instruments", sandbase.Params{
		"query": "Apple",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/openfigi/search-instruments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of instruments to return from the page (default 20, max 100).  |
| `query` | string | yes | Free-text search query (for example 'Apple', 'Microsoft', 'Siemens').  |
| `start` | string |  | Opaque pagination cursor returned in continuation.next_start.  |
| `currency` | string |  | Optional ISO currency code filter (for example 'USD').  |
| `exch_code` | string |  | Optional exchange code filter (for example 'US').  |
| `market_sec_des` | string |  | Optional market sector description filter (for example 'Equity').  |

## Details

This endpoint searches the OpenFIGI security catalog and returns matching instruments with their identifiers, market sectors, and ticker symbols. It requires a free-text search query string and supports optional filters for exchange code, currency, and market sector.

### Use cases

- Look up the unique FIGI for an instrument using a company name or issuer keyword.
- Find tickers and debt listings for municipal entities or corporate issuers.
- Filter instrument search results to a specific currency or exchange venue.
- Traverse large sets of matching securities using cursor-based pagination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/openfigi/search-instruments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Apple"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Optional ISO currency code filter (for example 'USD'). |
| `exch_code` | string | No | Optional exchange code filter (for example 'US'). |
| `limit` | number | No | Maximum number of instruments to return from the page (default 20, max 100). |
| `market_sec_des` | string | No | Optional market sector description filter (for example 'Equity'). |
| `query` | string | Yes | Free-text search query (for example 'Apple', 'Microsoft', 'Siemens'). |
| `start` | string | No | Opaque pagination cursor returned in continuation.next_start. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "next_start": "QW9JSVFhZ2JzaXhDUWtjd01Vc3hRMFJXVWpRPSAx.MTJSbPIgHvPsLB9sPF0lYcuJexNKpVCcRNhlQ96Qb50="
  },
  "instruments": [
    {
      "composite_figi": null,
      "exch_code": null,
      "figi": "BBG000D0PWH8",
      "market_sector": "Muni",
      "name": "APPLE VALLEY",
      "security_description": null,
      "security_type": "FIXED",
      "security_type2": "Muni",
      "share_class_figi": null,
      "ticker": "MN APP 5.9 05/01/1995"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.next_start` | An opaque string token passed to the start parameter to fetch the next page of results. |
| `instruments[].figi` | The unique 12-character alphanumeric Financial Instrument Global Identifier assigned to the instrument. |
| `instruments[].name` | The official or reported name of the instrument or issuer. |
| `instruments[].ticker` | The market ticker symbol or coupon and maturity description for the security. |
| `instruments[].market_sector` | The primary market sector of the instrument, such as 'Muni' or 'Equity'. |
| `instruments[].security_type` | The top-level asset category classification, such as 'FIXED'. |
| `instruments[].security_type2` | The secondary, more specific instrument classification. |
| `instruments[].exch_code` | The exchange code where the security is traded, or null if not venue-specific. |
| `instruments[].composite_figi` | The composite-level FIGI grouping multiple listings of the same security, or null if not applicable. |

### Notes

- The limit parameter controls the number of returned instruments, accepting an integer between 1 and 100 with a default of 20.
- Pagination is cursor-based; provide the continuation.next_start string into the start parameter to retrieve the next page.
- For looking up specific known identifiers (such as CUSIP, ISIN, or SEDOL) rather than free-text search, use [openfigi/map-identifier](map-identifier.md).
- To view allowed filter codes for exchange and sector parameters, reference [openfigi/list-mapping-values](list-mapping-values.md).
- Data comes from Bloomberg OpenFIGI and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/openfigi/search-instruments.json`](../../../catalog/models/openfigi/search-instruments.json) · Store page: https://www.sandbase.ai/model/openfigi/search-instruments
