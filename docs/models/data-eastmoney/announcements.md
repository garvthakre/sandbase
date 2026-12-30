# Eastmoney data center Announcements API: pricing, parameters and code examples

`data-eastmoney/announcements` · data API · Eastmoney data center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-data-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-eastmoney%2Fannouncements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get corporate announcements and regulatory filings for an A-share stock by security code, including notice titles, timestamps, and direct filing links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fannouncements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-eastmoney%2Fannouncements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-eastmoney/announcements", "code": "000504"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-eastmoney/announcements', {'code': '000504'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-eastmoney/announcements", {
  "code": "000504"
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
	result, err := c.Run(ctx, "data-eastmoney/announcements", sandbase.Params{
		"code": "000504",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-eastmoney/announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$.  |
| `page` | number |  | 1-based page number (datacenter pageNumber).  |
| `page_size` | number |  | Rows per page (datacenter pageSize), 1-100.  |

## Details

This API retrieves regulatory filings and corporate announcements for a specified A-share security, sorted with the newest notices first. It requires a 6-digit security code and supports page-based pagination. Each entry includes publication timestamps, category classifications, notice titles, and direct links to the full filing text.

### Use cases

- Investigating disclosures following a stock's appearance on the [data-eastmoney/leaderboard-stock](leaderboard-stock.md).
- Tracking executive appointments, resignations, and board resolution notices for a specific issuer.
- Monitoring reported government subsidies and financial grants disclosed by public firms.
- Building an automated filing feed and notification pipeline for target portfolio equities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-eastmoney/announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "000504"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | 6-digit A-share security code as Eastmoney spells it, e.g. 000504 or 600519. Pattern: ^[0-9]{6}$. |
| `page` | number | No | 1-based page number (datacenter pageNumber). |
| `page_size` | number | No | Rows per page (datacenter pageSize), 1-100. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "000504",
  "name": "南华生物",
  "observed_at_ms": 1798474671783,
  "page": 1,
  "page_size": 20,
  "rows": [
    {
      "art_code": "AN202612281833221914",
      "categories": [
        "获得补贴（资助）"
      ],
      "display_time": "2026-12-28 16:43:06:893",
      "notice_date": "2026-12-29",
      "title": "南华生物:关于获得政府补助的公告",
      "url": "https://data.eastmoney.com/notices/detail/000504/AN202612281833221914.html"
    }
  ],
  "total": 2811
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The 6-digit A-share security code. |
| `name` | The stock's company name in Simplified Chinese. |
| `observed_at_ms` | Unix millisecond timestamp indicating when the announcement response was generated. |
| `total` | Total count of announcements available across all pages for the security. |
| `rows[].art_code` | Unique alphanumeric article identifier for the filing. |
| `rows[].categories[]` | List of classification tags applied to the announcement, such as board actions or subsidies. |
| `rows[].display_time` | Exact publication timestamp formatted as YYYY-MM-DD HH:MM:SS:fff. |
| `rows[].notice_date` | Official effective filing date formatted as YYYY-MM-DD. |
| `rows[].title` | Full headline of the corporate announcement. |
| `rows[].url` | Direct URL to the web-hosted announcement detail page. |

### Notes

- The `code` parameter requires an exact 6-digit A-share security identifier matching the pattern ^[0-9]{6}$.
- Results are paginated via `page` (1-based index) and `page_size` (accepting values between 1 and 100).
- Requests for invalid or unlisted stock codes return a `not_found` error status.
- To look up valid stock codes by ticker or name prior to querying, use [data-eastmoney/search-securities](search-securities.md).
- Data comes from Eastmoney data center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-eastmoney/announcements.json`](../../../catalog/models/data-eastmoney/announcements.json) · Store page: https://www.sandbase.ai/model/data-eastmoney/announcements
