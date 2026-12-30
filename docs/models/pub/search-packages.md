# pub.dev Search Packages API: pricing, parameters and code examples

`pub/search-packages` · data API · pub.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pub-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pub%2Fsearch-packages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Dart or Flutter packages by keyword, topic, or sort order before fetching details with get_package.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fsearch-packages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pub%2Fsearch-packages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pub/search-packages", "query": "http"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pub/search-packages', {'query': 'http'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pub/search-packages", {
  "query": "http"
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
	result, err := c.Run(ctx, "pub/search-packages", sandbase.Params{
		"query": "http",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pub/search-packages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based results page number.  |
| `sort` | string |  | Optional sort order.  |
| `query` | string | yes | Search query (supports pub.dev search syntax such as 'http', 'sdk:flutter', or 'topic:network').  |

## Details

The pub.dev Search Packages API returns a paginated list of Dart and Flutter packages matching specified search criteria. It requires a query string and accepts optional parameters for result sorting and 1-based page numbers. This endpoint is used to discover package identifiers before retrieving detailed package metadata.

### Use cases

- Find Flutter-compatible libraries using platform filters like 'sdk:flutter'.
- Identify top-ranked Dart packages sorted by popularity, likes, downloads, or pub points.
- Retrieve package names matching a keyword to look up further details using pub/get-package.
- Implement package search and autocompletion features inside developer tools and IDEs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pub/search-packages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "http"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based results page number. |
| `query` | string | Yes | Search query (supports pub.dev search syntax such as 'http', 'sdk:flutter', or 'topic:network'). |
| `sort` | string | No | Optional sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_next": true,
  "next_page": 2,
  "packages": [
    {
      "name": "http",
      "url": "https://pub.dev/packages/http"
    }
  ],
  "page": 1,
  "query": "http",
  "sort": null,
  "source_url": "https://pub.dev/api/search?q=http"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `has_next` | Boolean indicating whether another page of search results is available. |
| `next_page` | The 1-based page number for the next page of results, or null if on the last page. |
| `packages[]` | List of package search result matches returned for the current page. |
| `packages[].name` | The unique package identifier string on pub.dev. |
| `packages[].url` | The web URL to the package listing page on pub.dev. |
| `page` | The current 1-based page number of the search results. |
| `query` | The search query string executed against the package repository. |
| `sort` | The sort order applied to the search results, or null if the default ranking is used. |
| `source_url` | The upstream pub.dev API URL called to generate the search results. |

### Notes

- Pagination is 1-based and controlled via the 'page' parameter; use 'has_next' and 'next_page' to navigate results.
- The 'query' parameter supports pub.dev search qualifiers, such as 'sdk:flutter' and 'topic:network'.
- Supported 'sort' options include 'top', 'text', 'created', 'updated', 'popularity', 'like', 'points', and 'downloads'.
- Use package names found in 'packages[].name' with [pub/get-package](get-package.md) to inspect complete package metadata.
- Data comes from pub.dev and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pub/search-packages.json`](../../../catalog/models/pub/search-packages.json) · Store page: https://www.sandbase.ai/model/pub/search-packages
