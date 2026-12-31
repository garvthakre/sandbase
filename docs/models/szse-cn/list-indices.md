# Shenzhen Stock Exchange Index Directory API: pricing, parameters and code examples

`szse-cn/list-indices` · data API · Shenzhen Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shenzhen-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szse-cn%2Flist-indices#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering official Shenzhen Stock Exchange index codes and metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Flist-indices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Flist-indices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szse-cn/list-indices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szse-cn/list-indices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szse-cn/list-indices", {});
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
	result, err := c.Run(ctx, "szse-cn/list-indices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szse-cn/list-indices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Maximum indices to return from the page (1-20).  |
| `query` | string |  | Optional index code (e.g. '399001') or Chinese index name.  |

## Details

This API lists and searches official stock indices from the Shenzhen Stock Exchange, including major benchmarks and sector indices. It returns index identifiers, names, inception dates, base values, and official detail links. Requests accept optional parameters for pagination and text filtering by index code or Chinese name.

### Use cases

- Looking up the official ticker code and launch date for benchmark indices like the ChiNext or SZSE Component.
- Searching for sector-specific Shenzhen indices by entering Chinese keywords.
- Mapping index base dates and base point values to normalize historical price data.
- Populating internal master data tables with active Shenzhen Stock Exchange indices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szse-cn/list-indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum indices to return from the page (1-20). |
| `page` | number | No | 1-based page number. |
| `query` | string | No | Optional index code (e.g. '399001') or Chinese index name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "base_date": "1994-07-20",
      "base_point": 1000,
      "code": "399001",
      "launch_date": "1995-01-23",
      "name": "深证成份指数",
      "url": "https://www.szse.cn/market/trend/index.html?code=399001"
    }
  ],
  "page": 1,
  "page_count": 10,
  "query": null,
  "returned": 20,
  "source_url": "https://www.szse.cn/api/report/ShowReport/data?SHOWTYPE=JSON&CATALOGID=1812_zs&TABKEY=tab1&PAGENO=1",
  "total_records": 196
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].code` | Official ticker code for the index, such as '399001'. |
| `items[].name` | Full name of the index in simplified Chinese. |
| `items[].base_date` | Reference date used as the calculation baseline, formatted as YYYY-MM-DD. |
| `items[].base_point` | Starting value assigned to the index on its base date, usually expressed as a numeric integer. |
| `items[].launch_date` | Official release date when the index was introduced to the market, formatted as YYYY-MM-DD. |
| `items[].url` | Direct URL to the index trend and detail page on the Shenzhen Stock Exchange website. |
| `page` | Current 1-based page number of the returned results. |
| `page_count` | Total number of available pages based on the record count and page limit. |
| `returned` | Count of index records included in the current response. |
| `total_records` | Total count of matching indices available across all pages. |

### Notes

- Pagination is 1-based using the `page` parameter, and the `limit` parameter is capped at 20 items per page.
- The `query` parameter filters records by matching either the index code or Chinese index name.
- To retrieve listed equities instead of indices, use [szse-cn/list-stocks](list-stocks.md).
- Data comes from Shenzhen Stock Exchange and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szse-cn/list-indices.json`](../../../catalog/models/szse-cn/list-indices.json) · Store page: https://www.sandbase.ai/model/szse-cn/list-indices
