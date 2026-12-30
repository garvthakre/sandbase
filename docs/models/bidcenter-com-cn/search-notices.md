# 采招网 bidcenter.com.cn Search Notices API: pricing, parameters and code examples

`bidcenter-com-cn/search-notices` · data API · 采招网 bidcenter.com.cn · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bidcenter-com-cn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bidcenter-com-cn%2Fsearch-notices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find notices by keyword; take `news_id` and `news_type` (or `url`) from a row into get_notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fsearch-notices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fsearch-notices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bidcenter-com-cn/search-notices", "keywords": "空调"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bidcenter-com-cn/search-notices', {'keywords': '空调'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bidcenter-com-cn/search-notices", {
  "keywords": "空调"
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
	result, err := c.Run(ctx, "bidcenter-com-cn/search-notices", sandbase.Params{
		"keywords": "空调",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bidcenter-com-cn/search-notices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mode` | string |  | Match the keywords in the notice title only (site default) or in the full text.  |
| `page` | number |  | Result page; the site serves anonymous callers at most 20 pages.  |
| `period` | string |  | Publication window preset offered by the site (近三天, 近一周, 近一月, 近三月, 近半年, 近一年). Omit for all dates. Custom date ranges are a paid-member feature and are not supported.  |
| `category` | string |  | Notice category (news_type): 1 招标公告, 2 招标预告, 3 拟在建, 4 中标结果, 5 企业采购, 6 招标变更, 8 标书下载, 9 拍卖转让, 17 审批公示, 32 土地挂牌. Omit for all categories. Pattern: ^[0-9]{1,3}$.  |
| `keywords` | string | yes | Search terms, e.g. 空调 or 污水处理; several terms may be separated by spaces.  |
| `province` | number |  | Site province id (diqu): 1 北京, 2 天津, 3 河北, 4 山西, 5 内蒙古, 6 辽宁, 7 吉林, 8 黑龙江, 9 上海, 10 江苏, 11 浙江, 12 安徽, 13 福建, 14 江西, 15 山东, 16 河南, 17 湖北, 18 湖南, 19 广东, 20 广西, 21 海南, 22 重庆, 23 四川, 24 贵州, 25 云南, 26 西藏, 27 陕西, 28 甘肃, 29…  |
| `page_size` | number |  | Rows per page (site default 40; 10 and 20 verified).  |

## Details

Searches procurement and bidding notices on bidcenter.com.cn matching one or more search terms. Supports filtering by notice category, geographic province, publication time preset, and search matching mode (title or full text). Returns paginated summary records including notice IDs, titles, publication dates, and source URLs.

### Use cases

- Locate recent tender announcements and bidding results for specific equipment or services such as HVAC or construction.
- Monitor public procurement activity within a specific province over standard timeframes like the last three days or month.
- Filter notices by procurement stage such as winning bid results or preliminary announcements.
- Discover new notice identifiers (`news_id` and `news_type`) to fetch complete announcement details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bidcenter-com-cn/search-notices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keywords": "空调"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Notice category (news_type): 1 招标公告, 2 招标预告, 3 拟在建, 4 中标结果, 5 企业采购, 6 招标变更, 8 标书下载, 9 拍卖转让, 17 审批公示, 32 土地挂牌. Omit for all categories. Pattern: ^[0-9]{1,3}$. |
| `keywords` | string | Yes | Search terms, e.g. 空调 or 污水处理; several terms may be separated by spaces. |
| `mode` | string | No | Match the keywords in the notice title only (site default) or in the full text. |
| `page` | number | No | Result page; the site serves anonymous callers at most 20 pages. |
| `page_size` | number | No | Rows per page (site default 40; 10 and 20 verified). |
| `period` | string | No | Publication window preset offered by the site (近三天, 近一周, 近一月, 近三月, 近半年, 近一年). Omit for all dates. Custom date ranges are a paid-member feature and are not supported. |
| `province` | number | No | Site province id (diqu): 1 北京, 2 天津, 3 河北, 4 山西, 5 内蒙古, 6 辽宁, 7 吉林, 8 黑龙江, 9 上海, 10 江苏, 11 浙江, 12 安徽, 13 福建, 14 江西, 15 山东, 16 河南, 17 湖北, 18 湖南, 19 广东, 20 广西, 21 海南, 22 重庆, 23 四川, 24 贵州, 25 云南, 26 西藏, 27 陕西, 28 甘肃, 29 青海, 30 宁夏, 31 新疆, 32 台湾, 33 香港, 34 澳门, 99 跨省. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 20,
  "keywords": "空调",
  "mode": "title",
  "next_page": 2,
  "notices": [
    {
      "award_amount": null,
      "budget_amount": null,
      "category": "招标公告",
      "end_date": null,
      "matched_in": "内容",
      "news_id": "462469747",
      "news_type": "1",
      "procurement_method": "询价",
      "project_cost": null,
      "province": "广东",
      "published_date": "2026-12-28",
      "stage": null,
      "title": "YT马尔文，梅特勒，艾谱迪，津腾，艾尔世，月旭，微纯，岛津，汉尧等耗材询价",
      "url": "https://www.bidcenter.com.cn/news-462469747-1.html"
    }
  ],
  "observed_at_ms": 1798438003662,
  "page": 1,
  "page_count": 40,
  "page_size": 20,
  "period": null,
  "province": null,
  "total_count": 10924986,
  "visible_count": 800
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of notices matching the search query across the entire site database. |
| `visible_count` | Maximum number of accessible search results available to anonymous queries (capped at 800). |
| `next_page` | Page number for the subsequent batch of results, or null if on the last accessible page. |
| `notices[].news_id` | Unique string identifier for the notice record on the platform. |
| `notices[].news_type` | Numeric string representing the category classification code of the notice. |
| `notices[].title` | Full publication title of the tender or bidding announcement. |
| `notices[].category` | Human-readable label of the notice type, such as 招标公告 (bidding announcement). |
| `notices[].province` | Name of the Chinese province or administrative region where the notice applies. |
| `notices[].published_date` | Date the notice was published, formatted as YYYY-MM-DD. |
| `notices[].url` | Canonical web address of the original notice announcement on bidcenter.com.cn. |

### Notes

- Results are capped at a maximum of 800 visible items across up to 20 pages per query.
- Pass `news_id` and `news_type` from any notice into [bidcenter-com-cn/get-notice](get-notice.md) to retrieve the complete text and document attachments.
- The `period` parameter only accepts fixed presets such as `3d`, `1w`, or `1m`; custom date ranges are not supported.
- Data comes from 采招网 bidcenter.com.cn and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bidcenter-com-cn/search-notices.json`](../../../catalog/models/bidcenter-com-cn/search-notices.json) · Store page: https://www.sandbase.ai/model/bidcenter-com-cn/search-notices
