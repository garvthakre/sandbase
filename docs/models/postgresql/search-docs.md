# PostgreSQL Documentation Search API: pricing, parameters and code examples

`postgresql/search-docs` · data API · PostgreSQL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/postgresql.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=postgresql%2Fsearch-docs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To find relevant PostgreSQL SQL reference pages, configuration parameters, or administration docs by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Fsearch-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Fsearch-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "postgresql/search-docs", "query": "vacuum"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('postgresql/search-docs', {'query': 'vacuum'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("postgresql/search-docs", {
  "query": "vacuum"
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
	result, err := c.Run(ctx, "postgresql/search-docs", sandbase.Params{
		"query": "vacuum",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/postgresql/search-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based search results page number (default 1).  |
| `limit` | number |  | Maximum results to return from the page (default 20).  |
| `query` | string | yes | Search query string (e.g. 'vacuum', 'make INDEX', 'pg_stat_activity').  |
| `version` | string |  | PostgreSQL docs version ('current', 'devel', or major version like '17').  |

## Details

The PostgreSQL Search Docs API queries the official PostgreSQL documentation for a specific keyword or phrase across designated documentation releases. It requires a search query and accepts optional parameters for release version, page number, and result count limit. It returns matching document titles, URLs, ranked positions, and text snippets.

### Use cases

- Look up syntax and arguments for specific SQL commands like VACUUM or CREATE INDEX.
- Find configuration parameter descriptions and default values within server administration docs.
- Retrieve version-specific documentation links to surface inside developer tools or IDE extensions.
- Resolve database error terms or internal function names to their official reference chapters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/postgresql/search-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "vacuum"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum results to return from the page (default 20). |
| `page` | number | No | 1-based search results page number (default 1). |
| `query` | string | Yes | Search query string (e.g. 'vacuum', 'make INDEX', 'pg_stat_activity'). |
| `version` | string | No | PostgreSQL docs version ('current', 'devel', or major version like '17'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next_page": true,
  "page": 1,
  "query": "vacuum",
  "results": [
    {
      "rank": 1,
      "score": null,
      "snippet": "... Vacuuming Prev Up Chapter 24. Routine Database Maintenance Tasks Home Next 24.1. Routine Vacuuming 24.1.1. Vacuuming ...",
      "title": "PostgreSQL: Documentation: 19: 24.1. Routine Vacuuming",
      "url": "https://www.postgresql.org/docs/current/routine-vacuuming.html"
    }
  ],
  "version": "current"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of results returned on the current page. |
| `has_next_page` | Boolean flag indicating whether additional pages of search results are available. |
| `page` | The current 1-based page number of the returned search results. |
| `query` | The search keyword or phrase submitted in the request. |
| `version` | The documentation version searched, such as 'current', 'devel', or a major release number. |
| `results[].rank` | The 1-based ordinal position of the item within the search results. |
| `results[].score` | The relevance score assigned to the match, represented as a float or null. |
| `results[].snippet` | An excerpt from the documentation page displaying matching text context. |
| `results[].title` | The full title of the matching PostgreSQL documentation page. |
| `results[].url` | The absolute HTTPS URL to the documentation page on postgresql.org. |

### Notes

- Results are paginated using 1-based indexing via the 'page' parameter, returning up to the number of items set in 'limit' (default is 20).
- The 'version' parameter accepts release labels such as 'current', 'devel', or specific major version numbers like '17'.
- URLs retrieved from results can be fetched in full using the [postgresql/get-doc-page](get-doc-page.md) API.
- Data comes from PostgreSQL and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/postgresql/search-docs.json`](../../../catalog/models/postgresql/search-docs.json) · Store page: https://www.sandbase.ai/model/postgresql/search-docs
