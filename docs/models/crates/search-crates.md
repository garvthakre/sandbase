# crates.io Search Crates API: pricing, parameters and code examples

`crates/search-crates` · data API · crates.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crates-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crates%2Fsearch-crates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Rust crates by words, category, keyword or owner before looking one up with `get_crate`; or list the most downloaded crates in a category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fsearch-crates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crates%2Fsearch-crates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crates/search-crates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crates/search-crates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crates/search-crates", {});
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
	result, err := c.Run(ctx, "crates/search-crates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crates/search-crates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Default `relevance` with a `query`, `recent-downloads` otherwise.  |
| `names` | array |  | Exact crate names to fetch listing records for in one call (the API's `ids[]`).  |
| `query` | string |  | Full-text search over names, descriptions, keywords and readmes.  |
| `cursor` | string |  | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$.  |
| `letter` | string |  | Crates whose name starts with this letter. Pattern: ^[A-Za-z]$.  |
| `keyword` | string |  | Exact keyword (`serde`, `cli`).  |
| `team_id` | number |  | Crates owned by this crates.io team id (`get_owners`).  |
| `user_id` | number |  | Crates owned by this crates.io user id (`get_owners` / `get_user`).  |
| `category` | string |  | Category slug (`encoding`, `no-std::no-alloc`); see `list_categories`. Pattern: ^[a-z0-9:_-]+$.  |
| `per_page` | number |  | Per page.  |

## Details

This API queries crates.io to search and list Rust packages by text query, category, keyword, owner, or first letter. It returns an array of crate records with version details, download statistics, repository links, and pagination metadata. All search and filter parameters are optional.

### Use cases

- Search for libraries matching specific keywords or descriptions prior to retrieving full details via crates/get-crate.
- List the most downloaded Rust crates within a specific category slug.
- Retrieve summary listing metadata for a batch of specific crate names in a single request.
- Find all crates owned by a specific crates.io user or team ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crates/search-crates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug (`encoding`, `no-std::no-alloc`); see `list_categories`. Pattern: ^[a-z0-9:_-]+$. |
| `cursor` | string | No | `next_cursor` from a previous page (the page number). Pattern: ^[0-9]+$. |
| `keyword` | string | No | Exact keyword (`serde`, `cli`). |
| `letter` | string | No | Crates whose name starts with this letter. Pattern: ^[A-Za-z]$. |
| `names` | array<string> | No | Exact crate names to fetch listing records for in one call (the API's `ids[]`). |
| `per_page` | number | No | Per page. |
| `query` | string | No | Full-text search over names, descriptions, keywords and readmes. |
| `sort` | string | No | Default `relevance` with a `query`, `recent-downloads` otherwise. |
| `team_id` | number | No | Crates owned by this crates.io team id (`get_owners`). |
| `user_id` | number | No | Crates owned by this crates.io user id (`get_owners` / `get_user`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "crates": [
    {
      "crate_url": "https://crates.io/crates/syn",
      "created_at": "2016-09-07T15:22:40.491981Z",
      "default_version": "3.0.12",
      "description": "Parser for Rust source code",
      "documentation": "https://docs.rs/syn",
      "downloads": 3733447872,
      "exact_match": false,
      "homepage": null,
      "max_stable_version": "3.0.12",
      "max_version": "3.0.12",
      "name": "syn",
      "newest_version": "3.0.12",
      "num_versions": 365,
      "recent_downloads": 1220700878,
      "repository": "https://github.com/dtolnay/syn",
      "trustpub_only": false,
      "updated_at": "2026-12-28T01:22:05.538805Z",
      "yanked": false
    }
  ],
  "filters": {
    "category": null,
    "keyword": null,
    "letter": null,
    "names": null,
    "team_id": null,
    "user_id": null
  },
  "observed_at_ms": 1798475276263,
  "page": 1,
  "per_page": 10,
  "query": null,
  "sort": "recent-downloads",
  "source_url": "https://crates.io/api/v1/crates?sort=recent-downloads&page=1&per_page=10",
  "total": 428859
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crates[].name` | The unique package identifier registered on crates.io. |
| `crates[].description` | The short text summary of the package provided by the authors. |
| `crates[].default_version` | The current default semantic version string for the crate. |
| `crates[].downloads` | Total cumulative download count across all published versions. |
| `crates[].recent_downloads` | Total download count over the recent tracking window (typically the last 90 days). |
| `crates[].num_versions` | Total number of versions published for the crate. |
| `crates[].repository` | URL to the source code repository, or null if not provided. |
| `crates[].created_at` | ISO 8601 UTC timestamp when the crate was first published. |
| `page` | The current 1-indexed page number of results. |
| `total` | Total count of matching crates across all pages for the query. |

### Notes

- Pagination uses `per_page` to set page size and `cursor` (as the page number string) to fetch subsequent pages.
- Results sorted by relevance are restricted by crates.io to the first 1,000 items; deeper pages will be rejected.
- Category slugs must match valid patterns from [crates/list-categories](list-categories.md), while owner filters accept IDs from [crates/get-owners](get-owners.md) or [crates/get-user](get-user.md).
- Data comes from crates.io and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crates/search-crates.json`](../../../catalog/models/crates/search-crates.json) · Store page: https://www.sandbase.ai/model/crates/search-crates
