# Capitol Trades Trade Details API: pricing, parameters and code examples

`capitoltrades/get-trade` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Fget-trade#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a tx_id (from search_trades or a pasted trade URL) and need the filing details.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-trade#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-trade#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/get-trade", "tx_id": "20003802829"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/get-trade', {'tx_id': '20003802829'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/get-trade", {
  "tx_id": "20003802829"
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
	result, err := c.Run(ctx, "capitoltrades/get-trade", sandbase.Params{
		"tx_id": "20003802829",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/get-trade` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively, a pasted `https://www.capitoltrades.com/trades/{tx_id}` URL.  |
| `tx_id` | string |  | Capitol Trades transaction id, e.g. `20003802829`. Pattern: ^[0-9]+$.  |

## Details

The Capitol Trades Get Trade API returns detailed disclosure records for a single congressional trade, including transaction dates, traded asset metadata, reporting politician profiles, and official filing URLs. It requires either a numeric transaction ID or a full Capitol Trades trade URL to look up the record. Use this endpoint to inspect the full context of a trade found via search endpoints.

### Use cases

- Retrieve the original House or Senate PDF disclosure link for an individual reported transaction.
- Verify the reported ownership type and transaction value range for a specific political trade.
- Inspect the issuer and asset classification details linked to a trade identified via [capitoltrades/search-trades](search-trades.md).
- Calculate the reporting delay by comparing the transaction date against the official filing publication date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/get-trade" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tx_id": "20003802829"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tx_id` | string | No | Capitol Trades transaction id, e.g. `20003802829`. Pattern: ^[0-9]+$. |
| `url` | string | No | Alternatively, a pasted `https://www.capitoltrades.com/trades/{tx_id}` URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asset": {
    "asset_ticker": "AAPL:US",
    "asset_type": "stock",
    "instrument": null
  },
  "asset_id": "100004942",
  "chamber": "house",
  "comment": "Subholding Of: IRA One",
  "committees": [
    "hsba"
  ],
  "filing_date": "2026-09-22",
  "filing_id": "204853327",
  "filing_url": "https://disclosures-clerk.house.gov/public_disc/ptr-pdfs/2026/20035499.pdf",
  "has_capital_gains": false,
  "issuer": {
    "c2iq": "B9LVU1B7",
    "country": "us",
    "issuer_id": "429789",
    "name": "Apple Inc",
    "sector": "information-technology",
    "state": "ca",
    "ticker": "AAPL:US",
    "url": "https://www.capitoltrades.com/issuers/429789"
  },
  "issuer_id": "429789",
  "labels": [],
  "observed_at_ms": 1798477739905,
  "owner": "spouse",
  "politician": {
    "chamber": "house",
    "dob": "1955-03-22",
    "first_name": "Peter",
    "gender": "male",
    "last_name": "Sessions",
    "nickname": "Pete",
    "party": "republican",
    "politician_id": "S000250",
    "state": "tx",
    "url": "https://www.capitoltrades.com/politicians/S000250"
  },
  "politician_id": "S000250",
  "price": 339.75,
  "pub_date": "2026-09-23T13:05:07Z",
  "reporting_gap_days": 0,
  "size": 516,
  "size_range_high": 736,
  "size_range_low": 295,
  "source": "bff.capitoltrades.com",
  "tx_date": "2026-09-22",
  "tx_id": "20003802829",
  "tx_type": "sell",
  "tx_type_extended": null,
  "url": "https://www.capitoltrades.com/trades/20003802829",
  "value": 175000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tx_id` | The unique numerical identifier for the transaction record. |
| `tx_date` | The date when the trade execution took place, formatted as YYYY-MM-DD. |
| `tx_type` | The transaction action type, such as sell or buy. |
| `value` | The estimated midpoint transaction value in US dollars. |
| `filing_url` | The direct URL linking to the official House or Senate PDF disclosure document. |
| `reporting_gap_days` | The number of days elapsed between the trade transaction date and its filing date. |
| `politician.politician_id` | The unique alphanumeric identifier for the politician who reported the trade. |
| `issuer.issuer_id` | The unique identifier of the entity or company issuing the traded security. |
| `owner` | The declared owner of the traded asset, such as self, spouse, or child. |
| `size_range_low` | The lower bound of the estimated number of shares or units involved in the transaction. |

### Notes

- Accepts either a string containing only digits for `tx_id` (matching `^[0-9]+$`) or a full URL in the `url` parameter.
- Additional details about the reporting official can be looked up using [capitoltrades/get-politician](get-politician.md) with the returned `politician_id`.
- Additional information regarding the company can be retrieved via [capitoltrades/get-issuer](get-issuer.md) using the `issuer_id` field.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/get-trade.json`](../../../catalog/models/capitoltrades/get-trade.json) · Store page: https://www.sandbase.ai/model/capitoltrades/get-trade
