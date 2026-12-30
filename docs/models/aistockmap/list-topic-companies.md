# Aistockmap List Topic Companies API: pricing, parameters and code examples

`aistockmap/list-topic-companies` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Flist-topic-companies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for the AI summaries of a whole Taiwan topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-topic-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-topic-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/list-topic-companies", "topic_id": "cowos-advanced-packaging"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/list-topic-companies', {'topic_id': 'cowos-advanced-packaging'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/list-topic-companies", {
  "topic_id": "cowos-advanced-packaging"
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
	result, err := c.Run(ctx, "aistockmap/list-topic-companies", sandbase.Params{
		"topic_id": "cowos-advanced-packaging",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/list-topic-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic_id` | string | yes | Topic slug from list_topics / search_companies, e.g. cowos-advanced-packaging. us-/jp-/kr- prefixes mark non-Taiwan markets. Pattern: ^[a-z0-9][a-z0-9_\-]{0,80}$.  |

## Details

This API retrieves a list of companies associated with a specific Taiwan market industry or thematic topic. It returns AI-generated business summaries, supply chain roles, exposure levels, and market position evaluations for each company based on the provided topic slug. It is designed for analyzing the competitive landscape of Taiwan-based thematic sectors.

### Use cases

- Mapping the supply chain roles and component suppliers within a specific Taiwan industry theme.
- Evaluating company-level exposure and strategic positioning within emerging technology topics.
- Screening for market leaders versus early-stage entrants across a thematic basket of stocks.
- Extracting AI summaries of recent earnings calls and production updates related to a specific sector.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/list-topic-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"topic_id": "cowos-advanced-packaging"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `topic_id` | string | Yes | Topic slug from list_topics / search_companies, e.g. cowos-advanced-packaging. us-/jp-/kr- prefixes mark non-Taiwan markets. Pattern: ^[a-z0-9][a-z0-9_\-]{0,80}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "ai_summary": "長興在先進封裝裡是封裝膠材供應商。2026-08-13 法說會說目前主攻 WMCM 製程用 MUF、出貨逐季升溫，CoWoS 封裝產品「也正持續進展中，預期明年可能有較大機會」；到 2026-11-12 財報，半導體封裝材料已在第 3 季逐月攀升至量產規模並開始獲利，公司樂觀期待再添新客戶。2026 前三季營收 ...",
      "company_code": "1717",
      "company_name": "長興",
      "description": "合成樹脂、特用材料與電子材料大廠，以 MUF 模塑底部填充材料與 LMC 液態封裝材料切入先進封裝膠材。公司 2026-08-13 法說會表示目前主攻晶圓級多晶片模組封裝（WMCM）製程用 MUF，出貨逐季升溫，CoWoS 封裝產品仍在進展中、預期明年可能有較大機會；2026-11-12 財報稱半導體封裝材料第 ...",
      "exposure": "低",
      "last_updated": "2026-11-27",
      "market_position_level": "🟣 新興初期",
      "market_position_rationale": "無可溯源的封裝膠材市佔數字。封裝材料 2026 上半年才小量試產、第 3 季攀升至量產規模並開始獲利，主力是 WMCM 用 MUF；與本題材直接相關的 CoWoS 封裝產品公司 2026-08 仍稱在進展中，屬剛進入、尚在放量初期的角色。",
      "premium_required": true,
      "preview_only": true,
      "roles": [
        "MATERIALS_CARRIER"
      ],
      "topic_id": "cowos-advanced-packaging",
      "url": "https://aistockmap.com/c/1717/"
    }
  ],
  "count": 11,
  "market": "tw",
  "observed_at_ms": 1798474708409,
  "scope": "preview",
  "topic_id": "cowos-advanced-packaging"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `topic_id` | The slug identifier of the topic queried. |
| `count` | The total number of companies returned for the topic. |
| `market` | The two-letter market code for the companies, such as 'tw'. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the data was retrieved. |
| `companies[].company_code` | The stock exchange ticker or identifier for the company. |
| `companies[].company_name` | The local name of the company. |
| `companies[].roles[]` | Categorical tags defining the company's functional role within the topic's supply chain. |
| `companies[].exposure` | The level of business exposure to the topic, such as high, medium, or low. |
| `companies[].market_position_level` | A classification of the company's status in this sector, including an indicator emoji and category label. |
| `companies[].ai_summary` | An AI-generated text summary describing the company's progress, earnings call statements, and relevance to the topic. |

### Notes

- Topic slugs can be discovered using [aistockmap/list-topics](list-topics.md) or [aistockmap/search-companies](search-companies.md).
- This endpoint only supports Taiwan-market topics; slugs prefixed with 'us-', 'jp-', or 'kr-' belong to restricted tiers and will fail with an upstream_blocked error.
- Data is served under the anonymous preview scope, returning preview flags alongside the assessment fields.
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/list-topic-companies.json`](../../../catalog/models/aistockmap/list-topic-companies.json) · Store page: https://www.sandbase.ai/model/aistockmap/list-topic-companies
