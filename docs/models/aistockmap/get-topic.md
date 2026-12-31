# Aistockmap Topic Details API: pricing, parameters and code examples

`aistockmap/get-topic` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use with a topic id from list_topics or a company's topics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-topic", "topic_id": "cowos-advanced-packaging"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-topic', {'topic_id': 'cowos-advanced-packaging'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-topic", {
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
	result, err := c.Run(ctx, "aistockmap/get-topic", sandbase.Params{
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

Same call via the path form: `POST /v1/api/aistockmap/get-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic_id` | string | yes | Topic slug from list_topics / search_companies, e.g. cowos-advanced-packaging. us-/jp-/kr- prefixes mark non-Taiwan markets. Pattern: ^[a-z0-9][a-z0-9_\-]{0,80}$.  |

## Details

Returns the static research profile and hierarchical supply-chain structure for a single market topic. It requires a topic identifier slug, such as those retrieved from topic listing or company search endpoints. The response includes core descriptions, growth drivers, key trends, and defined industry nodes.

### Use cases

- Render an industry supply-chain diagram mapping upstream materials to downstream systems.
- Display market drivers and technical trends on a thematic stock sector page.
- Cross-reference supply chain node IDs against company role assignments.
- Retrieve high-level metrics and key technology summaries for specific semiconductor or tech themes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-topic" \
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
  "description": "以台積電 CoWoS 為核心的 AI 先進封裝供應鏈，涵蓋晶圓級先進封裝代工、OSAT 夥伴、高階 ABF 載板與製程關鍵耗材。是 AI 算力基礎設施最直接的受益鏈，訂單能見度與台積電 CoWoS 產能擴張高度連動。",
  "drivers": [
    "輝達仍是 CoWoS 最大買家，但 Google 自研 TPU 放量後，DIGITIMES 估 2027 年博通與聯發科合計 CoWoS 需求達 39.3 萬片，逼近輝達同期新增的 40 萬片；台積電 2027 年客戶需求合計估 216.5 萬片"
  ],
  "id": "cowos-advanced-packaging",
  "key_metrics": [
    {
      "label": "技術核心",
      "value": "CoWoS 2.5D ＋ SoIC 3D 堆疊"
    }
  ],
  "key_trends": [
    "台積電已營運 10 座先進封裝廠，5.5 倍光罩 CoWoS 已量產並朝 9 倍、14 倍推進，SoIC 接合間距由 6 微米微縮至約 4.5 微米"
  ],
  "market": "tw",
  "name": "先進封測｜AI 先進封裝",
  "observed_at_ms": 1798474693774,
  "supply_chain": [
    {
      "children": [
        {
          "id": "MATERIALS_CARRIER",
          "name": "製程關鍵耗材（封裝膠材 / 傳載載具）",
          "subtitle": "先進封裝製程使用的封裝膠材（MUF、液態封裝材料），以及晶圓與面板級封裝的潔淨傳載載具"
        }
      ],
      "id": "UPSTREAM",
      "name": "上游：關鍵材料與載板",
      "subtitle": "先進封裝的關鍵材料、傳載載具與高階載板"
    }
  ],
  "tags": [
    "#CoWoS"
  ],
  "url": "https://aistockmap.com/live/topics/cowos-advanced-packaging.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique slug identifier for the topic matching the request parameter. |
| `name` | Human-readable display name of the topic, often categorized with sub-themes. |
| `market` | Two-letter regional market code, such as 'tw' for Taiwan. |
| `description` | Text summary outlining the industry scope, core beneficiaries, and operational bottlenecks. |
| `drivers[]` | String list of specific commercial and demand-side catalysts supporting the sector. |
| `key_metrics[].label` | Name of a key thematic indicator or strategic focus area. |
| `key_metrics[].value` | Assessment or value corresponding to the key metric label. |
| `supply_chain[].id` | Segment identifier within the value chain hierarchy, such as 'UPSTREAM' or 'MIDSTREAM'. |
| `supply_chain[].children[].id` | Specific supply chain node identifier referenced by individual company classifications. |
| `observed_at_ms` | Unix timestamp in milliseconds marking when this profile version was recorded. |

### Notes

- Input `topic_id` must follow the regex pattern `^[a-z0-9][a-z0-9_\-]{0,80}$`, where prefixes like `us-`, `jp-`, or `kr-` signify non-Taiwanese markets.
- Valid topic IDs can be discovered using [aistockmap/list-topics](list-topics.md) or [aistockmap/search-companies](search-companies.md).
- To retrieve individual companies categorized under these supply chain nodes, use [aistockmap/list-topic-companies](list-topic-companies.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-topic.json`](../../../catalog/models/aistockmap/get-topic.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-topic
