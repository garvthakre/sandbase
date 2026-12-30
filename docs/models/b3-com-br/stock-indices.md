# B3 listed companies and indices Stock Indices API: pricing, parameters and code examples

`b3-com-br/stock-indices` · data API · B3 listed companies and indices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/b3-listed-companies-and-indices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=b3-com-br%2Fstock-indices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List B3 indices that Brazilian stocks belong to during the current window. Filter by ticker or company keyword with page and page_size parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fstock-indices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=b3-com-br%2Fstock-indices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "b3-com-br/stock-indices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('b3-com-br/stock-indices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("b3-com-br/stock-indices", {});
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
	result, err := c.Run(ctx, "b3-com-br/stock-indices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/b3-com-br/stock-indices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `keyword` | string |  | Ticker or company-name prefix, e.g. `PETR`. Omit for the full table.  |
| `page_size` | number |  | Rows per page; B3 returns an empty page above 120.  |

## Details

This API returns the list of B3 indices that specific Brazilian stocks and depositary receipts belong to during the current validity window. It accepts optional filter parameters including a ticker or company prefix keyword, a 1-based page number, and page size.

### Use cases

- Verify which official B3 benchmark indices include a specific stock ticker.
- Map all member stocks and their corresponding index memberships across the Brazilian exchange.
- Filter companies by name or ticker prefix to check eligibility for thematic or sector indices.
- Track the effective validity period and portfolio composition window for Brazilian market indices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/b3-com-br/stock-indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Ticker or company-name prefix, e.g. `PETR`. Omit for the full table. |
| `page` | number | No | 1-based page number. |
| `page_size` | number | No | Rows per page; B3 returns an empty page above 120. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "BR",
  "keyword": null,
  "next_page": 2,
  "observed_at_ms": 1798474770144,
  "page": 1,
  "page_size": 20,
  "source": "b3.com.br",
  "stocks": [
    {
      "code": "MMMC34",
      "company": "3M",
      "indices": [
        "BDRX"
      ],
      "type": "DRN"
    }
  ],
  "total_pages": 23,
  "total_records": 458,
  "updated_on": "2026-12-28",
  "url": "https://sistemaswebb3-listados.b3.com.br/indexPage/stocks?language=pt-br",
  "valid_from_month": 9,
  "valid_to_month": 12,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `stocks[].code` | The B3 trading ticker symbol for the security. |
| `stocks[].company` | The name of the issuing company. |
| `stocks[].indices[]` | A code identifying a B3 index that includes this security, such as BDRX or IBRA. |
| `stocks[].type` | The share class or instrument specification, such as DRN or ON NM. |
| `valid_from_month` | The starting month number (1 to 12) for the current index portfolio theoretical validity window. |
| `valid_to_month` | The ending month number (1 to 12) for the current index portfolio theoretical validity window. |
| `year` | The four-digit calendar year of the index validity period. |
| `total_records` | The total count of stock records matching the query criteria. |
| `next_page` | The 1-based page index for the next page of results, or null if on the last page. |

### Notes

- Pagination is 1-based via `page`, and setting `page_size` above 120 causes the upstream source to return an empty page.
- Omitting the `keyword` parameter returns the complete list of index-linked securities.
- Index theoretical portfolios operate on four-month validity cycles reflected in `valid_from_month`, `valid_to_month`, and `year`.
- To view stock weights and full compositions for a single benchmark instead, see [b3-com-br/index-portfolio](index-portfolio.md).
- Data comes from B3 listed companies and indices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/b3-com-br/stock-indices.json`](../../../catalog/models/b3-com-br/stock-indices.json) · Store page: https://www.sandbase.ai/model/b3-com-br/stock-indices
