# Capitol Trades Politician Profile API: pricing, parameters and code examples

`capitoltrades/get-politician` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Fget-politician#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a politician_id (from list_politicians, a trade row or a pasted politician URL) and need the profile and their trades.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-politician#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-politician#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/get-politician", "politician_id": "B001236"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/get-politician', {'politician_id': 'B001236'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/get-politician", {
  "politician_id": "B001236"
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
	result, err := c.Run(ctx, "capitoltrades/get-politician", sandbase.Params{
		"politician_id": "B001236",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/get-politician` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively, a pasted `https://www.capitoltrades.com/politicians/{politician_id}` URL.  |
| `page` | number |  | Page of the politician's trades as the site pages them (15 per page observed); pass `next_cursor` to continue.  |
| `politician_id` | string |  | Bioguide-style id, e.g. `P000197` (Nancy Pelosi).  |

## Details

The Capitol Trades Get Politician API retrieves biographical details, political affiliation, trading summary metrics, and a paginated list of financial transactions for a specific US politician. It also returns statistics on the issuers traded by the politician. Requests require either a bioguide-style politician identifier or a direct Capitol Trades politician profile URL.

### Use cases

- Load complete profile metadata and historical trade records for a selected lawmaker.
- Analyze the specific companies or bond funds a politician trades most frequently.
- Calculate disclosure lag times using trade execution dates and publication dates.
- Track active political office tenure and legislative chamber roles alongside transaction volumes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/get-politician" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"politician_id": "B001236"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page of the politician's trades as the site pages them (15 per page observed); pass `next_cursor` to continue. |
| `politician_id` | string | No | Bioguide-style id, e.g. `P000197` (Nancy Pelosi). |
| `url` | string | No | Alternatively, a pasted `https://www.capitoltrades.com/politicians/{politician_id}` URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "age": 76,
  "chamber": "senate",
  "date_of_birth": "1950-12-10",
  "district": null,
  "issuers_count": 141,
  "issuers_traded": [
    {
      "c2iq": "ZLXVU1C9",
      "country": "us",
      "issuer_id": "2334836",
      "name": "INVESCO SHORT TERM TREAS ETF",
      "sector": null,
      "state": "il",
      "stats": {
        "count_politicians": 1,
        "count_trades": 12,
        "date_first_traded": "2024-09-06",
        "date_last_traded": "2026-04-02",
        "volume": 145000
      },
      "ticker": "TBLL:US",
      "url": "https://www.capitoltrades.com/issuers/2334836"
    }
  ],
  "issuers_traded_count": 100,
  "last_traded": "2026-11-27",
  "links": [
    {
      "label": "Official website",
      "url": "https://www.boozman.senate.gov/public"
    }
  ],
  "name": "John Boozman",
  "observed_at_ms": 1798477737887,
  "page": 1,
  "party": "republican",
  "politician_id": "B001236",
  "state": "ar",
  "total_pages": 38,
  "trades": {
    "count": 12,
    "items": [
      {
        "chamber": "senate",
        "comment": null,
        "issuer": {
          "c2iq": "ZLNVU1B7",
          "country": "us",
          "issuer_id": "1282836",
          "name": "Wells Fargo & Co",
          "sector": "financials",
          "state": "ca",
          "ticker": "WFC:US",
          "url": "https://www.capitoltrades.com/issuers/1282836"
        },
        "issuer_id": "1282836",
        "owner": "joint",
        "politician": {
          "chamber": "senate",
          "dob": "1950-12-10",
          "first_name": "John",
          "gender": "male",
          "last_name": "Boozman",
          "nickname": null,
          "party": "republican",
          "politician_id": "B001236",
          "state": "ar",
          "url": "https://www.capitoltrades.com/politicians/B001236"
        },
        "politician_id": "B001236",
        "price": 82.28,
        "pub_date": "2026-12-23T02:15:37Z",
        "reporting_gap_days": 25,
        "tx_date": "2026-11-27",
        "tx_id": "10000067113",
        "tx_type": "sell",
        "tx_type_extended": null,
        "url": "https://www.capitoltrades.com/trades/10000067113",
        "value": 8000
      }
    ],
    "total_count": 445
  },
  "trades_count": 445,
  "url": "https://www.capitoltrades.com/politicians/B001236",
  "volume_label": "$4.23M",
  "years_active": "2023 – 2025"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `politician_id` | The unique bioguide-style identifier assigned to the politician. |
| `issuers_traded[].stats.volume` | The cumulative estimated traded volume for the specific issuer in US dollars. |
| `issuers_traded_count` | The number of unique traded issuers returned in the profile summary. |
| `volume_label` | A formatted string representing the politician's total estimated trading volume. |
| `trades.items[].tx_date` | The execution date of the trade in YYYY-MM-DD format. |
| `trades.items[].pub_date` | The ISO 8601 timestamp indicating when the trade disclosure was publicly filed. |
| `trades.items[].reporting_gap_days` | The number of days between the transaction date and its public filing date. |
| `trades.items[].value` | The estimated transaction value in US dollars. |
| `trades.items[].tx_type` | The trade action performed, such as 'buy' or 'sell'. |
| `total_pages` | The total number of trade pages available for pagination. |

### Notes

- You can identify the politician by providing either `politician_id` (retrievable via [capitoltrades/list-politicians](list-politicians.md)) or a full profile `url`.
- Trade records are paginated; pass the `page` integer parameter to navigate up to `total_pages`.
- Specific transactions can be further inspected using [capitoltrades/get-trade](get-trade.md) with the returned `tx_id`.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/get-politician.json`](../../../catalog/models/capitoltrades/get-politician.json) · Store page: https://www.sandbase.ai/model/capitoltrades/get-politician
