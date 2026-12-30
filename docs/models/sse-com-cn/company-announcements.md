# Shanghai Stock Exchange Company Announcements API: pricing, parameters and code examples

`sse-com-cn/company-announcements` · data API · Shanghai Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/shanghai-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sse-com-cn%2Fcompany-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Regulatory filings and notices of one company; the pdf_url points at the document.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fcompany-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sse-com-cn%2Fcompany-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sse-com-cn/company-announcements", "security_code": "600000"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sse-com-cn/company-announcements', {'security_code': '600000'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sse-com-cn/company-announcements", {
  "security_code": "600000"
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
	result, err := c.Run(ctx, "sse-com-cn/company-announcements", sandbase.Params{
		"security_code": "600000",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sse-com-cn/company-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `keyword` | string |  | Title contains this text (the site's TITLE filter).  |
| `end_date` | string |  | yyyy-MM-dd inclusive.  |
| `page_size` | number |  | Page size.  |
| `start_date` | string |  | yyyy-MM-dd inclusive.  |
| `bulletin_type` | string |  | Announcement type code as the site's filter uses it (BULLETIN_TYPE); leave empty for all types.  |
| `security_code` | string | yes | 6-digit security code, e.g. 600000.  |

## Details

This API returns regulatory disclosures and official company announcements filed by a Shanghai Stock Exchange listed security, sorted newest first. It requires a 6-digit security code and supports optional filtering by date range, keyword, and announcement type code. Responses include filing titles, publication dates, filing categories, and direct links to the source PDF documents.

### Use cases

- Downloading official disclosure PDFs for audit, legal, or compliance reviews.
- Monitoring board meeting resolutions, executive appointments, and shareholder notices for a specific company.
- Searching past company filings by keyword within a specific date window.
- Ingesting newly published regulatory announcements into automated document processing pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sse-com-cn/company-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"security_code": "600000"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bulletin_type` | string | No | Announcement type code as the site's filter uses it (BULLETIN_TYPE); leave empty for all types. |
| `end_date` | string | No | yyyy-MM-dd inclusive. |
| `keyword` | string | No | Title contains this text (the site's TITLE filter). |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `security_code` | string | Yes | 6-digit security code, e.g. 600000. |
| `start_date` | string | No | yyyy-MM-dd inclusive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "date": "2026-12-25",
      "file_type": 0,
      "id": "6760242020204506",
      "path": "/disclosure/listedinfo/announcement/c/new/2026-12-25/600000_20261225_R8N1.pdf",
      "pdf_url": "https://static.sse.com.cn/disclosure/listedinfo/announcement/c/new/2026-12-25/600000_20261225_R8N1.pdf",
      "security_code": "600000",
      "security_name": "浦发银行",
      "title": "上海浦东发展银行股份有限公司董事会2026年第十三次会议决议公告",
      "type": "董事会和监事会",
      "year": "2026"
    }
  ],
  "count": 12,
  "filters": {
    "bulletin_type": null,
    "end_date": null,
    "keyword": null,
    "start_date": null
  },
  "next_page": 2,
  "observed_at_ms": 1798474814739,
  "page": 1,
  "page_count": 177,
  "page_size": 10,
  "page_url": "https://www.sse.com.cn/disclosure/listedinfo/announcement/",
  "security_code": "600000",
  "source_url": "https://query.sse.com.cn/security/stock/queryCompanyBulletinNew.do?START_DATE=&END_DATE=&SECURITY_CODE=600000&TITLE=&BULLETIN_TYPE=&isPagination=true&pageHel...",
  "total": 1768
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].title` | Title of the regulatory announcement in Chinese. |
| `announcements[].date` | Filing release date in yyyy-MM-dd format. |
| `announcements[].pdf_url` | Direct URL to download the announcement as a PDF file. |
| `announcements[].type` | Category or classification label of the announcement. |
| `announcements[].security_code` | Six-digit stock identifier for the filing company, such as 600000. |
| `page` | Current page number in the paginated result set. |
| `next_page` | Next page number to request, or null if on the final page. |
| `total` | Total number of announcements matching the request criteria. |

### Notes

- Queries require a 6-digit `security_code`; a code with no announcements returns a not_found error, while filter criteria that yield no results return an empty list.
- Date filters `start_date` and `end_date` must use the `yyyy-MM-dd` format and operate inclusively.
- Results support pagination up to 50 items per page using `page` and `page_size`, navigated via `next_page`.
- To obtain valid 6-digit codes or entity backgrounds before querying filings, use [sse-com-cn/listed-stocks](listed-stocks.md) or [sse-com-cn/company-profile](company-profile.md).
- Data comes from Shanghai Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sse-com-cn/company-announcements.json`](../../../catalog/models/sse-com-cn/company-announcements.json) · Store page: https://www.sandbase.ai/model/sse-com-cn/company-announcements
