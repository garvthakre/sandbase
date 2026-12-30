# HKEXnews Search Announcements API: pricing, parameters and code examples

`hkexnews-hk/search-announcements` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Fsearch-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Announcements, prospectuses, circulars, results or any disclosure for a specific stock or headline category within a date range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fsearch-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fsearch-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/search-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/search-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/search-announcements", {});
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
	result, err := c.Run(ctx, "hkexnews-hk/search-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/search-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `title` | string |  | Keyword the announcement title must contain (e.g. prospectus).  |
| `cursor` | string |  | Continuation cursor from a previous call (next_cursor). Repeat the other inputs unchanged. Pattern: ^[0-9]{1,4}$.  |
| `t1code` | string |  | Headline category tier-one code (30000 Listing Documents, 10000 Announcements and Notices, 40000 Financial Statements/ESG Information, 50000 Next Day Disclosure Returns, 20000 Circulars). Pattern: ^[0-9]{1,6}$.  |
| `t2code` | string |  | Headline category tier-two code (e.g. 30700 Offer for Subscription under 30000). Pattern: ^[0-9]{1,6}$.  |
| `sort_by` | string |  | Sort field; default date.  |
| `t2gcode` | string |  | Headline category tier-two group code, when the site groups tier-two entries. Pattern: ^[0-9]{1,6}$.  |
| `to_date` | string |  | End date (inclusive), YYYY-MM-DD. Default: today in Hong Kong. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `language` | string |  | Language of titles and category labels: en (default) or zh (Traditional Chinese).  |
| `stock_id` | number |  | HKEXnews stock_id from lookup_stock. Mutually exclusive with stock_code.  |
| `ascending` | boolean |  | Sort ascending instead of the default descending.  |
| `from_date` | string |  | Start date (inclusive), YYYY-MM-DD. Default: 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `stock_code` | string |  | SEHK stock code (700 or 00700); resolved to a stock_id through the code lookup. Mutually exclusive with stock_id. Pattern: ^[0-9]{1,5}$.  |

## Details

This API searches HKEXnews announcement titles for companies listed on the SEHK Main Board and GEM. It accepts filters for stock identifier, date ranges, title keywords, and headline category tiers, returning up to 100 disclosure records per call with associated document URLs. All parameters are optional, with default queries covering all listed stocks over the past 30 days.

### Use cases

- Monitor major or connected transaction announcements for a specific company using its stock code.
- Retrieve annual reports and financial statements published across the exchange within a defined date range.
- Track shareholder meeting poll results and board composition changes across listed issuers.
- Search for new listing prospectuses using headline category codes or title keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/search-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ascending` | boolean | No | Sort ascending instead of the default descending. |
| `cursor` | string | No | Continuation cursor from a previous call (next_cursor). Repeat the other inputs unchanged. Pattern: ^[0-9]{1,4}$. |
| `from_date` | string | No | Start date (inclusive), YYYY-MM-DD. Default: 30 days before to_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of titles and category labels: en (default) or zh (Traditional Chinese). |
| `sort_by` | string | No | Sort field; default date. |
| `stock_code` | string | No | SEHK stock code (700 or 00700); resolved to a stock_id through the code lookup. Mutually exclusive with stock_id. Pattern: ^[0-9]{1,5}$. |
| `stock_id` | number | No | HKEXnews stock_id from lookup_stock. Mutually exclusive with stock_code. |
| `t1code` | string | No | Headline category tier-one code (30000 Listing Documents, 10000 Announcements and Notices, 40000 Financial Statements/ESG Information, 50000 Next Day Disclosure Returns, 20000 Circulars). Pattern: ^[0-9]{1,6}$. |
| `t2code` | string | No | Headline category tier-two code (e.g. 30700 Offer for Subscription under 30000). Pattern: ^[0-9]{1,6}$. |
| `t2gcode` | string | No | Headline category tier-two group code, when the site groups tier-two entries. Pattern: ^[0-9]{1,6}$. |
| `title` | string | No | Keyword the announcement title must contain (e.g. prospectus). |
| `to_date` | string | No | End date (inclusive), YYYY-MM-DD. Default: today in Hong Kong. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "category": "Announcements and Notices - [Connected Transaction]",
      "document_url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1228/2026122801585.pdf",
      "documents_on_display_url": null,
      "file_size": "107KB",
      "file_type": "PDF",
      "news_id": "12467879",
      "released_at": "2026-12-28T22:59+08:00",
      "stocks": [
        {
          "name": "TIANQI LITHIUM",
          "stock_code": "09696"
        }
      ],
      "title": "CONNECTED TRANSACTION PROPOSED ENTERING INTO OF THE SIDE DEED WITH CONNECTED PERSONS AT THE SUBSIDIARY LEVEL"
    }
  ],
  "count": 100,
  "from_date": "2026-11-29",
  "has_more": true,
  "language": "en",
  "market": "SEHK",
  "next_cursor": "100",
  "observed_at_ms": 1798474732590,
  "offset": 0,
  "record_count": 17335,
  "source_url": "https://www1.hkexnews.hk/search/titleSearchServlet.do?sortDir=0&sortByOptions=DateTime&category=0&market=SEHK&stockId=-1&documentType=-1&fromDate=20261129&to...",
  "stock_code": null,
  "stock_id": null,
  "title": null,
  "to_date": "2026-12-29"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].news_id` | Unique numeric identifier string assigned to the announcement by HKEXnews. |
| `announcements[].released_at` | Publication timestamp in ISO 8601 format with a fixed Hong Kong time offset (+08:00). |
| `announcements[].title` | Headline title of the disclosure as filed by the issuer. |
| `announcements[].category` | Headline category label describing the filing classification. |
| `announcements[].document_url` | Direct HTTPS URL to the uploaded filing document, typically a PDF file. |
| `announcements[].stocks[].stock_code` | Five-digit zero-padded SEHK stock code associated with the filing. |
| `count` | Number of announcement records returned in the current response page. |
| `has_more` | Boolean flag indicating whether more matching records can be retrieved. |
| `next_cursor` | Numeric offset string to supply in the cursor parameter of the next request to fetch subsequent results. |

### Notes

- Use either stock_code or stock_id; you can retrieve valid stock IDs using [hkexnews-hk/lookup-stock](lookup-stock.md).
- Pagination is handled via next_cursor, but the underlying exchange search interface caps total accessible results at 1,000 records per search.
- Dates must be provided in YYYY-MM-DD format, defaulting to the last 30 days ending today in Hong Kong time.
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/search-announcements.json`](../../../catalog/models/hkexnews-hk/search-announcements.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/search-announcements
