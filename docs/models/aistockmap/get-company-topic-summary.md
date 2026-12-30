# Aistockmap Get Company Topic Summary API: pricing, parameters and code examples

`aistockmap/get-company-topic-summary` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-company-topic-summary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for a company x topic pair from get_company topics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company-topic-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company-topic-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-company-topic-summary", "code": "2330", "topic_id": "cowos-advanced-packaging"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-company-topic-summary', {'code': '2330', 'topic_id': 'cowos-advanced-packaging'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-company-topic-summary", {
  "code": "2330",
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
	result, err := c.Run(ctx, "aistockmap/get-company-topic-summary", sandbase.Params{
		"code": "2330",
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

Same call via the path form: `POST /v1/api/aistockmap/get-company-topic-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$.  |
| `topic_id` | string | yes | Topic slug from list_topics / search_companies, e.g. cowos-advanced-packaging. us-/jp-/kr- prefixes mark non-Taiwan markets. Pattern: ^[a-z0-9][a-z0-9_\-]{0,80}$.  |

## Details

Returns an AI-generated analysis of a company's specific role and positioning within an industry topic. It requires a stock code and a topic identifier slug. The response includes business descriptions, thematic exposure level, market standing rationale, and supply chain roles.

### Use cases

- Evaluating a company's exposure and strategic relevance within a specific emerging industry trend.
- Displaying detailed rationale for a stock's market position tier inside an industry mapping view.
- Categorizing supply chain participants by their functional roles within an industry topic.
- Cross-checking thematic research summaries against a stock obtained from company profile queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-company-topic-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "2330", "topic_id": "cowos-advanced-packaging"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$. |
| `topic_id` | string | Yes | Topic slug from list_topics / search_companies, e.g. cowos-advanced-packaging. us-/jp-/kr- prefixes mark non-Taiwan markets. Pattern: ^[a-z0-9][a-z0-9_\-]{0,80}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "market": "tw",
  "observed_at_ms": 1798474688246,
  "summary": {
    "ai_summary": "台積電是 CoWoS 供應鏈的源頭：據媒體報導，2027 年 85.8% 的高階雲端 AI 加速器採台積電封裝，魏哲家 2026-10-15 稱 CoWoS 仍是客戶第一選擇。要追蹤的是供給缺口——魏哲家坦言「後段確實有一點短缺」，所以向格羅方德買矽中介層（2028 年上半年才放量），何軍則點名 ABF 載板是繼...",
    "company_code": "2330",
    "company_name": "台積電",
    "description": "CoWoS 晶圓級先進封裝的供應源頭，現有 10 座先進封裝廠，董事長魏哲家 2026-10-15 法說會稱 CoWoS 目前仍是客戶的第一選擇。據媒體報導，2027 年全球高階雲端 AI 加速器有 85.8% 採用台積電封裝，CoWoS-L 單一方案即占 54.6%。產能仍跟不上需求：魏哲家坦言後段有短缺，已與...",
    "exposure": "高",
    "last_updated": "2026-11-27",
    "market_position_level": "🟢 產業龍頭",
    "market_position_rationale": "據媒體報導，2027 年全球高階雲端 AI 加速器 85.8% 採用台積電封裝、CoWoS-L 占 54.6%；魏哲家 2026-10-15 稱 CoWoS 仍是客戶的第一選擇，現有 10 座先進封裝廠、5.5 倍光罩良率穩定超過 98%。",
    "premium_required": true,
    "preview_only": true,
    "roles": [
      "FOUNDRY_COWOS"
    ],
    "topic_id": "cowos-advanced-packaging",
    "url": "https://aistockmap.com/c/2330/"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `market` | Two-letter market identifier for the requested company (such as 'tw'). |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `summary.ai_summary` | Generated narrative summarizing the company's relationship, supply status, and milestones in the topic. |
| `summary.exposure` | Subjective exposure rating indicating the company's dependency or involvement in the topic (for example, high exposure). |
| `summary.last_updated` | Date when the topic summary was last refreshed, in YYYY-MM-DD format. |
| `summary.market_position_level` | Label indicating the competitive standing or tier of the company within this topic. |
| `summary.market_position_rationale` | Detailed factual and qualitative justification explaining the assigned market position level. |
| `summary.roles[]` | List of specialized functional or supply chain role codes assigned to the company within this topic. |
| `summary.preview_only` | Boolean flag indicating whether the payload is restricted to preview-tier data. |

### Notes

- Valid topic IDs and company codes can be discovered via [aistockmap/list-topics](list-topics.md) and [aistockmap/get-company](get-company.md).
- Taiwan equity pairs ('tw') return preview summaries, whereas US, Japan, and Korea ticker pairs are blocked upstream.
- Stock codes are normalized to uppercase, and non-existent company-topic combinations will return a not_found error.
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-company-topic-summary.json`](../../../catalog/models/aistockmap/get-company-topic-summary.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-company-topic-summary
