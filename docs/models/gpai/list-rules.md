# 公拍网 auctions Rule Directory API: pricing, parameters and code examples

`gpai/list-rules` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Flist-rules#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovering which trading rules the platform posts before reading them with get_rule.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Flist-rules#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Flist-rules#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/list-rules"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/list-rules', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/list-rules", {});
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
	result, err := c.Run(ctx, "gpai/list-rules", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/list-rules` with the body above minus `model`.

## Details

This API returns an index of help documentation and trading rule articles from 公拍网 (Gpai), organized by category. Each entry includes metadata such as rule identifiers, article titles, character counts, and update timestamps. The endpoint requires an empty JSON request body and accepts no parameters.

### Use cases

- Discover valid rule IDs to retrieve complete article texts using the get-rule endpoint.
- Track revisions to platform bidding terms by checking changes in article update timestamps.
- Generate a categorized directory of platform auction guidelines and user manuals.
- Audit platform fee structures, deposit policies, and identity verification requirements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/list-rules" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "category": "主要规则",
      "category_code": 1,
      "rules": [
        {
          "category": "主要规则",
          "category_code": 1,
          "content_chars": 2231,
          "created_at": "2020-01-13T03:01:37.000+0000",
          "order": 1,
          "rule_id": 143,
          "title": "用户竞买须知",
          "updated_at": "2023-12-29T08:18:25.000+0000",
          "url": "https://zc.gpai.net/zc/help?id=143"
        }
      ]
    }
  ],
  "count": 23,
  "country": "CN",
  "currency": "CNY",
  "language": "zh-CN",
  "observed_at_ms": 1798474598829
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].category` | Name of the rule category, such as 主要规则 (Core Rules) or 常见问题 (FAQ). |
| `categories[].category_code` | Numeric identifier representing the category group. |
| `categories[].rules[].rule_id` | Unique integer identifier for the rule or guide article. |
| `categories[].rules[].title` | Document title of the rule or help article. |
| `categories[].rules[].content_chars` | Number of characters in the article body, which may be zero for image-based guides. |
| `categories[].rules[].updated_at` | Timestamp of the last modification in ISO 8601 format with timezone offset. |
| `categories[].rules[].url` | Direct web URL to the published help article on the platform. |
| `count` | Total count of rule articles returned across all categories. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the index data was retrieved. |

### Notes

- This endpoint takes an empty JSON object `{}` and returns the complete index without pagination.
- Use the `rule_id` field from the response as an input to [gpai/get-rule](get-rule.md) to fetch full text contents.
- A `content_chars` value of `0` indicates the article primarily consists of non-text media or diagrams rather than plain text.
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/list-rules.json`](../../../catalog/models/gpai/list-rules.json) · Store page: https://www.sandbase.ai/model/gpai/list-rules
