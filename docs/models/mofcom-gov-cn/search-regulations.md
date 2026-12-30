# MOFCOM laws and regulations Search Regulations API: pricing, parameters and code examples

`mofcom-gov-cn/search-regulations` · data API · MOFCOM laws and regulations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mofcom-laws-and-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mofcom-gov-cn%2Fsearch-regulations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery of MOFCOM orders, rules and normative documents by keyword; feed the returned url into get_regulation for the full text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Fsearch-regulations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Fsearch-regulations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mofcom-gov-cn/search-regulations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mofcom-gov-cn/search-regulations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mofcom-gov-cn/search-regulations", {});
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
	result, err := c.Run(ctx, "mofcom-gov-cn/search-regulations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mofcom-gov-cn/search-regulations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (10 rows per page). Use next_page from the previous result.  |
| `tags` | array |  | Facet tag ids from a previous page's facets[].options[].tag_id, e.g. xljb_部门规章 (效力级别), ywfl_国内贸易 (主题分类), fwdw_条法司 (发布机构), fbsj_2019 (公开年份), gwxs_部令 (公文形式), sxzt_现行有效 (时效状态).  |
| `query` | string |  | Keyword (Chinese), matched against the title or the full text depending on search_in. Empty or omitted lists every document of the selected source type.  |
| `source` | string |  | Source type as the site names it: all (default), swfg 商务法规 laws and regulations, wg 文告 gazette (legacy /article/*.shtml URLs that get_regulation cannot read), blgg 部令公告 ministerial orders and announcements.  |
| `search_in` | string |  | title: match the document title (default). content: full-text match; the source caps content results at 100 and returns a snippet per row.  |

## Details

This endpoint searches the Chinese Ministry of Commerce (MOFCOM) laws and regulations database. It accepts an optional Chinese search query, target search field, source category, and facet tag filters. Responses return paginated metadata for matching regulations alongside aggregated facet counts.

### Use cases

- Locate trade and commerce regulatory announcements by title keywords.
- Perform full-text searches across MOFCOM normative documents and ministerial orders.
- Filter ministerial announcements by issuing department, topic, or effectiveness status.
- Retrieve regulation URLs to supply to downstream extraction endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mofcom-gov-cn/search-regulations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (10 rows per page). Use next_page from the previous result. |
| `query` | string | No | Keyword (Chinese), matched against the title or the full text depending on search_in. Empty or omitted lists every document of the selected source type. |
| `search_in` | string | No | title: match the document title (default). content: full-text match; the source caps content results at 100 and returns a snippet per row. |
| `source` | string | No | Source type as the site names it: all (default), swfg 商务法规 laws and regulations, wg 文告 gazette (legacy /article/*.shtml URLs that get_regulation cannot read), blgg 部令公告 ministerial orders and announcements. |
| `tags` | array<string> | No | Facet tag ids from a previous page's facets[].options[].tag_id, e.g. xljb_部门规章 (效力级别), ywfl_国内贸易 (主题分类), fwdw_条法司 (发布机构), fbsj_2019 (公开年份), gwxs_部令 (公文形式), sxzt_现行有效 (时效状态). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "CN",
  "facets": [
    {
      "name": "效力级别",
      "options": [
        {
          "count": 170,
          "tag_id": "xljb_部门规章",
          "value": "部门规章"
        }
      ],
      "tag": "xljb"
    }
  ],
  "language": "zh",
  "next_page": 2,
  "observed_at_ms": 1798473792010,
  "page": 1,
  "page_count": 240,
  "page_size": 10,
  "query": "",
  "records": [
    {
      "document_number": null,
      "info_id": "20261203652801",
      "publish_date": "2026-12-19",
      "readable": true,
      "snippet": null,
      "title": "商务部公告2026年第69号 公布对原产于美国、韩国和欧盟的进口三元乙丙橡胶所适用反倾销措施的期终复审裁定",
      "url": "https://www.mofcom.gov.cn/zcfb/blgg/art/2026/art_1a834049fb204fc385d4cf7ba855adc5.html",
      "year": "2026"
    }
  ],
  "search_in": "title",
  "source": "all",
  "tags": [],
  "total": 2398
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of matching regulatory records across all pages. |
| `next_page` | The integer page number for the subsequent page of results, or null if on the last page. |
| `facets[].name` | The descriptive Chinese label of the facet category, such as validity level or issuing authority. |
| `facets[].options[].tag_id` | The unique tag identifier string to pass into the tags request array for filtering. |
| `records[].info_id` | The unique MOFCOM database identifier string for the regulation. |
| `records[].title` | The full official title of the regulation or public announcement. |
| `records[].publish_date` | The publication date of the document in YYYY-MM-DD format. |
| `records[].url` | The direct web URL to the document hosted on mofcom.gov.cn. |
| `records[].readable` | A boolean indicating whether the target document URL format can be parsed for full text extraction. |

### Notes

- Results return 10 records per page; pass the next_page value into page to step through subsequent records.
- Full-text search using search_in='content' is limited to a maximum of 100 matching hits by the underlying source.
- Use the returned records[].url with [mofcom-gov-cn/get-regulation](get-regulation.md) to retrieve complete regulation text.
- Data comes from MOFCOM laws and regulations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mofcom-gov-cn/search-regulations.json`](../../../catalog/models/mofcom-gov-cn/search-regulations.json) · Store page: https://www.sandbase.ai/model/mofcom-gov-cn/search-regulations
