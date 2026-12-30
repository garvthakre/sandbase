# Qwen AI Models & Research List Latest Releases API: pricing, parameters and code examples

`qwen/list-latest-releases` · data API · Qwen AI Models & Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qwen-ai-models-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qwen%2Flist-latest-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring the most recent Qwen model launches and research announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-latest-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-latest-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qwen/list-latest-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qwen/list-latest-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qwen/list-latest-releases", {});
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
	result, err := c.Run(ctx, "qwen/list-latest-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qwen/list-latest-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive filter matched against release title, ID, or description.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API retrieves the latest model release announcements and research updates from the official Qwen research feed. It accepts optional pagination parameters and an optional text query to filter entries by title, identifier, or summary text.

### Use cases

- Tracking new Qwen model releases and open-source weight announcements.
- Filtering research posts by keyword to monitor progress in specific modalities like vision or audio.
- Ingesting publication updates into automated internal notifications or news feeds.
- Retrieving article identifiers to fetch full blog entries using related endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qwen/list-latest-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items to return (default 20, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive filter matched against release title, ID, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
    {
      "description": "A central challenge in multimodal intelligence is semantic alignment across modalities. Language conveys explicit meaning through symbols, vision records cha...",
      "id": "qwen-svg",
      "pub_date": "Wed, 09 Dec 2026 16:00:00 GMT",
      "title": "Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation",
      "url": "https://qwen.ai/blog?id=qwen-svg"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://qwen.ai/research/rss",
  "total": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of release items returned in the current response page. |
| `items` | An array containing release announcements and research posts. |
| `items[].description` | A short summary or excerpt describing the research or model release. |
| `items[].id` | The unique slug identifier for the publication, usable to reference the article. |
| `items[].pub_date` | The publication date and time formatted as an RFC 2822 GMT timestamp. |
| `items[].title` | The full title of the model release or research announcement. |
| `items[].url` | The direct web link to read the release article on the Qwen blog. |
| `limit` | The maximum number of items requested or applied for the page. |
| `offset` | The zero-based index offset applied to the result set. |
| `total` | The total number of available release items matching the query. |

### Notes

- Pagination uses zero-based `offset` and a `limit` parameter that defaults to 20 and supports up to 100 items per request.
- The optional `query` parameter performs a case-insensitive search across title, identifier, and description fields.
- To read the complete text of an announcement, use the `items[].id` value with [qwen/get-research-article](get-research-article.md).
- To browse broader research papers beyond release updates, see [qwen/list-research](list-research.md).
- Data comes from Qwen AI Models & Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qwen/list-latest-releases.json`](../../../catalog/models/qwen/list-latest-releases.json) · Store page: https://www.sandbase.ai/model/qwen/list-latest-releases
