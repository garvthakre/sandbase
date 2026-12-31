# Taiwan Stock Exchange ETF Directory API: pricing, parameters and code examples

`twse-com-tw/list-etfs` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Flist-etfs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate ETF codes, or find which index an ETF tracks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Flist-etfs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Flist-etfs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/list-etfs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/list-etfs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/list-etfs", {});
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
	result, err := c.Run(ctx, "twse-com-tw/list-etfs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/list-etfs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return.  |
| `offset` | number |  | Rows to skip, for paging through the list.  |

## Details

This API returns the full directory of Exchange-Traded Funds (ETFs) listed on the Taiwan Stock Exchange (TWSE). Each entry includes the ticker code, fund name, issuer, listing date, and benchmark index tracked. Requests accept optional pagination parameters, though the complete directory can typically be fetched in a single call.

### Use cases

- Populating a reference master list of Taiwan-listed ETF tickers and security names.
- Mapping an ETF ticker to its underlying benchmark index to classify fund strategies.
- Tracking newly listed ETFs on the TWSE by screening listing dates.
- Grouping and auditing fund offerings across different domestic asset management issuers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/list-etfs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return. |
| `offset` | number | No | Rows to skip, for paging through the list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 253,
  "etfs": [
    {
      "code": "0050",
      "issuer": "元大證券投資信託股份有限公司",
      "listing_date": "2003-06-30",
      "name": "元大台灣50",
      "tracked_index": "富時臺灣證券交易所臺灣50指數"
    }
  ],
  "exchange": "TWSE",
  "next_offset": null,
  "observed_at_ms": 1798474891608,
  "offset": 0,
  "source_url": "https://www.twse.com.tw/rwd/zh/ETF/list?response=json",
  "total_count": 253
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of ETF records included in the current response. |
| `total_count` | The total number of ETFs currently listed on the exchange. |
| `exchange` | The market identifier for the listed securities, returning 'TWSE'. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the dataset was captured. |
| `etfs[].code` | The exchange ticker symbol for the ETF, such as '0050'. |
| `etfs[].name` | The standard local name of the ETF in Traditional Chinese. |
| `etfs[].issuer` | The legal name of the fund management company that issued the ETF. |
| `etfs[].listing_date` | The official listing date on the TWSE, formatted as YYYY-MM-DD. |
| `etfs[].tracked_index` | The official name of the underlying benchmark index tracked by the fund. |

### Notes

- Pagination is supported through `limit` and `offset` request parameters; `next_offset` will be `null` when all available records have been returned.
- ETF names, issuer corporate names, and tracked index titles are returned in Traditional Chinese as reported by the exchange.
- For daily trading performance and net asset values of these funds, use [twse-com-tw/etf-daily-summary](etf-daily-summary.md).
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/list-etfs.json`](../../../catalog/models/twse-com-tw/list-etfs.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/list-etfs
