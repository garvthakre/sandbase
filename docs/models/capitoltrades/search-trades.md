# Capitol Trades Search Trades API: pricing, parameters and code examples

`capitoltrades/search-trades` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Fsearch-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent US congressional stock purchases or sales, one politician's or one issuer's trades, trades by party, chamber, state, committee, asset type or sector, or a custom transaction-date window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fsearch-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fsearch-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/search-trades"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/search-trades', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/search-trades", {});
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
	result, err := c.Run(ctx, "capitoltrades/search-trades", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/search-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous call's `next_cursor` (a page number) to continue.  |
| `sort` | string |  | Default `-pubDate` (most recently published first).  |
| `label` | string |  | Label.  |
| `party` | string |  | Party.  |
| `state` | string |  | Politician's US state, two-letter code (e.g. `ca`).  |
| `sector` | string |  | GICS sector slug, e.g. `information-technology`, `health-care`, `financials`.  |
| `chamber` | string |  | Chamber.  |
| `country` | string |  | Issuer's country, ISO-2 (e.g. `us`, `ch`).  |
| `tx_date` | string |  | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`.  |
| `tx_type` | string |  | Tx type.  |
| `issuer_id` | string |  | Numeric issuer id, e.g. `429789` (from search_issuers, list_issuers or a trade row). Pattern: ^[0-9]+$.  |
| `page_size` | number |  | Rows per page, default 24 (the site accepts up to 100).  |
| `asset_type` | string |  | Asset type slug: `stock`, `etf`, `corporate-bond`, `crypto`, `mutual-fund`, `municipal-security`, `non-public-stock`, ...  |
| `committee_id` | string |  | Committee code as the site uses it, e.g. `hsag` (House Agriculture), `ssfi` (Senate Finance).  |
| `issuer_state` | string |  | Issuer's US state, two-letter code.  |
| `politician_id` | string |  | Bioguide-style politician id, e.g. `P000197` (from list_politicians, get_politician or a trade row).  |

## Details

Returns disclosed US congressional stock and asset transactions sorted by publication date. It accepts optional filters for politician, issuer, chamber, party, committee, asset type, sector, transaction type, and date windows.

### Use cases

- Track recent stock purchases and sales disclosed by members of Congress.
- Monitor trading activity for a specific company using its numeric issuer ID.
- Audit trades made by politicians serving on specific congressional committees.
- Analyze trade volume by political party or legislative chamber within a custom date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/search-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_type` | string | No | Asset type slug: `stock`, `etf`, `corporate-bond`, `crypto`, `mutual-fund`, `municipal-security`, `non-public-stock`, ... |
| `chamber` | string | No | Chamber. |
| `committee_id` | string | No | Committee code as the site uses it, e.g. `hsag` (House Agriculture), `ssfi` (Senate Finance). |
| `country` | string | No | Issuer's country, ISO-2 (e.g. `us`, `ch`). |
| `issuer_id` | string | No | Numeric issuer id, e.g. `429789` (from search_issuers, list_issuers or a trade row). Pattern: ^[0-9]+$. |
| `issuer_state` | string | No | Issuer's US state, two-letter code. |
| `label` | string | No | Label. |
| `page` | number | No | 1-based page; pass the previous call's `next_cursor` (a page number) to continue. |
| `page_size` | number | No | Rows per page, default 24 (the site accepts up to 100). |
| `party` | string | No | Party. |
| `politician_id` | string | No | Bioguide-style politician id, e.g. `P000197` (from list_politicians, get_politician or a trade row). |
| `sector` | string | No | GICS sector slug, e.g. `information-technology`, `health-care`, `financials`. |
| `sort` | string | No | Default `-pubDate` (most recently published first). |
| `state` | string | No | Politician's US state, two-letter code (e.g. `ca`). |
| `tx_date` | string | No | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`. |
| `tx_type` | string | No | Tx type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "observed_at_ms": 1798474824204,
  "page": 1,
  "page_size": 24,
  "total_count": 38877,
  "total_pages": 1620,
  "trades": [
    {
      "chamber": "house",
      "comment": "Subholding Of: CETERA",
      "issuer": {
        "c2iq": "SH9VU1F2",
        "country": "us",
        "issuer_id": "433770",
        "name": "NVIDIA Corporation",
        "sector": "information-technology",
        "state": "ca",
        "ticker": "NVDA:US",
        "url": "https://www.capitoltrades.com/issuers/433770"
      },
      "issuer_id": "433770",
      "owner": "not-disclosed",
      "politician": {
        "chamber": "house",
        "dob": "1954-05-16",
        "first_name": "Dwight",
        "gender": "male",
        "last_name": "Evans",
        "nickname": null,
        "party": "democrat",
        "politician_id": "E000296",
        "state": "pa",
        "url": "https://www.capitoltrades.com/politicians/E000296"
      },
      "politician_id": "E000296",
      "price": 127.53,
      "pub_date": "2026-12-24T14:05:10Z",
      "reporting_gap_days": 12,
      "tx_date": "2026-12-11",
      "tx_id": "20003808283",
      "tx_type": "sell",
      "tx_type_extended": null,
      "url": "https://www.capitoltrades.com/trades/20003808283",
      "value": 8000
    }
  ],
  "url": "https://www.capitoltrades.com/trades?page=1&pageSize=24"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of trade records returned in the current page. |
| `total_count` | The total number of trade records matching the search criteria across all pages. |
| `trades[].tx_id` | Unique identifier string for the individual transaction record. |
| `trades[].tx_date` | The date when the trade occurred, in YYYY-MM-DD format. |
| `trades[].pub_date` | The ISO 8601 timestamp when the trade disclosure was published. |
| `trades[].reporting_gap_days` | Number of days elapsed between the transaction date and its public disclosure. |
| `trades[].tx_type` | The direction of the transaction, such as 'buy' or 'sell'. |
| `trades[].value` | The estimated transaction value in US dollars. |
| `trades[].issuer.issuer_id` | Numeric identifier for the traded asset's issuing entity. |
| `trades[].politician.politician_id` | Bioguide-formatted unique identifier for the reporting politician. |

### Notes

- Pagination uses 1-based indexing via `page` and accepts a `page_size` up to 100 records (default is 24).
- Filter by date using relative presets (`30d`, `90d`, `180d`, `365d`, `all`) or an explicit range formatted as `YYYY-MM-DD,YYYY-MM-DD`.
- Obtain valid values for `politician_id` from [capitoltrades/list-politicians](list-politicians.md) and `issuer_id` from [capitoltrades/search-issuers](search-issuers.md).
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/search-trades.json`](../../../catalog/models/capitoltrades/search-trades.json) · Store page: https://www.sandbase.ai/model/capitoltrades/search-trades
