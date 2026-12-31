# 采招网 bidcenter.com.cn Notice Details API: pricing, parameters and code examples

`bidcenter-com-cn/get-notice` · data API · 采招网 bidcenter.com.cn · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bidcenter-com-cn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bidcenter-com-cn%2Fget-notice#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_notices or list_notices, to read one notice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bidcenter-com-cn%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bidcenter-com-cn/get-notice", "news_id": "462469747", "news_type": "1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bidcenter-com-cn/get-notice', {'news_id': '462469747', 'news_type': '1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bidcenter-com-cn/get-notice", {
  "news_id": "462469747",
  "news_type": "1"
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
	result, err := c.Run(ctx, "bidcenter-com-cn/get-notice", sandbase.Params{
		"news_id": "462469747",
		"news_type": "1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bidcenter-com-cn/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Notice URL such as https://www.bidcenter.com.cn/news-446438767-1.html.  |
| `news_id` | string |  | Pattern: ^[0-9]{1,12}$.  |
| `news_type` | string |  | Category code from the search or listing row (1 招标公告, 4 中标结果, ...). Pattern: ^[0-9]{1,3}$.  |

## Details

This API retrieves the details and public text of an individual bidding or tender notice from bidcenter.com.cn. It returns notice metadata, category, province, automated summaries, public body text, and sidebar key-value details. Requests accept either a complete notice URL or a pair of news_id and news_type parameters.

### Use cases

- Reading full procurement announcements identified through search or listing feeds.
- Extracting project timelines, reference codes, and budget estimates from notice bodies.
- Cataloging regional bidding activity and procurement categories across Chinese provinces.
- Checking whether specific tender properties are publicly readable or restricted to site members.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bidcenter-com-cn/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"news_id": "462469747", "news_type": "1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `news_id` | string | No | Pattern: ^[0-9]{1,12}$. |
| `news_type` | string | No | Category code from the search or listing row (1 招标公告, 4 中标结果, ...). Pattern: ^[0-9]{1,3}$. |
| `url` | string | No | Notice URL such as https://www.bidcenter.com.cn/news-446438767-1.html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [],
  "body_masked": true,
  "body_text": "寻源编号：SMH*5906\n招标事项：YT 马尔文，梅特勒，艾谱迪，津腾，艾尔世，月旭，微纯，岛津，汉尧等耗材询价*-1\n采购单位：广东东×\n报价开始时间：2026-12-28 14:04:00\n报价结束时间：2026-12-31 15:30:00\n联系人：杨涛\n联系方式：*\n行号：10\n物料名称：氘灯\n规格：1...",
  "category": "招标公告",
  "details": [
    {
      "label": "发布时间",
      "paywalled": false,
      "value": "2026-12-28"
    }
  ],
  "news_id": "462469747",
  "news_type": "1",
  "observed_at_ms": 1798442692052,
  "province": "广东",
  "published_date": "2026-12-28",
  "summary": "受业主委托，中国采招网于2026年12月28日发布YT马尔文，梅特勒，艾谱迪，津腾，艾尔世，月旭，微纯，岛津，汉尧等耗材询价20261228-1;项目简介： 寻源编号：SMH5500120261200005906 招标事项：YT 马尔文，梅特勒，艾谱迪，津腾，艾尔世，月旭，微纯，岛津，汉尧等耗材询价2026122...",
  "title": "YT马尔文，梅特勒，艾谱迪，津腾，艾尔世，月旭，微纯，岛津，汉尧等耗材询价",
  "url": "https://www.bidcenter.com.cn/news-462469747-1.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The primary headline or subject title of the procurement notice. |
| `published_date` | The publication date of the notice formatted as YYYY-MM-DD. |
| `province` | The geographic province in China where the tender or project is located. |
| `category` | The notice classification label, such as tender announcement (招标公告) or award result (中标结果). |
| `body_text` | The plain text content of the notice, including project descriptions and specifications. |
| `body_masked` | Boolean flag showing whether company names, phone numbers, or addresses in the text contain masking characters. |
| `summary` | A brief overview snippet of the project details and publication background. |
| `details[].label` | The display label for a structured metadata attribute from the notice sidebar. |
| `details[].paywalled` | Boolean flag indicating whether viewing this field requires a site membership. |
| `details[].value` | The string value for the sidebar field, or null if the value is paywalled. |

### Notes

- Requests accept either a direct notice 'url' or both 'news_id' and 'news_type' obtained from [bidcenter-com-cn/search-notices](search-notices.md) or [bidcenter-com-cn/list-notices](list-notices.md).
- Sensitive contact names, phone numbers, and entity titles inside 'body_text' are partially masked with symbols such as '*' or '×' as seen by anonymous site visitors.
- Structured attributes in 'details[]' that have 'paywalled' set to true will return null in their 'value' property.
- Data comes from 采招网 bidcenter.com.cn and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bidcenter-com-cn/get-notice.json`](../../../catalog/models/bidcenter-com-cn/get-notice.json) · Store page: https://www.sandbase.ai/model/bidcenter-com-cn/get-notice
