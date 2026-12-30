# Financial Supervisory Service of Korea List Press Releases API: pricing, parameters and code examples

`fss-or-kr/list-press-releases` · data API · Financial Supervisory Service of Korea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/financial-supervisory-service-of-korea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fss-or-kr%2Flist-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring Korean FSS regulatory announcements, supervisory actions, financial market statistics, and policy press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Flist-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Flist-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fss-or-kr/list-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fss-or-kr/list-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fss-or-kr/list-press-releases", {});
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
	result, err := c.Run(ctx, "fss-or-kr/list-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fss-or-kr/list-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1, 10 items per page).  |
| `board` | string |  | Board to query: press_releases (보도자료, default) or press_explanations (보도설명자료).  |
| `query` | string |  | Optional keyword search query in Korean or English (passed to FSS searchWrd).  |

## Details

This API lists and searches press releases and explanatory statements published by the Financial Supervisory Service of Korea (FSS). It accepts optional board selectors, search keywords, and page numbers, returning posts sorted newest first. Each record includes the post ID, title, publishing department, publication date, view count, and web link.

### Use cases

- Tracking new regulatory actions and policy changes issued by the South Korean financial regulator.
- Alerting compliance officers to new supervisory findings and inspections across banking and insurance sectors.
- Searching regulatory announcements related to specific topics such as digital finance, cryptocurrency, or accounting standards.
- Archiving Korean financial policy notices and press explanations for financial market research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fss-or-kr/list-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | Board to query: press_releases (보도자료, default) or press_explanations (보도설명자료). |
| `page` | number | No | 1-based page number (default 1, 10 items per page). |
| `query` | string | No | Optional keyword search query in Korean or English (passed to FSS searchWrd). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "press_releases",
  "item_count": 10,
  "items": [
    {
      "department": "디지털금융총괄국/가상자산감독국",
      "ntt_id": "250680",
      "published_date": "2026-12-28",
      "title": "다가오는 양자시대, 질서 있는 양자내성암호(PQC) 전환을 통해 새로운 보안체계를 수립하겠습니다.",
      "url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1",
      "views": 1615
    }
  ],
  "page": 1,
  "source_url": "https://www.fss.or.kr/fss/bbs/B0000188/list.do?menuNo=200218&pageIndex=1",
  "total": 21157
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | The bulletin board queried, such as press_releases or press_explanations. |
| `total` | Total count of records available for the current board and query criteria. |
| `page` | The current 1-based page number. |
| `item_count` | Number of items returned in the current page array, typically up to 10. |
| `items[].ntt_id` | Unique post identifier string assigned by the FSS portal. |
| `items[].title` | Title of the press release or statement, in Korean. |
| `items[].department` | FSS bureau or department responsible for issuing the release. |
| `items[].published_date` | Publication date in YYYY-MM-DD format. |
| `items[].views` | Number of times the post has been viewed on the FSS portal. |
| `items[].url` | Direct URL to view the post on the official FSS website. |

### Notes

- Pagination is 1-based and returns 10 items per page.
- The board parameter defaults to press_releases (보도자료) but can be set to press_explanations (보도설명자료).
- The query parameter accepts keyword searches in either Korean or English.
- To view full article bodies or attachments by post ID, use [fss-or-kr/get-post](get-post.md), or consult [fss-or-kr/list-english-press-releases](list-english-press-releases.md) for English releases.
- Data comes from Financial Supervisory Service of Korea and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fss-or-kr/list-press-releases.json`](../../../catalog/models/fss-or-kr/list-press-releases.json) · Store page: https://www.sandbase.ai/model/fss-or-kr/list-press-releases
