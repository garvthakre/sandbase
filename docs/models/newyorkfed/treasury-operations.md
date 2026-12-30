# Federal Reserve Bank of Treasury Operations API: pricing, parameters and code examples

`newyorkfed/treasury-operations` · data API · Federal Reserve Bank of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-bank-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=newyorkfed%2Ftreasury-operations#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting NY Fed outright Treasury purchases or sales, settlement dates, and par amounts submitted/accepted.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Ftreasury-operations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Ftreasury-operations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "newyorkfed/treasury-operations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('newyorkfed/treasury-operations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("newyorkfed/treasury-operations", {});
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
	result, err := c.Run(ctx, "newyorkfed/treasury-operations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/newyorkfed/treasury-operations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of most recent operations to return (default 5, max 50).  |
| `operation_type` | string |  | Treasury operation filter (default all).  |

## Details

This API returns recent summary data for Treasury Securities open market operations conducted by the Federal Reserve Bank of New York. It provides details on outright purchases and sales, including operation dates, maturity ranges, and par amounts submitted and accepted. Requests can optionally specify an operation type and a limit on the number of records returned.

### Use cases

- Track the volume of US Treasury securities purchased or sold by the Federal Reserve.
- Measure primary dealer participation by comparing total par submitted against total par accepted.
- Verify settlement dates and target maturity windows for recent Fed Treasury operations.
- Feed outright Treasury auction results into institutional liquidity and fixed-income tracking models.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/newyorkfed/treasury-operations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of most recent operations to return (default 5, max 50). |
| `operation_type` | string | No | Treasury operation filter (default all). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "items": [
    {
      "auction_status": "Results",
      "direction": "P",
      "maturity_range_end": "2027-04-15",
      "maturity_range_start": "2027-01-21",
      "operation_date": "2026-12-21",
      "operation_id": "OR 122126 1",
      "operation_type": "Outright Bill Purchase",
      "settlement_date": "2026-12-22",
      "total_par_accepted": 4199000000,
      "total_par_submitted": 41356000000
    }
  ],
  "source_url": "https://markets.newyorkfed.org/api/tsy/all/results/summary/last/5.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of operation records returned in the response. |
| `items[].operation_id` | The unique identifier assigned to the open market operation. |
| `items[].operation_date` | The date the Treasury operation occurred, formatted as YYYY-MM-DD. |
| `items[].settlement_date` | The settlement date for the operation, formatted as YYYY-MM-DD. |
| `items[].operation_type` | The descriptive category of the operation, such as Outright Bill Purchase. |
| `items[].direction` | A code representing the transaction direction, such as P for purchase. |
| `items[].maturity_range_start` | The start of the eligible maturity date range for the securities, formatted as YYYY-MM-DD. |
| `items[].maturity_range_end` | The end of the eligible maturity date range for the securities, formatted as YYYY-MM-DD. |
| `items[].total_par_accepted` | The total par value accepted by the Federal Reserve, expressed in whole US dollars. |
| `items[].total_par_submitted` | The total par value tendered by auction participants, expressed in whole US dollars. |

### Notes

- The limit parameter controls the number of recent records returned, defaulting to 5 with a maximum of 50.
- The operation_type parameter defaults to 'all' to include all categories of Treasury operations.
- For related central bank liquidity operations, see [newyorkfed/repo-operations](repo-operations.md).
- Data comes from Federal Reserve Bank of and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/newyorkfed/treasury-operations.json`](../../../catalog/models/newyorkfed/treasury-operations.json) · Store page: https://www.sandbase.ai/model/newyorkfed/treasury-operations
