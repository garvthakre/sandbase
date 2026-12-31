# Capitol Trades Politician Directory API: pricing, parameters and code examples

`capitoltrades/list-politicians` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Flist-politicians#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which members of Congress trade most or most recently, or finding a politician_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Flist-politicians#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Flist-politicians#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/list-politicians"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/list-politicians', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/list-politicians", {});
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
	result, err := c.Run(ctx, "capitoltrades/list-politicians", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/list-politicians` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous call's `next_cursor` (a page number) to continue.  |
| `sort` | string |  | Default `-dateLastTraded`.  |
| `party` | string |  | Party.  |
| `state` | string |  | US state code, e.g. `ca`.  |
| `chamber` | string |  | Chamber.  |
| `tx_date` | string |  | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`.  |
| `committee_id` | string |  | Committee code, e.g. `hsag`.  |

## Details

Returns a paginated list of politicians with disclosed securities trades, including their party, state, trade count, unique issuer count, estimated volume, and most recent trade date. It takes optional filters for congressional chamber, party, state, committee code, transaction date window, sort order, and page number.

### Use cases

- Look up a politician_id to fetch detailed member profiles or individual transactions.
- Identify which members of Congress traded securities most recently within a given time window.
- Rank politicians by total transaction count or estimated trade volume.
- Filter active congressional traders by party, chamber, committee, or state.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/list-politicians" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chamber` | string | No | Chamber. |
| `committee_id` | string | No | Committee code, e.g. `hsag`. |
| `page` | number | No | 1-based page; pass the previous call's `next_cursor` (a page number) to continue. |
| `party` | string | No | Party. |
| `sort` | string | No | Default `-dateLastTraded`. |
| `state` | string | No | US state code, e.g. `ca`. |
| `tx_date` | string | No | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "observed_at_ms": 1798474820951,
  "page": 1,
  "page_size": 12,
  "politicians": [
    {
      "issuers_count": 141,
      "last_traded": "2026-11-27",
      "name": "John Boozman",
      "party": "republican",
      "politician_id": "B001236",
      "state": "ar",
      "trades_count": 445,
      "url": "https://www.capitoltrades.com/politicians/B001236",
      "volume_label": "4.23M"
    }
  ],
  "total_count": 211,
  "total_pages": 18,
  "url": "https://www.capitoltrades.com/politicians?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `politicians[].politician_id` | Unique alphanumeric identifier for the politician. |
| `politicians[].name` | Full name of the politician. |
| `politicians[].party` | Political party affiliation in lowercase, such as republican or democrat. |
| `politicians[].state` | Two-letter lowercase US state code representing the politician's constituency. |
| `politicians[].trades_count` | Total count of disclosed trades matching the query criteria. |
| `politicians[].issuers_count` | Total count of distinct issuers or companies traded. |
| `politicians[].last_traded` | Date of the politician's most recently disclosed trade in YYYY-MM-DD format. |
| `politicians[].volume_label` | Estimated total trade volume formatted as a short string with magnitude suffix, such as 4.23M. |
| `total_count` | Total number of politicians matching the applied filters across all pages. |
| `total_pages` | Total number of available pages based on a page size of 12. |

### Notes

- Results return 12 records per page; pass a 1-based integer to the page parameter to request subsequent pages up to total_pages.
- The tx_date parameter accepts preset relative intervals (30d, 90d, 180d, 365d, all) or a custom date range in YYYY-MM-DD,YYYY-MM-DD format.
- Use politician_id with [capitoltrades/get-politician](get-politician.md) to retrieve individual member details or [capitoltrades/search-trades](search-trades.md) to find their specific filings.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/list-politicians.json`](../../../catalog/models/capitoltrades/list-politicians.json) · Store page: https://www.sandbase.ai/model/capitoltrades/list-politicians
