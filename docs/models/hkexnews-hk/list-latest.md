# HKEXnews Latest Filings API: pricing, parameters and code examples

`hkexnews-hk/list-latest` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Flist-latest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What was published on HKEX today or this week, without a stock filter.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flist-latest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Flist-latest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/list-latest"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/list-latest', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/list-latest", {});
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
	result, err := c.Run(ctx, "hkexnews-hk/list-latest", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/list-latest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `board` | string |  | sehk (Main Board, default) or gem.  |
| `limit` | number |  | Announcements per call; default 50.  |
| `cursor` | string |  | Continuation cursor (feed page and offset) from a previous call. Repeat the other inputs unchanged. Pattern: ^[0-9]{1,3}:[0-9]{1,4}$.  |
| `sort_by` | string |  | Default release_time.  |
| `language` | string |  | en (default) or zh (Traditional Chinese).  |
| `ascending` | boolean |  | Ascending order instead of the default descending.  |
| `window_days` | number |  | Feed window: latest day (default 1) or last 7 days.  |

## Details

This API returns the latest listed-company announcements published on HKEXnews over the past 1 or 7 days for the Main Board or GEM. It accepts optional configuration parameters for time window, market board, language, and sorting preference. Results include headline titles, document URLs, category codes, release timestamps, and associated stock symbols.

### Use cases

- Monitoring market-wide corporate announcements and regulatory filings published during the current trading day.
- Ingesting Hong Kong exchange disclosures into an automated risk or compliance pipeline across a rolling 7-day window.
- Triggering real-time alerts for major transactions, executive appointments, and shareholder voting results.
- Extracting direct PDF links to newly filed company documents for downstream parsing or archiving.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/list-latest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ascending` | boolean | No | Ascending order instead of the default descending. |
| `board` | string | No | sehk (Main Board, default) or gem. |
| `cursor` | string | No | Continuation cursor (feed page and offset) from a previous call. Repeat the other inputs unchanged. Pattern: ^[0-9]{1,3}:[0-9]{1,4}$. |
| `language` | string | No | en (default) or zh (Traditional Chinese). |
| `limit` | number | No | Announcements per call; default 50. |
| `sort_by` | string | No | Default release_time. |
| `window_days` | number | No | Feed window: latest day (default 1) or last 7 days. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "category": "Announcements and Notices - [Connected Transaction]",
      "document_url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/1228/2026122801585.pdf",
      "file_size": "107KB",
      "file_type": "pdf",
      "market": "SEHK",
      "multi_file": false,
      "news_id": "12467879",
      "released_at": "2026-12-28T22:59+08:00",
      "stocks": [
        {
          "name": "TIANQI LITHIUM",
          "stock_code": "09696"
        }
      ],
      "t1code": "10000",
      "t2code": "11200",
      "title": "CONNECTED TRANSACTION PROPOSED ENTERING INTO OF THE SIDE DEED WITH CONNECTED PERSONS AT THE SUBSIDIARY LEVEL"
    }
  ],
  "ascending": false,
  "board": "sehk",
  "count": 50,
  "generated_at_ms": 1798473600513,
  "language": "en",
  "next_cursor": "1:50",
  "observed_at_ms": 1798474726603,
  "offset": 0,
  "page": 1,
  "sort_by": "release_time",
  "source_url": "https://www1.hkexnews.hk/ncms/json/eds/lcisehk1relsde_1.json",
  "total_pages": 1,
  "window_days": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].news_id` | Unique string identifier for the announcement on HKEXnews. |
| `announcements[].title` | Headline title of the published announcement. |
| `announcements[].released_at` | Release timestamp formatted as an ISO 8601 string with Hong Kong time offset (+08:00). |
| `announcements[].document_url` | Full HTTPS URL to view or download the published document. |
| `announcements[].stocks[].stock_code` | Five-digit exchange ticker code with leading zeros. |
| `announcements[].category` | Text classification category indicating the type of announcement. |
| `announcements[].file_size` | Human-readable file size string with units, such as '107KB'. |
| `next_cursor` | Continuation cursor formatted as 'page:offset' for retrieving the next page of results. |

### Notes

- To paginate, provide the returned `next_cursor` value in the `cursor` field while leaving all other request parameters unchanged.
- `window_days` only supports `1` (latest day) or `7` (last 7 days), and `board` must be either `sehk` (Main Board) or `gem`.
- For targeted queries by stock code, specific date ranges, or keyword matching, use [hkexnews-hk/search-announcements](search-announcements.md).
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/list-latest.json`](../../../catalog/models/hkexnews-hk/list-latest.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/list-latest
