# 公拍网 auctions Rule Details API: pricing, parameters and code examples

`gpai/get-rule` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Fget-rule#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get full text and metadata for 公拍网 platform rules and help articles by rule ID or URL. Returns HTML content, plain text, categories, and timestamps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-rule#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-rule#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/get-rule", "rule_id": "143"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/get-rule', {'rule_id': '143'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/get-rule", {
  "rule_id": "143"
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
	result, err := c.Run(ctx, "gpai/get-rule", sandbase.Params{
		"rule_id": "143",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/get-rule` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://zc.gpai.net/zc/help?id=<rule_id> URL instead of rule_id.  |
| `rule_id` | string |  | Help/rule article id, e.g. 143 (用户竞买须知); from list_rules. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves the full text and metadata of a specific rule or help article from 公拍网 (gpai.net). It requires either a numeric rule identifier or the canonical help article URL. The response returns both HTML and plain-text versions of the content along with category classifications and update timestamps.

### Use cases

- Retrieve the latest auction buyer guidelines (用户竞买须知) to verify platform bidding requirements.
- Monitor terms and platform rule updates by comparing the plain-text output against stored versions.
- Extract original formatted HTML rule content for rendering in compliance interfaces.
- Inspect article categorization and publication dates for platform help center audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/get-rule" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rule_id": "143"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rule_id` | string | No | Help/rule article id, e.g. 143 (用户竞买须知); from list_rules. Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://zc.gpai.net/zc/help?id=<rule_id> URL instead of rule_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "主要规则",
  "category_code": 1,
  "content_html": "<p>用户竞买须知</p>\n<p>在参加竞买前，请仔细阅读本须知的全部内容。如果竞买人对本须知的条款有疑问的，请咨询公拍网客服，如果不同意本须知的任意内容，或者无法准确理解本须知的内容，请不要继续操作。</p>\n<p><span lang=\"EN-US\">1</span>、为维护公拍网网络竞价交易秩序，保障相关当...",
  "content_text": "用户竞买须知\n在参加竞买前，请仔细阅读本须知的全部内容。如果竞买人对本须知的条款有疑问的，请咨询公拍网客服，如果不同意本须知的任意内容，或者无法准确理解本须知的内容，请不要继续操作。\n1、为维护公拍网网络竞价交易秩序，保障相关当事人的合法权益，创造公开、公平、公正的竞价交易环境，制定本须知。\n2、公拍网平台上的标...",
  "country": "CN",
  "created_at": "2020-01-13T03:01:37.000+0000",
  "currency": "CNY",
  "image_urls": [],
  "language": "zh-CN",
  "observed_at_ms": 1798477587979,
  "order": 1,
  "rule_id": 143,
  "title": "用户竞买须知",
  "updated_at": "2023-12-29T08:18:25.000+0000",
  "url": "https://zc.gpai.net/zc/help?id=143"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rule_id` | The unique numeric identifier of the rule or help article. |
| `title` | The title of the rule or help article. |
| `category` | The display name of the rule category, such as 主要规则. |
| `category_code` | The numeric category code assigned by the platform. |
| `content_html` | The complete article body rendered in rich HTML format. |
| `content_text` | The plain-text extraction of the article body with HTML tags stripped. |
| `created_at` | The ISO 8601 timestamp with millisecond precision indicating when the rule was first created. |
| `updated_at` | The ISO 8601 timestamp with millisecond precision indicating when the rule was last updated. |
| `image_urls` | A list of image URLs embedded within or attached to the article. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the article data was observed. |

### Notes

- Supply either a numeric `rule_id` (1 to 12 digits) or a direct article URL matching `https://zc.gpai.net/zc/help?id=<rule_id>`.
- Rule identifiers can be discovered in advance using the [gpai/list-rules](list-rules.md) endpoint.
- When an article contains no graphics, the `image_urls` field returns an empty array.
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/get-rule.json`](../../../catalog/models/gpai/get-rule.json) · Store page: https://www.sandbase.ai/model/gpai/get-rule
