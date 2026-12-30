# Aistockmap List Mops Announcements API: pricing, parameters and code examples

`aistockmap/list-mops-announcements` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Flist-mops-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for Taiwan corporate disclosures.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-mops-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-mops-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/list-mops-announcements", "code": "2330", "limit": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/list-mops-announcements', {'code': '2330', 'limit': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/list-mops-announcements", {
  "code": "2330",
  "limit": 10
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
	result, err := c.Run(ctx, "aistockmap/list-mops-announcements", sandbase.Params{
		"code": "2330",
		"limit": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/list-mops-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string |  | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$.  |
| `limit` | number |  | Limit.  |
| `cursor` | string |  | next_cursor from a previous page (an offset).  |
| `end_date` | string |  | Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `start_date` | string |  | Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API retrieves official material-information announcements from Taiwan's Market Observation Post System (MOPS), sorted with newest items first. It accepts an optional company stock code and date range filters, returning paginated disclosure records. Use it to track regulatory filings, earnings call notices, and corporate actions for Taiwanese listed entities.

### Use cases

- Monitor real-time regulatory disclosures and material events for specific Taiwanese equities.
- Track corporate earnings call dates, locations, and agenda details for investor relations workflows.
- Audit debt issuances and security disposition filings across defined historical date windows.
- Collect company announcements alongside press coverage retrieved via [aistockmap/get-company-news](get-company-news.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/list-mops-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "2330", "limit": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$. |
| `cursor` | string | No | next_cursor from a previous page (an offset). |
| `end_date` | string | No | Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `limit` | number | No | Limit. |
| `start_date` | string | No | Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "code": "2330",
      "content": "符合條款第四條第XX款：12\n事實發生日：116/01/14\n1.召開法人說明會之日期：116/01/14\n2.召開法人說明會之時間：14 時 00 分 \n3.召開法人說明會之地點：台北文華東方酒店B2 文華廳 (台北市松山區敦化北路158號)\n4.法人說明會擇要訊息：(1)公布本公司2026年第4季財務報告及2...",
      "created_at": "2026-12-24 12:06:13",
      "event_date": "20270114",
      "id": "113258",
      "name": "台積電",
      "pub_date": "20261224",
      "pub_time": "15:52:50",
      "source": "公開資訊觀測站",
      "speaker": "黃仁昭",
      "subject": "公告本公司115年第四季法人說明會將於116年1月14日召開"
    }
  ],
  "code": "2330",
  "count": 10,
  "end_date": null,
  "has_more": true,
  "limit": 10,
  "next_cursor": "10",
  "observed_at_ms": 1798477711413,
  "offset": 0,
  "start_date": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].code` | The stock ticker or identifier of the company publishing the announcement. |
| `announcements[].name` | The corporate name of the company in Traditional Chinese. |
| `announcements[].subject` | The official headline or title of the material information disclosure. |
| `announcements[].content` | The full text body of the disclosure, typically formatted as numbered clauses. |
| `announcements[].event_date` | The date when the underlying corporate event occurred or is scheduled to occur, in YYYYMMDD format. |
| `announcements[].pub_date` | The date the announcement was published to MOPS, formatted as YYYYMMDD. |
| `announcements[].pub_time` | The publication time on MOPS, formatted as HH:MM:SS. |
| `has_more` | Boolean flag indicating whether additional records remain beyond the current response window. |
| `next_cursor` | The pagination offset string to supply in the cursor parameter of the next request. |

### Notes

- Filter dates using start_date and end_date in YYYY-MM-DD format.
- Stock codes accept Taiwan formats (e.g., 2330), US tickers, and international extensions, and are normalized to uppercase.
- Pagination is offset-based; pass next_cursor into the cursor parameter to retrieve subsequent pages.
- To look up company identifiers prior to querying announcements, use [aistockmap/search-companies](search-companies.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/list-mops-announcements.json`](../../../catalog/models/aistockmap/list-mops-announcements.json) · Store page: https://www.sandbase.ai/model/aistockmap/list-mops-announcements
