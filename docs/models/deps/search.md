# deps.dev Package Search API: pricing, parameters and code examples

`deps/search` · data API · deps.dev · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deps-dev.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=deps%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a package or repository by name or keyword across npm, PyPI, Go, Maven, Cargo, NuGet and RubyGems before calling `package`, `version` or `dependents`; api.deps.dev has no text search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=deps%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "deps/search", "query": "puppeteer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('deps/search', {'query': 'puppeteer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("deps/search", {
  "query": "puppeteer"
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
	result, err := c.Run(ctx, "deps/search", sandbase.Params{
		"query": "puppeteer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/deps/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | Restrict to `PACKAGE` or `PROJECT` results.  |
| `query` | string | yes | Search text, e.g. `puppeteer` or `http client`.  |
| `cursor` | string |  | `next_cursor` from a previous page (the 0-based page number).  |
| `system` | string |  | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case).  |

## Details

The deps.dev Search API returns indexed open-source packages and projects matching a keyword search across multiple package ecosystems. It requires a text query and accepts optional filters for result kind, package ecosystem, and pagination cursor. Results provide basic package identifiers, default versions, and creation timestamps.

### Use cases

- Discover package names and ecosystems for a keyword before looking up metadata with [deps/package](package.md).
- Find matching packages across npm, PyPI, Cargo, Go, Maven, NuGet, and RubyGems with a single query.
- Resolve a library name to its exact system and default version before retrieving dependency trees using [deps/dependencies](dependencies.md).
- Locate code repository projects indexed by deps.dev using keyword matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/deps/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "puppeteer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from a previous page (the 0-based page number). |
| `kind` | string | No | Restrict to `PACKAGE` or `PROJECT` results. |
| `query` | string | Yes | Search text, e.g. `puppeteer` or `http client`. |
| `system` | string | No | Ecosystem: npm, pypi, go, maven, cargo, nuget or rubygems (either case). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "kind": null,
  "next_cursor": "1",
  "observed_at_ms": 1798475312850,
  "page": 0,
  "per_page": 20,
  "query": "puppeteer",
  "result_count": 20,
  "results": [
    {
      "created_at": 1797503438,
      "default_version": "26.3.0",
      "kind": "PACKAGE",
      "name": "puppeteer",
      "project_type": null,
      "system": "NPM",
      "url": "https://deps.dev/npm/puppeteer"
    }
  ],
  "source_url": "https://deps.dev/_/search?q=puppeteer&page=0&perPage=20",
  "system": null,
  "total_capped": true,
  "total_matches": 1000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | The cursor string representing the zero-based page index to provide in subsequent requests to retrieve the next page of results. |
| `page` | The zero-based index of the current page returned. |
| `per_page` | The maximum number of results returned per page, fixed at 20. |
| `total_matches` | The estimated total count of matching results, capped at 1000 by the search index. |
| `total_capped` | A boolean indicating whether total_matches reached the maximum limit of 1000. |
| `results[].name` | The registered name of the package or project. |
| `results[].system` | The package ecosystem, such as NPM, RUBYGEMS, or CARGO. |
| `results[].kind` | The type of search result, indicating either PACKAGE or PROJECT. |
| `results[].default_version` | The default or most recent release version string for the package. |
| `results[].created_at` | The Unix timestamp in seconds when the package or project was first created. |

### Notes

- Pagination uses the `cursor` parameter, which expects the string value returned in `next_cursor` from the previous page.
- Total search matches are capped at a maximum of 1000 items as indicated by `total_capped`.
- Ecosystem filtering via `system` accepts case-insensitive values for npm, pypi, go, maven, cargo, nuget, and rubygems.
- Use package names and systems discovered here to query detailed metadata via [deps/package](package.md) or [deps/version](version.md).
- Data comes from deps.dev and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/deps/search.json`](../../../catalog/models/deps/search.json) · Store page: https://www.sandbase.ai/model/deps/search
