# Cninfo Issuer Announcements API: pricing, parameters and code examples

`cninfo-com-cn/list-announcements` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Flist-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve dated annual, half-year or quarterly reports and other filings of a Chinese issuer: stock_code=600519 with category=category_ndbg_szsh lists every annual report (full, summary and English versions).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Flist-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Flist-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/list-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/list-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/list-announcements", {});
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
	result, err := c.Run(ctx, "cninfo-com-cn/list-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/list-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `plate` | string |  | Board within the szse column: sz 深市, szmb 深主板, szzx 中小板, szcy 创业板, sh 沪市, shmb 沪主板, shkcp 科创板.  |
| `column` | string |  | Market backend: szse (SZ+SH+BJ A shares) or hke (Hong Kong).  |
| `org_id` | string |  | cninfo org id (gssh0600519); resolved through the suggest endpoint when omitted. Pattern: ^[0-9A-Za-z_-]{4,32}$.  |
| `date_to` | string |  | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `category` | string |  | szse category code: category_ndbg_szsh 年报, category_bndbg_szsh 半年报, category_yjdbg_szsh 一季报, category_sjdbg_szsh 三季报, category_yjygjxz_szsh 业绩预告, category_qyfpxzcs_szsh 权益分派, category_dshgg_szsh 董事会, category_gddh_szsh…  |
| `date_from` | string |  | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Page size.  |
| `search_key` | string |  | Title keyword.  |
| `stock_code` | string |  | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$.  |

## Details

This API queries and lists regulatory disclosure filings from Chinese and Hong Kong stock markets. It accepts filters including stock code, exchange column, board plate, document category, keyword, and publication date range. Each result includes metadata such as filing titles, publication dates, and direct URLs to the original PDF documents.

### Use cases

- Download annual and quarterly financial reports for a specific A-share or Hong Kong company.
- Track dividend distribution and equity change announcements across market sectors.
- Monitor daily board meeting resolutions and shareholder disclosures by keyword.
- Build an archive of corporate filings within a specified historical date window.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/list-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | szse category code: category_ndbg_szsh 年报, category_bndbg_szsh 半年报, category_yjdbg_szsh 一季报, category_sjdbg_szsh 三季报, category_yjygjxz_szsh 业绩预告, category_qyfpxzcs_szsh 权益分派, category_dshgg_szsh 董事会, category_gddh_szsh 股东会, category_rcjy_szsh 日常经营, category_gqbd_szsh 股权变动, category_zf_szsh 增发, category_fxts_szsh 风险提示, ... (see README). Pattern: ^category_[a-z]+_szsh$. |
| `column` | string | No | Market backend: szse (SZ+SH+BJ A shares) or hke (Hong Kong). |
| `date_from` | string | No | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Calendar date YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `org_id` | string | No | cninfo org id (gssh0600519); resolved through the suggest endpoint when omitted. Pattern: ^[0-9A-Za-z_-]{4,32}$. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `plate` | string | No | Board within the szse column: sz 深市, szmb 深主板, szzx 中小板, szcy 创业板, sh 沪市, shmb 沪主板, shkcp 科创板. |
| `search_key` | string | No | Title keyword. |
| `stock_code` | string | No | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "adjunct_url": "finalpage/2026-12-29/1225752812.PDF",
      "announcement_date": "2026-12-29",
      "announcement_id": "1225752812",
      "announcement_time_ms": 1798473600000,
      "announcement_type": "01010503||010113||012399||01239901",
      "column_id": "250401||251302",
      "detail_url": "https://www.cninfo.com.cn/new/disclosure/detail?stockCode=600975&announcementId=1225752812&orgId=gssh0600975&announcementTime=2026-12-29",
      "file_size_kb": 3228,
      "file_type": "PDF",
      "important": null,
      "org_id": "gssh0600975",
      "page_column": "SHZB",
      "pdf_url": "https://static.cninfo.com.cn/finalpage/2026-12-29/1225752812.PDF",
      "sec_code": "600975",
      "sec_name": "新五丰",
      "title": "湖南新五丰股份有限公司第六届董事会独立董事专门会议第八次会议决议"
    }
  ],
  "category": null,
  "category_label": null,
  "column": "szse",
  "count": 30,
  "date_from": null,
  "date_to": null,
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798474750142,
  "org_id": null,
  "page": 1,
  "page_size": 30,
  "plate": null,
  "search_key": null,
  "sec_name": "新五丰",
  "source_url": "https://www.cninfo.com.cn/new/hisAnnouncement/query",
  "stock_code": null,
  "total": 233572,
  "total_pages_reported": 7785
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].announcement_id` | Unique numeric identifier for the disclosure filing. |
| `announcements[].title` | Official title of the disclosure or report. |
| `announcements[].announcement_date` | Publication date formatted as YYYY-MM-DD. |
| `announcements[].sec_code` | Security ticker code corresponding to the issuer. |
| `announcements[].sec_name` | Chinese short name of the issuer. |
| `announcements[].pdf_url` | Direct HTTPS download link to the announcement PDF on static.cninfo.com.cn. |
| `announcements[].file_size_kb` | File size of the document measured in kilobytes. |
| `has_more` | Boolean flag indicating whether additional pages of results are available. |
| `total` | Total number of announcements matching the request criteria. |

### Notes

- Pagination is controlled using the `page` and `page_size` parameters; increment `page` as long as `has_more` is true.
- Dates passed to `date_from` and `date_to` must follow the `YYYY-MM-DD` pattern.
- The `column` parameter distinguishes between mainland A-shares (`szse`, covering Shenzhen, Shanghai, and Beijing) and Hong Kong (`hke`).
- To resolve a security code to an organization ID or find specific identifiers before querying, use [cninfo-com-cn/search-securities](search-securities.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/list-announcements.json`](../../../catalog/models/cninfo-com-cn/list-announcements.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/list-announcements
