# MDN Web Docs Documentation Search API: pricing, parameters and code examples

`developer-mozilla/search` · data API · MDN Web Docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdn-web-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=developer-mozilla%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find the documentation page for a topic (WebSocket, proxy, CSP, an HTTP header...); pass a result's `slug` or `url` to get_document.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=developer-mozilla%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "developer-mozilla/search", "query": "api.WebSocketStream"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('developer-mozilla/search', {'query': 'api.WebSocketStream'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("developer-mozilla/search", {
  "query": "api.WebSocketStream"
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
	result, err := c.Run(ctx, "developer-mozilla/search", sandbase.Params{
		"query": "api.WebSocketStream",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/developer-mozilla/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1 to 10 (the site rejects anything higher). Ten results per page.  |
| `sort` | string |  | Ranking: by relevance (default) or by page popularity.  |
| `query` | string | yes | Search terms.  |
| `locale` | string |  | MDN content locale (the first path segment of a document URL). Defaults to en-US.  |

## Details

This API performs full-text searches across MDN Web Docs and returns matching documentation entries with metadata and keyword highlight snippets. It requires a search query string, with optional parameters to control the locale, pagination, and sorting mode.

### Use cases

- Locate the slug or URL for a specific web API or JavaScript method to fetch full documentation via developer-mozilla/get-document.
- Look up CSS properties, HTML elements, or HTTP headers based on exact keyword queries.
- Display matching MDN documentation excerpts with highlighted query matches inside a developer tool or IDE.
- Rank MDN documentation search results by page popularity rather than keyword relevance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/developer-mozilla/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "api.WebSocketStream"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | MDN content locale (the first path segment of a document URL). Defaults to en-US. |
| `page` | number | No | Result page, 1 to 10 (the site rejects anything higher). Ten results per page. |
| `query` | string | Yes | Search terms. |
| `sort` | string | No | Ranking: by relevance (default) or by page popularity. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "locale": "en-US",
  "next_page": 2,
  "observed_at_ms": 1798441304772,
  "page": 1,
  "page_size": 10,
  "query": "api.WebSocketStream",
  "results": [
    {
      "highlight_body": [
        "The <mark>Web</mark><mark>Socket</mark><mark>Stream</mark>() constructor creates a new\n<mark>Web</mark><mark>Socket</mark><mark>Stream</mark> object instance..."
      ],
      "highlight_title": [
        "<mark>Web</mark><mark>Socket</mark><mark>Stream</mark>: <mark>Web</mark><mark>Socket</mark><mark>Stream</mark>() constructor"
      ],
      "locale": "en-US",
      "mdn_url": "/en-US/docs/Web/API/WebSocketStream/WebSocketStream",
      "popularity": 0,
      "score": 103.976524,
      "slug": "Web/API/WebSocketStream/WebSocketStream",
      "summary": "The WebSocketStream() constructor creates a new\nWebSocketStream object instance.",
      "title": "WebSocketStream: WebSocketStream() constructor",
      "url": "https://developer.mozilla.org/en-US/docs/Web/API/WebSocketStream/WebSocketStream"
    }
  ],
  "sort": "relevance",
  "source_url": "https://developer.mozilla.org/api/v1/search?q=api.WebSocketStream&locale=en-US&page=1",
  "suggestions": [],
  "total": 7606,
  "total_relation": "eq"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search result items returned in the current page. |
| `total` | The total number of documents matching the search query across all pages. |
| `next_page` | The page number for the next page of results, or null if there are no further pages. |
| `results[].title` | The human-readable title of the matched MDN document. |
| `results[].slug` | The path identifier of the document relative to the locale, suitable for use in document retrieval endpoints. |
| `results[].url` | The canonical full HTTPS URL to the MDN documentation page. |
| `results[].summary` | A short introductory text summary of the documentation article. |
| `results[].score` | The numerical relevance score assigned to the document for the given search query. |
| `results[].popularity` | A normalized floating-point popularity score indicating relative traffic to the document. |
| `results[].highlight_body[]` | Text snippets from the document body containing query matches wrapped in HTML <mark> tags. |

### Notes

- Pagination is strictly limited to pages 1 through 10 with 10 results per page; requesting a page higher than 10 will fail.
- Pass a result's `slug` or `url` to [developer-mozilla/get-document](get-document.md) to retrieve the complete article content.
- Sorting can be configured using `relevance` (the default) or `popularity` via the `sort` parameter.
- Data comes from MDN Web Docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/developer-mozilla/search.json`](../../../catalog/models/developer-mozilla/search.json) · Store page: https://www.sandbase.ai/model/developer-mozilla/search
