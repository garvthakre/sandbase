# Shenzhen Stock Exchange Corporate Announcements API: pricing, parameters and code examples

`szse-cn/search-announcements` · data API · Shenzhen Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shenzhen-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=szse-cn%2Fsearch-announcements#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving official SZSE corporate filings, annual/quarterly reports, board resolutions, and material announcements for Shenzhen-listed companies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Fsearch-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=szse-cn%2Fsearch-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "szse-cn/search-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('szse-cn/search-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("szse-cn/search-announcements", {});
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
	result, err := c.Run(ctx, "szse-cn/search-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/szse-cn/search-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number.  |
| `limit` | number |  | Rows per page (1-50).  |
| `query` | string |  | Optional keyword to match in announcement titles.  |
| `end_date` | string |  | Optional end date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Optional start date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `stock_code` | string |  | Optional 6-digit SZSE stock code (e.g. '000001', '300750'). Pattern: ^[0-9]{6}$.  |

## Details

This API searches official Shenzhen Stock Exchange (SZSE) corporate disclosure filings and announcements, returning document metadata and direct PDF download links. Queries can be filtered using optional parameters including a 6-digit stock code, title keywords, date ranges, and pagination parameters. Calling the endpoint with an empty request body returns the most recently published filings across the exchange.

### Use cases

- Downloading annual, semi-annual, and quarterly financial reports for a specific Shenzhen-listed company.
- Tracking material disclosure events such as share buybacks, board resolutions, and stock price volatility alerts.
- Searching for corporate governance filings, legal opinions, and equity incentive plans using title keywords.
- Monitoring real-time daily disclosures across the entire exchange for regulatory compliance and portfolio auditing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/szse-cn/search-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Optional end date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Rows per page (1-50). |
| `page` | number | No | 1-based page number. |
| `query` | string | No | Optional keyword to match in announcement titles. |
| `start_date` | string | No | Optional start date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `stock_code` | string | No | Optional 6-digit SZSE stock code (e.g. '000001', '300750'). Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "ann_id": 1225752120,
      "attach_format": "PDF",
      "attach_size_kb": 88,
      "id": "cf3f7b05-c511-4c4a-af51-7fdd448558f7",
      "pdf_url": "https://disc.static.szse.cn/download/disc/disk03/finalpage/2026-12-29/a5f6bb73-5b82-44a2-bd68-8b936946559f.PDF",
      "publish_time": "2026-12-29 00:00:00",
      "stock_codes": [
        "002269"
      ],
      "stock_names": [
        "美邦服饰"
      ],
      "title": "美邦服饰：关于公司股价严重异常波动的公告"
    }
  ],
  "page": 1,
  "query": null,
  "returned": 20,
  "source_url": "https://www.szse.cn/api/disc/announcement/annList",
  "stock_code": null,
  "total_count": 4833319
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].ann_id` | Unique integer identifier for the announcement. |
| `items[].title` | Headline title of the corporate announcement or filing. |
| `items[].stock_codes[]` | Six-digit Shenzhen Stock Exchange security ticker code associated with the filing. |
| `items[].stock_names[]` | Listed company name or stock abbreviation in Chinese. |
| `items[].publish_time` | Publication timestamp of the announcement in YYYY-MM-DD HH:mm:ss format. |
| `items[].pdf_url` | Direct URL to download the full announcement document as a PDF. |
| `items[].attach_size_kb` | File size of the attached announcement document in kilobytes. |
| `page` | Current 1-based page number of the returned result set. |
| `total_count` | Total count of announcements matching the search filters across all pages. |

### Notes

- The `stock_code` parameter requires an exact 6-digit string such as `000001` or `300750`; available tickers can be found via [szse-cn/list-stocks](list-stocks.md).
- Filter dates `start_date` and `end_date` must match the `YYYY-MM-DD` pattern.
- Pagination is configured via `page` (starting at 1) and `limit` (accepts integers from 1 to 50, defaulting to 20).
- Data comes from Shenzhen Stock Exchange and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/szse-cn/search-announcements.json`](../../../catalog/models/szse-cn/search-announcements.json) · Store page: https://www.sandbase.ai/model/szse-cn/search-announcements
