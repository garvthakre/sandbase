# Krea AI Video & Image Studio Documentation Search API: pricing, parameters and code examples

`krea/search-docs` · data API · Krea AI Video & Image Studio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/krea-ai-video-image-studio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=krea%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Krea AI feature guides, model endpoints, or developer API docs matching a keyword or topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=krea%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "krea/search-docs", "query": "video"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('krea/search-docs', {'query': 'video'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("krea/search-docs", {
  "query": "video"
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
	result, err := c.Run(ctx, "krea/search-docs", sandbase.Params{
		"query": "video",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/krea/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum search results to return (default 10).  |
| `query` | string | yes | Search query (e.g. 'video', 'seedance', 'webhooks', 'flux').  |

## Details

This API searches Krea's documentation, guides, and developer model API references. It accepts a search query string along with an optional result limit and returns matching documentation entries with text snippets and relevance scores.

### Use cases

- Locating API endpoint documentation for specific video and image models.
- Searching for integration guides covering topics such as webhooks and authentication.
- Discovering feature walkthroughs and user guides for Krea studio tools.
- Retrieving documentation paths to look up complete article contents programmatically.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/krea/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "video"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum search results to return (default 10). |
| `query` | string | Yes | Search query (e.g. 'video', 'seedance', 'webhooks', 'flux'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "path": "/user-guide/features/video",
      "score": 0.9097,
      "snippet": "<iframe src=\"https://app-uploads.krea.ai/public/266b3bf8-6e3a-4c0c-87d1-d6b52885aa1f-video.mp4\" width=\"100%\" style={{ aspectRatio:\"16/9\" }} /> There are thre...",
      "title": "Video generation",
      "url": "https://www.krea.ai/docs/user-guide/features/video"
    }
  ],
  "query": "video",
  "returned": 10,
  "total_matched": 10,
  "url": "https://www.krea.ai/docs/.well-known/search?q=video"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of documentation search results matching the query. |
| `items[].title` | Title of the matched documentation article or endpoint reference. |
| `items[].path` | Relative path of the document within the Krea documentation site. |
| `items[].url` | Full web URL to the documentation page. |
| `items[].score` | Relevance score of the match represented as a floating-point number. |
| `items[].snippet` | Excerpt from the document containing the query context and matched terms. |
| `query` | Search term submitted in the request. |
| `returned` | Number of items returned in the current response. |
| `total_matched` | Total count of documentation records matching the search query. |
| `url` | Full search endpoint URL including query parameters. |

### Notes

- The limit parameter controls the maximum number of returned items and defaults to 10.
- Matches are ordered by relevance according to the score field.
- Use paths discovered in items[].path with [krea/get-doc](get-doc.md) to retrieve full article content.
- Data comes from Krea AI Video & Image Studio and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/krea/search-docs.json`](../../../catalog/models/krea/search-docs.json) · Store page: https://www.sandbase.ai/model/krea/search-docs
