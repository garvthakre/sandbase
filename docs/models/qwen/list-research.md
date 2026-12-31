# Qwen AI Models & Research Publication Index API: pricing, parameters and code examples

`qwen/list-research` · data API · Qwen AI Models & Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qwen-ai-models-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qwen%2Flist-research#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Qwen's published research catalog by keyword or tag (Research, Open-Source, Release) and retrieving article IDs and docs.qwenlm.ai links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-research#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-research#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qwen/list-research"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qwen/list-research', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qwen/list-research", {});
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
	result, err := c.Run(ctx, "qwen/list-research", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qwen/list-research` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Optional tag filter (e.g. Research, Open-Source, Release).  |
| `limit` | number |  | Maximum items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive filter matched against title, ID, or introduction.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns a paginated catalog of Qwen research posts and open-source model release announcements sorted from newest to oldest. It accepts optional filters for free-text search queries and category tags, alongside standard pagination controls.

### Use cases

- Tracking new model architecture announcements and technical publications from the Qwen team.
- Filtering releases by specific categories such as 'Open-Source' or 'Research'.
- Searching published posts by model family or capability keywords like 'TTS' or 'image editing'.
- Collecting article identifiers and documentation links to power automated AI research feeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qwen/list-research" \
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
| `query` | string | No | Optional case-insensitive filter matched against title, ID, or introduction. |
| `tag` | string | No | Optional tag filter (e.g. Research, Open-Source, Release). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
    {
      "author": "QwenTeam",
      "date": "2025-12-23T05:08:30.000Z",
      "html_link": "https://docs.qwenlm.ai/qwen-image-edit-2511/index.html",
      "id": "qwen-image-edit-2511",
      "introduction": "We are excited to introduce Qwen-Image-Edit-2511, an enhanced version over Qwen-Image-Edit-2509, featuring multiple improvements—including notably better con...",
      "read_time": 14,
      "tags": [
        "Open-Source"
      ],
      "title": "Qwen-Image-Edit-2511: Improve Consistency",
      "word_count": 2878
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://qwen.ai/api/page_config?code=research.research-list&lang=en",
  "total": 60
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of articles matching the search criteria across all pages. |
| `items[].id` | Unique string identifier for the research post. |
| `items[].title` | Headline title of the article or model release. |
| `items[].date` | Publication date and time formatted as an ISO 8601 UTC timestamp. |
| `items[].html_link` | Full web URL to the published article on docs.qwenlm.ai. |
| `items[].read_time` | Estimated reading duration in minutes. |
| `items[].word_count` | Total word count of the publication text. |
| `items[].tags[]` | Category tag assigned to the article, such as 'Research', 'Open-Source', or 'Release'. |

### Notes

- Pagination is configured using zero-based `offset` and `limit`, where `limit` defaults to 20 and can reach a maximum of 100.
- The optional `query` parameter executes a case-insensitive search across post titles, IDs, and introduction text.
- Article identifiers retrieved from `items[].id` can be used directly with [qwen/get-research-article](get-research-article.md) to fetch full post bodies.
- Data comes from Qwen AI Models & Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qwen/list-research.json`](../../../catalog/models/qwen/list-research.json) · Store page: https://www.sandbase.ai/model/qwen/list-research
