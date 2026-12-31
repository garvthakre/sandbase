# BSE India Corporate Announcements API: pricing, parameters and code examples

`bseindia/list-announcements` · data API · BSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bseindia%2Flist-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Filings for one company over a period, or everything filed on a given day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bseindia%2Flist-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bseindia/list-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bseindia/list-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bseindia/list-announcements", {});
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
	result, err := c.Run(ctx, "bseindia/list-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bseindia/list-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of 50 rows.  |
| `segment` | string |  | BSE segment: C equity, EQFO equity derivatives, D debt, M mutual funds, UNLMF unlisted MF.  |
| `to_date` | string |  | End of the window, YYYY-MM-DD, inclusive. Defaults to from_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `category` | string |  | BSE announcement category name exactly as BSE prints it, e.g. 'Result', 'Board Meeting', 'Company change', 'AGM/EGM', 'Corp. Action', 'New Listing', 'Insider Trading / SAST'. Omit for all.  |
| `from_date` | string |  | Start of the window, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `scripcode` | string |  | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$.  |

## Details

Returns corporate announcements and exchange filings disseminated by BSE, ordered from newest to oldest. Requests can be filtered by 6-digit scrip code, announcement category, segment, and date range. Results are paginated at 50 records per page and include metadata, text summaries, and direct links to filing PDF attachments.

### Use cases

- Tracking material disclosures and board decisions for a specific company over a custom date range.
- Downloading official PDF filings for regulatory compliance and audit record-keeping.
- Monitoring market-wide insider trading notifications and trading window closures disseminated on a given day.
- Ingesting real-time corporate action notices and earnings updates across BSE-listed equities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bseindia/list-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | BSE announcement category name exactly as BSE prints it, e.g. 'Result', 'Board Meeting', 'Company change', 'AGM/EGM', 'Corp. Action', 'New Listing', 'Insider Trading / SAST'. Omit for all. |
| `from_date` | string | No | Start of the window, YYYY-MM-DD. Defaults to today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page` | number | No | 1-based page of 50 rows. |
| `scripcode` | string | No | 6-digit BSE scrip code, e.g. 500325 (Reliance Industries). Get it from search_securities. Pattern: ^[0-9]{6}$. |
| `segment` | string | No | BSE segment: C equity, EQFO equity derivatives, D debt, M mutual funds, UNLMF unlisted MF. |
| `to_date` | string | No | End of the window, YYYY-MM-DD, inclusive. Defaults to from_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "announcement_type": "A",
      "attachment_bytes": 546084,
      "attachment_url": "https://www.bseindia.com/xml-data/corpfiling/AttachLive/c75e689d-87cf-4c54-8543-5a9cd0642281.pdf",
      "category": "Company Update",
      "company": "HFCL Ltd",
      "disseminated_at": "2026-12-28T21:45:31.21",
      "headline": "In compliance with Regulation 29(2) of SEBI (Substantial Acquisition of Shares and Takeovers) Regulations, 2011 ('SAST Regulations'), as amended, please find...",
      "news_id": "3806ba3d-00c4-43c5-8895-c22f875670f5",
      "scripcode": "500183",
      "security_url": "https://www.bseindia.com/stock-share-price/hfcl-ltd/hfcl/500183/",
      "subcategory": "General",
      "subject": "HFCL Ltd - 500183 - Disclosures Under Regulation 29(2) Of SEBI (Substantial Acquisition Of Shares And Takeovers) Regulations, 2011",
      "submitted_at": "2026-12-28T21:45:31"
    }
  ],
  "category": null,
  "count": 50,
  "from_date": "2026-12-28",
  "next_page": 2,
  "observed_at_ms": 1798474664019,
  "page": 1,
  "page_size": 50,
  "scripcode": null,
  "segment": "C",
  "to_date": "2026-12-28",
  "total": 1626
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].news_id` | Unique UUID string identifying the specific corporate announcement. |
| `announcements[].scripcode` | Six-digit BSE security identification code for the issuing company. |
| `announcements[].category` | Filing category assigned by BSE, such as 'Company Update' or 'Insider Trading / SAST'. |
| `announcements[].headline` | Text excerpt or initial summary sentence of the filing content. |
| `announcements[].attachment_url` | Direct HTTPS URL to download the original PDF attachment submitted by the company. |
| `announcements[].attachment_bytes` | File size of the attached PDF document in bytes. |
| `announcements[].disseminated_at` | ISO 8601 timestamp with millisecond precision indicating when BSE published the filing. |
| `total` | Total count of announcements matching the query filters across all pages. |
| `next_page` | Integer of the subsequent 1-based page number, or null when on the final page. |

### Notes

- Dates must be provided in YYYY-MM-DD format; if omitted, `from_date` defaults to today and `to_date` defaults to `from_date`.
- When querying without a `scripcode` or `category` filter, restrict requests to a single day at a time to prevent truncation or empty responses.
- Valid 6-digit scrip codes can be discovered using the [bseindia/search-securities](search-securities.md) API.
- Results are paginated with a fixed `page_size` of 50 records; pass incrementing integers into `page` to retrieve additional rows.
- Data comes from BSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bseindia/list-announcements.json`](../../../catalog/models/bseindia/list-announcements.json) · Store page: https://www.sandbase.ai/model/bseindia/list-announcements
