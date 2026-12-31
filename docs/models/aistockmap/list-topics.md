# Aistockmap Topic Directory API: pricing, parameters and code examples

`aistockmap/list-topics` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Flist-topics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to discover topic ids for get_topic, list_topic_companies and get_company_topic_summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-topics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Flist-topics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/list-topics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/list-topics', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/list-topics", {});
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
	result, err := c.Run(ctx, "aistockmap/list-topics", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/list-topics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive substring over id, name, short_name and group.  |
| `market` | string |  | Market.  |

## Details

Returns tracked supply-chain topics for a specified market, including topic identifiers, descriptions, industry groups, and company counts. Takes an optional market identifier and a substring query to filter results across topic names, IDs, and groups.

### Use cases

- Discover topic IDs to fetch detailed supply-chain constituents using the list topic companies endpoint.
- Filter market themes by keyword to locate specific semiconductor or hardware segments.
- Categorize companies by scanning available industry groups and their associated themes.
- Track the update recency and company density across different market themes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/list-topics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `market` | string | No | Market. |
| `query` | string | No | Case-insensitive substring over id, name, short_name and group. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 99,
  "market": "tw",
  "observed_at_ms": 1798474707333,
  "query": null,
  "topics": [
    {
      "color": "orange",
      "company_count": 11,
      "description": "隨著全球雲端服務供應商 (CSP) 積極推動「去輝達化」與晶片自研，矽智財 (IP Core) 授權與客製 ASIC 設計服務成為 AI 算力落地的核心基礎設施。此題材聚焦於高價值 IP 授權（記憶體、介面、CPU 核心）與 3nm/2nm 先進製程 ASIC 設計統包服務，是半導體價值鏈最上游、技術壁壘最高的環節。",
      "group": "IC 設計",
      "icon": "Cpu",
      "id": "asic-ip-design",
      "last_updated": "2026-11-26",
      "name": "IC 設計｜ASIC 晶片",
      "short_name": "ASIC 晶片",
      "url": "https://aistockmap.com/live/topics/asic-ip-design.json"
    }
  ],
  "total": 99
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of topic records returned in the current response. |
| `total` | Total number of available topics matching the request criteria. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the market snapshot was captured. |
| `topics[].id` | Unique slug identifier for the topic, used as an input parameter in downstream topic APIs. |
| `topics[].name` | Full display name of the topic, often including the group prefix. |
| `topics[].short_name` | Abbreviated display name of the topic. |
| `topics[].group` | Broader industry or sector grouping that contains the topic. |
| `topics[].company_count` | Count of companies categorized under this topic. |
| `topics[].last_updated` | Date when the topic definition or constituent list was last revised, formatted as YYYY-MM-DD. |
| `topics[].description` | Detailed text description defining the supply-chain scope and technology focus of the topic. |

### Notes

- The `query` parameter performs a case-insensitive substring search matching against `id`, `name`, `short_name`, and `group`.
- Topic IDs obtained from `topics[].id` can be queried in [aistockmap/get-topic](get-topic.md) and [aistockmap/list-topic-companies](list-topic-companies.md).
- When no `query` parameter is provided, `query` returns `null` and the full list of market topics is returned.
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/list-topics.json`](../../../catalog/models/aistockmap/list-topics.json) · Store page: https://www.sandbase.ai/model/aistockmap/list-topics
