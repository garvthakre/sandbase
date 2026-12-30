# Federal Reserve Bank of Repo Operations API: pricing, parameters and code examples

`newyorkfed/repo-operations` · data API · Federal Reserve Bank of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-bank-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=newyorkfed%2Frepo-operations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring NY Fed Overnight Reverse Repo (ON RRP) or Standing Repo Facility volumes and offering rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Frepo-operations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Frepo-operations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "newyorkfed/repo-operations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('newyorkfed/repo-operations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("newyorkfed/repo-operations", {});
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
	result, err := c.Run(ctx, "newyorkfed/repo-operations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/newyorkfed/repo-operations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of most recent operations to return (default 5, max 50).  |
| `operation_type` | string |  | Operation type filter (default all).  |

## Details

This API returns recent Repo and Reverse Repo (RRP) operation results from the Federal Reserve Bank of New York. Requests accept optional parameters to specify the number of operations to return and to filter by operation type. When no parameters are provided, it returns the 5 most recent operations of all types.

### Use cases

- Tracking daily volume submitted and accepted in the Overnight Reverse Repo (ON RRP) facility.
- Monitoring offering rates and maturity terms for Standing Repo Facility operations.
- Assessing short-term money market liquidity and Federal Reserve balance sheet operations.
- Comparing demand between standard repurchase agreements and reverse repurchase agreements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/newyorkfed/repo-operations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of most recent operations to return (default 5, max 50). |
| `operation_type` | string | No | Operation type filter (default all). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "auction_status": "Results",
      "maturity_date": "2026-12-29",
      "offering_rate": 4.25,
      "operation_date": "2026-12-28",
      "operation_id": "RP 122826 1",
      "operation_type": "Repo",
      "settlement_date": "2026-12-28",
      "term": "Overnight",
      "total_amt_accepted": 0,
      "total_amt_submitted": 0
    }
  ],
  "source_url": "https://markets.newyorkfed.org/api/rp/all/all/results/last/5.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of operation records returned in the current response. |
| `source_url` | URL string pointing to the source data endpoint for the query. |
| `items[].operation_id` | Unique identifier string assigned to the specific repo or reverse repo operation. |
| `items[].operation_type` | Category of the transaction, such as 'Repo' or 'Reverse Repo'. |
| `items[].operation_date` | Date when the operation took place, formatted as YYYY-MM-DD. |
| `items[].settlement_date` | Settlement date for the transaction, formatted as YYYY-MM-DD. |
| `items[].maturity_date` | Maturity date when the agreement terminates, formatted as YYYY-MM-DD. |
| `items[].offering_rate` | Interest rate offered for the operation, expressed as a percentage. |
| `items[].term` | Duration classification of the agreement, such as 'Overnight'. |
| `items[].total_amt_accepted` | Total dollar amount accepted by the Federal Reserve for the operation. |

### Notes

- The 'limit' parameter defaults to 5 and accepts a maximum of 50 operations.
- The 'operation_type' parameter defaults to 'all' to return both repo and reverse repo operations.
- Operations where no bids were placed or taken display 0 for both 'total_amt_submitted' and 'total_amt_accepted'.
- To track related Federal Reserve reference rates or purchase actions, see [newyorkfed/latest-rates](latest-rates.md) and [newyorkfed/treasury-operations](treasury-operations.md).
- Data comes from Federal Reserve Bank of and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/newyorkfed/repo-operations.json`](../../../catalog/models/newyorkfed/repo-operations.json) · Store page: https://www.sandbase.ai/model/newyorkfed/repo-operations
