# Package Registry Software Search API: pricing, parameters and code examples

`package-registry/search` · data API · Package Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/package-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=package-registry%2Fsearch#inspect)

**Price:** $0.016791 per run in this example (actual price may vary) · **Modes:** sync

Search software packages across registries such as crates, rubygems, hex, and open_vsx using keywords and optional category filters.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.016791 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.016791)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "package-registry/search", "registry": "crates", "keyword": "http"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('package-registry/search', {'registry': 'crates', 'keyword': 'http'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("package-registry/search", {
  "registry": "crates",
  "keyword": "http"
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
	result, err := c.Run(ctx, "package-registry/search", sandbase.Params{
		"registry": "crates",
		"keyword": "http",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/package-registry/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order of the results: downloads for all-time downloads (default; rubygems only takes relevance), relevance (not hex), changed (not rubygems), recent_downloads for the last 90 days and newest (crates and hex only),…  |
| `keyword` | string | yes | Search words such as http or json, up to 100 characters.  |
| `category` | string |  | Only one category: a slug such as web-programming for crates, or a name such as Themes or Programming Languages for open_vsx. Other registries do not take it.  |
| `registry` | string | yes | Registry to search: crates for Rust, rubygems for Ruby, hex for Elixir and Erlang, or open_vsx for VS Code compatible extensions.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

This endpoint returns matching software packages from a selected package registry. Requests require a target registry and search keyword, with optional parameters for categories and sorting. Results include package details, download counts, and repository links.

### Use cases

- Find Rust crates related to HTTP handling and network protocols.
- Identify popular VS Code extensions within specific categories.
- Locate Ruby gems matching search terms ordered by relevance.
- Inspect recent download counts for Elixir packages on Hex.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/package-registry/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registry": "crates", "keyword": "http"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `registry` | string | Yes | Registry to search: crates for Rust, rubygems for Ruby, hex for Elixir and Erlang, or open_vsx for VS Code compatible extensions. |
| `keyword` | string | Yes | Search words such as http or json, up to 100 characters. |
| `category` | string | No | Only one category: a slug such as web-programming for crates, or a name such as Themes or Programming Languages for open_vsx. Other registries do not take it. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |
| `sort` | string | No | Order of the results: downloads for all-time downloads (default; rubygems only takes relevance), relevance (not hex), changed (not rubygems), recent_downloads for the last 90 days and newest (crates and hex only), rating (open_vsx only) or name (crates only). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search",
  "count": 20,
  "next_page_token": "pt1.CH1cPT5y4bIqRF1R9bLsiWvBRWvaY5YlSje5oQpJBlRKtqSZ1f69OrF5yaODGHvnKYV8Q5oaku3T7REOcIkyQH7QUNgTg_YomYCtCODIluvXh3b670RXtgQpn-owdrntuKCGt3Uxrzu7TFWsl53HtYYf9...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "package_registry",
  "results": [
    {
      "attribution": "Rust crate metadata from crates.io API (https://crates.io/api/v1/), accessed within official <=1 req/s crawler policy with persistent local caching.",
      "collected_at": "2026-12-27T14:54:15+00:00",
      "created_at": "2015-08-07T19:04:18+00:00",
      "description": "A JSON serialization file format",
      "documentation_url": "https://docs.rs/serde_json",
      "downloads_90d_count": 581480141,
      "downloads_count": 1936460441,
      "license": "Public-Registry-Metadata",
      "name": "serde_json",
      "newest_version": "1.0.157",
      "platform": "package_registry",
      "rank": 1,
      "repository_url": "https://github.com/serde-rs/json",
      "source": "crates",
      "stable_version": "1.0.157",
      "updated_at": "2026-12-07T03:08:15+00:00",
      "url": "https://crates.io/crates/serde_json",
      "version": "1.0.157",
      "version_count": 189
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].name` | Name of the package. |
| `results[].description` | Summary text describing the package. |
| `results[].version` | Current version identifier of the package. |
| `results[].downloads_count` | Total count of downloads recorded across all time. |
| `results[].downloads_90d_count` | Total count of downloads recorded over the last 90 days. |
| `results[].repository_url` | Web address pointing to the package source repository. |
| `results[].source` | Identifier of the registry where the package originates. |
| `next_page_token` | Token to pass into page_token to retrieve the subsequent set of 20 results. |

### Notes

- Responses return 20 items per page; provide the next_page_token value as page_token to fetch the next page.
- The category parameter applies only to the crates and open_vsx registries.
- Sort options depend on the target registry; rubygems accepts only relevance ordering, while open_vsx alone supports rating.

### Pricing

$0.016791 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/package-registry/search.json`](../../../catalog/models/package-registry/search.json) · Store page: https://www.sandbase.ai/model/package-registry/search
