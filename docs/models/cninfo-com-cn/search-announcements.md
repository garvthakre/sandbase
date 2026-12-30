# Cninfo Search Announcements API: pricing, parameters and code examples

`cninfo-com-cn/search-announcements` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fsearch-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find filings mentioning a term (临床试验, 项目备案, a product or subsidiary name) across issuers, or search titles for '贵州茅台 年度报告'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fsearch-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fsearch-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/search-announcements", "query": "贵州茅台 年度报告"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/search-announcements', {'query': '贵州茅台 年度报告'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/search-announcements", {
  "query": "贵州茅台 年度报告"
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
	result, err := c.Run(ctx, "cninfo-com-cn/search-announcements", sandbase.Params{
		"query": "贵州茅台 年度报告",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/search-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |
| `date_to` | string |  | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `in_body` | boolean |  | true searches the filing body text (isfulltext=true); false searches titles.  |
| `date_from` | string |  | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Page size.  |

## Details

This API performs full-text and keyword searches across Chinese corporate announcements published on Cninfo. It accepts a search query string, an optional calendar date range, and a boolean flag to match either filing titles or body text. Results are returned in reverse chronological order with metadata, web viewing links, and direct PDF download URLs.

### Use cases

- Search for specific disclosures across all market issuers using business keywords like clinical trials or project approvals.
- Retrieve annual and semi-annual report filings for a company by querying its name alongside report types.
- Monitor regulatory and material events mentioning a specific subsidiary or product name across the market.
- Obtain direct links to filing PDF documents filtered within a specific publication date window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/search-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "贵州茅台 年度报告"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `in_body` | boolean | No | true searches the filing body text (isfulltext=true); false searches titles. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "adjunct_url": "finalpage/2026-08-15/1225475868.PDF",
      "announcement_date": "2026-08-15",
      "announcement_id": "1225475868",
      "announcement_time_ms": 1786723200000,
      "announcement_type": "01010503||010113||010303",
      "column_id": "250401||251302",
      "detail_url": "https://www.cninfo.com.cn/new/disclosure/detail?stockCode=600519&announcementId=1225475868&orgId=gssh0600519&announcementTime=2026-08-15",
      "file_size_kb": 814,
      "file_type": "PDF",
      "important": null,
      "org_id": "gssh0600519",
      "page_column": "SHZB",
      "pdf_url": "https://static.cninfo.com.cn/finalpage/2026-08-15/1225475868.PDF",
      "sec_code": "600519",
      "sec_name": "贵州茅台",
      "title": "贵州茅台：贵州茅台2026年半年度报告"
    }
  ],
  "count": 20,
  "date_from": null,
  "date_to": null,
  "has_more": true,
  "in_body": false,
  "next_page": 2,
  "observed_at_ms": 1798474750520,
  "page": 1,
  "page_size": 20,
  "query": "贵州茅台 年度报告",
  "source_url": "https://www.cninfo.com.cn/new/fulltextSearch/full?searchkey=%E8%B4%B5%E5%B7%9E%E8%8C%85%E5%8F%B0+%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A&sdate=&edate=&isfulltex...",
  "total": 110,
  "total_pages_reported": 5
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].announcement_id` | The unique identifier string for the specific corporate announcement. |
| `announcements[].sec_code` | The stock ticker symbol of the issuing security, such as 600519. |
| `announcements[].sec_name` | The registered Chinese name of the issuing company. |
| `announcements[].title` | The full title of the published announcement. |
| `announcements[].announcement_date` | The publication date formatted as YYYY-MM-DD. |
| `announcements[].pdf_url` | Direct HTTPS URL to download the original PDF filing document. |
| `announcements[].file_size_kb` | The size of the associated announcement document in kilobytes. |
| `total` | The total number of announcements matching the search query across all pages. |
| `has_more` | Boolean indicator showing whether additional pages of results are available. |
| `next_page` | The integer page number to supply in the subsequent request to continue pagination. |

### Notes

- Date filters `date_from` and `date_to` must strictly follow the `YYYY-MM-DD` format.
- Set `in_body` to `true` to search inside filing contents, or leave it `false` to restrict keyword matching to announcement titles.
- Paginate by incrementing the `page` parameter while `has_more` remains `true`.
- For standard category-based browsing of an issuer's disclosures without full-text searching, use [cninfo-com-cn/list-announcements](list-announcements.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/search-announcements.json`](../../../catalog/models/cninfo-com-cn/search-announcements.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/search-announcements
