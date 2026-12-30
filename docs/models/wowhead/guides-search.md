# Wowhead Guides Search API: pricing, parameters and code examples

`wowhead/guides-search` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fguides-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover public WoW guides by branch, category, title query, class and specialization.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fguides-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fguides-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/guides-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/guides-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/guides-search", {});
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
	result, err := c.Run(ctx, "wowhead/guides-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/guides-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Query.  |
| `branch` | string |  | Omit for retail; forever selects WoW Forever.  |
| `offset` | number |  | Zero-based offset; pass next_offset from the prior response.  |
| `spec_id` | number |  | Spec id.  |
| `category` | string |  | Optional path such as classes/paladin or dungeons. Pattern: ^[a-z0-9-]+(/[a-z0-9-]+)*$.  |
| `class_id` | number |  | Class id.  |

## Details

This API searches and filters the index of public Wowhead World of Warcraft guides. It returns guide metadata sorted by ID, matching against optional parameters such as game branch, category path, title substring, class ID, and specialization ID. An empty request returns the default retail guides index.

### Use cases

- Search for class-specific or specialization-specific leveling and rotation guides.
- Browse guides filed under specific category paths such as dungeons or reputations.
- Look up legacy or classic WoW guides by querying the WoW Forever branch.
- Index existing public guides to collect guide IDs for detailed fetching via [wowhead/guide-get](guide-get.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/guides-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `branch` | string | No | Omit for retail; forever selects WoW Forever. |
| `category` | string | No | Optional path such as classes/paladin or dungeons. Pattern: ^[a-z0-9-]+(/[a-z0-9-]+)*$. |
| `class_id` | number | No | Class id. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Zero-based offset; pass next_offset from the prior response. |
| `query` | string | No | Query. |
| `spec_id` | number | No | Spec id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "data_env": 1,
  "guides": [
    {
      "author": "Wowhead",
      "category": "bfa/reputation",
      "class_id": 0,
      "comment_count": 63,
      "id": 12,
      "spec_id": 0,
      "title": "The Exalted: An Overview of all Reputations",
      "updated_at": "2025-04-03T13:43:14-05:00",
      "url": "https://www.wowhead.com/guide/reputation/achievements/the-exalted-an-overview-of-all-reputations"
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798437853020,
  "offset": 0,
  "source_count": 6804,
  "total": 6804,
  "url": "https://www.wowhead.com/guides"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of guide objects returned in the current response page. |
| `data_env` | Numeric identifier representing the environment or data branch returned. |
| `guides[].id` | Unique integer identifier for the guide on Wowhead. |
| `guides[].title` | The display title of the guide. |
| `guides[].url` | Canonical web URL for the guide on Wowhead. |
| `guides[].category` | Slash-delimited taxonomy path where the guide is categorized. |
| `guides[].comment_count` | Total count of user comments posted on the guide. |
| `guides[].updated_at` | ISO 8601 timestamp with timezone offset indicating when the guide was last updated. |
| `next_offset` | Zero-based offset value to provide in the subsequent request to fetch the next page of results. |
| `total` | Total number of guides matching the applied search filters. |

### Notes

- The `query` parameter performs case-insensitive substring matching against guide titles rather than full-text content search.
- Pagination uses zero-based indexing via `offset` and `limit`; pass the returned `next_offset` value to retrieve successive pages.
- Set `branch` to `forever` to search WoW Forever content; omit it to query retail guides.
- Use the returned `guides[].id` values with [wowhead/guide-get](guide-get.md) to fetch complete guide content.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/guides-search.json`](../../../catalog/models/wowhead/guides-search.json) · Store page: https://www.sandbase.ai/model/wowhead/guides-search
