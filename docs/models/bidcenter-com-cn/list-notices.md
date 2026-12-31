# 采招网 bidcenter.com.cn Recent Notices API: pricing, parameters and code examples

`bidcenter-com-cn/list-notices` · data API · 采招网 bidcenter.com.cn · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bidcenter-com-cn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bidcenter-com-cn%2Flist-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to enumerate recent notices of one category (optionally one province) without a keyword, or to go beyond the 800-result search cap.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Flist-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Flist-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bidcenter-com-cn/list-notices", "category": "1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bidcenter-com-cn/list-notices', {'category': '1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bidcenter-com-cn/list-notices", {
  "category": "1"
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
	result, err := c.Run(ctx, "bidcenter-com-cn/list-notices", sandbase.Params{
		"category": "1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bidcenter-com-cn/list-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `category` | string | yes | Notice category (news_type): 1 招标公告, 2 招标预告, 3 拟在建, 4 中标结果, 5 企业采购, 6 招标变更, 8 标书下载, 9 拍卖转让, 17 审批公示, 32 土地挂牌. Pattern: ^[0-9]{1,3}$.  |
| `province_code` | string |  | GB/T 2260 province code the site uses in listing URLs, e.g. 440000 广东, 110000 北京, 500000 重庆. Omit for nationwide. Pattern: ^[0-9]{6}$.  |

## Details

Returns paginated lists of public procurement and bidding notices from bidcenter.com.cn ordered newest-first. It accepts a notice category identifier, a page number, and an optional administrative province code to filter results by region.

### Use cases

- Ingesting newly published procurement notices across specific categories as they appear.
- Scanning historical notice archives beyond the 800-result search limit of the search API.
- Collecting category-specific bidding announcements restricted to a single Chinese province.
- Building an index of notice identifiers and URLs to fetch full text records later.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bidcenter-com-cn/list-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "1", "page": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Notice category (news_type): 1 招标公告, 2 招标预告, 3 拟在建, 4 中标结果, 5 企业采购, 6 招标变更, 8 标书下载, 9 拍卖转让, 17 审批公示, 32 土地挂牌. Pattern: ^[0-9]{1,3}$. |
| `page` | number | No | Page. |
| `province_code` | string | No | GB/T 2260 province code the site uses in listing URLs, e.g. 440000 广东, 110000 北京, 500000 重庆. Omit for nationwide. Pattern: ^[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "1",
  "count": 50,
  "last_page": 188639,
  "next_page": 2,
  "notices": [
    {
      "category": "招标公告",
      "news_id": "462490664",
      "news_type": "1",
      "province": "江西",
      "published_date": "2026-12-28",
      "title": "九江市第一人民医院2027年两院区排污许可证自行监测服务项目",
      "url": "https://www.bidcenter.com.cn/news-462490664-1.html"
    }
  ],
  "observed_at_ms": 1798442718133,
  "page": 1,
  "province_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | Requested category identifier matching the input query. |
| `count` | Number of notice items returned on the current page. |
| `page` | Current page number. |
| `next_page` | Page number of the subsequent page, or null if on the last page. |
| `last_page` | Total number of available pages for the given category and province. |
| `observed_at_ms` | Unix timestamp in milliseconds when the listing page was fetched. |
| `province_code` | GB/T 2260 six-digit administrative division code used for regional filtering, or null for nationwide listings. |
| `notices[].news_id` | Unique string identifier for the notice. |
| `notices[].title` | Headline title of the tender or procurement notice. |
| `notices[].published_date` | Publication date formatted as YYYY-MM-DD. |

### Notes

- Each page contains up to 50 notice items sorted in reverse chronological order.
- Category input codes correspond to specific notice types, such as 1 for tender announcements (招标公告) and 4 for award results (中标结果).
- Set province_code to a standard 6-digit GB/T 2260 code (e.g., 440000 for Guangdong) to restrict listings, or leave it null for nationwide coverage.
- To retrieve notice content using the returned news_id, call [bidcenter-com-cn/get-notice](get-notice.md), or use [bidcenter-com-cn/search-notices](search-notices.md) to query by keyword instead.
- Data comes from 采招网 bidcenter.com.cn and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bidcenter-com-cn/list-notices.json`](../../../catalog/models/bidcenter-com-cn/list-notices.json) · Store page: https://www.sandbase.ai/model/bidcenter-com-cn/list-notices
