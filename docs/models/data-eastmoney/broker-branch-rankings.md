# Eastmoney data center Broker Branch Rankings API: pricing, parameters and code examples

`data-eastmoney/broker-branch-rankings` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fbroker-branch-rankings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Most active broker seats; chain `dept_code` into broker_branch_trades.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fbroker-branch-rankings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fbroker-branch-rankings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/broker-branch-rankings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/broker-branch-rankings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/broker-branch-rankings", {});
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
	result, err := c.Run(ctx, "data-eastmoney/broker-branch-rankings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/broker-branch-rankings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `cycle` | string |  | Statistics window: 1m, 3m, 6m or 1y (datacenter STATISTICS_CYCLE 01/02/03/04).  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-500.  |

## Details

This API returns rankings of Chinese securities broker branches based on their Dragon and Tiger leaderboard activity across selectable time windows. It requires pagination parameters and an optional observation cycle, defaulting to a one-month window.

### Use cases

- Identify the most active broker branches and institutional seats participating in volatile stocks over recent trading windows.
- Compare buying volume versus selling volume for specific brokerage offices to evaluate net capital bias.
- Track the frequency of appearances by foreign or proprietary trading seats like Shenzhen Stock Connect.
- Retrieve `dept_code` identifiers to feed into detailed trade-level inquiries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/broker-branch-rankings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cycle` | string | No | Statistics window: 1m, 3m, 6m or 1y (datacenter STATISTICS_CYCLE 01/02/03/04). |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-500. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cycle": "1m",
  "observed_at_ms": 1798474669085,
  "page": 1,
  "page_size": 50,
  "pages": 23,
  "rows": [
    {
      "amount": 66371186732.17,
      "appearances": 434,
      "buy": 34892064523.3,
      "buyer_appearances": 432,
      "dept_code": "10634757",
      "dept_code_old": "80601499",
      "dept_name": "深股通专用",
      "dept_name_abbr": "深股通专用",
      "sell": 31479122208.87,
      "seller_appearances": 433
    }
  ],
  "total": 1105
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cycle` | The time window used for aggregating leaderboard statistics, such as 1m, 3m, 6m, or 1y. |
| `observed_at_ms` | Unix millisecond timestamp recording when the ranking snapshot was captured. |
| `total` | Total number of broker branch entities matching the specified ranking window. |
| `rows[].dept_code` | Unique current operational identifier code for the broker branch. |
| `rows[].dept_name` | Full Chinese registered name of the broker branch or trading seat. |
| `rows[].appearances` | Total count of times the branch appeared across all leaderboard trade listings during the window. |
| `rows[].buyer_appearances` | Number of times the branch appeared specifically as a top-five buyer on the leaderboard. |
| `rows[].amount` | Total traded turnover in Chinese Yuan (CNY) across both buy and sell transactions. |
| `rows[].buy` | Total gross purchase amount in Chinese Yuan (CNY) executed by this branch. |
| `rows[].sell` | Total gross sales amount in Chinese Yuan (CNY) executed by this branch. |

### Notes

- The `cycle` parameter accepts one of four fixed strings: '1m', '3m', '6m', or '1y'.
- Pagination is configured via 1-based `page` and `page_size`, where `page_size` must be an integer between 1 and 500.
- Results are pre-sorted in descending order by buyer appearances (`buyer_appearances`).
- The retrieved `dept_code` can be used to query specific transaction histories using [data-eastmoney/broker-branch-trades](broker-branch-trades.md).
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/broker-branch-rankings.json`](../../../catalog/models/data-eastmoney/broker-branch-rankings.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/broker-branch-rankings
