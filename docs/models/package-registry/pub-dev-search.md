# Package Registry Dart and Flutter Search API: pricing, parameters and code examples

`package-registry/pub-dev-search` · data API · Package Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/package-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=package-registry%2Fpub-dev-search#inspect)

**Price:** $0.006 per run in this example (actual price may vary) · **Modes:** sync

Search for Dart and Flutter packages matching a keyword query. Returns package names, direct links, and registry rankings.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.006 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.006)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fpub-dev-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=package-registry%2Fpub-dev-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "package-registry/pub-dev-search", "keyword": "camera"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('package-registry/pub-dev-search', {'keyword': 'camera'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("package-registry/pub-dev-search", {
  "keyword": "camera"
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
	result, err := c.Run(ctx, "package-registry/pub-dev-search", sandbase.Params{
		"keyword": "camera",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/package-registry/pub-dev-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Search word such as camera or http, up to 100 characters. English words work best.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

Search pub.dev for Dart and Flutter packages matching a search keyword. Each response provides up to 10 packages with their names, direct links, and search rankings. Pass the package name to a detail endpoint to retrieve version numbers, scores, and dependencies.

### Use cases

- Find relevant Flutter libraries for camera and image processing features.
- Check the search ranking of a specific Dart utility package across pub.dev.
- Discover alternative packages when evaluating third-party dependencies for an application.
- Populate automated dependency search tools with package names and URLs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/package-registry/pub-dev-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "camera"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search word such as camera or http, up to 100 characters. English words work best. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "pub_dev_search",
  "count": 10,
  "next_page_token": "pt1.ai56QZ2V3ihcJS5WhMHZ3kJOpL_Dj3plBkPZLWEArJDu5zNJ3ofAx64dAmjOwL3gR81INz2DDi0BSzN3ELA8fTANAsqufow6jE_DGFsRv0nOdRyqJ79cx_JHNPiX5_qUVB408z5piaAl-FW7GzgMXz2tb...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "package_registry",
  "results": [
    {
      "attribution": "Dart and Flutter package metadata and scores from pub.dev API (https://pub.dev/api/).",
      "collected_at": "2026-12-27T14:54:17+00:00",
      "license": "Public-Registry-Metadata",
      "name": "camera",
      "platform": "package_registry",
      "rank": 1,
      "source": "pub_dev",
      "url": "https://pub.dev/packages/camera"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of package results returned in the current page. |
| `next_page_token` | The cursor token to pass in the subsequent request to retrieve the next page of results. |
| `pagination.has_more` | A boolean flag indicating whether additional pages of results are available. |
| `pagination.page` | The current page index of the search results. |
| `results[].name` | The identifier name of the Dart or Flutter package. |
| `results[].rank` | The numeric search result rank assigned to the package. |
| `results[].url` | The direct web link to the package on pub.dev. |
| `results[].attribution` | The attribution statement associated with the package metadata. |

### Notes

- Provide a search string in keyword up to 100 characters, preferably in English.
- Pagination yields 10 packages per page for up to 10 pages.
- To fetch the next page, pass next_page_token into page_token while keeping all other parameters unchanged.
- The final page of results does not include a next_page_token.

### Pricing

$0.006 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/package-registry/pub-dev-search.json`](../../../catalog/models/package-registry/pub-dev-search.json) · Store page: https://www.sandbase.ai/model/package-registry/pub-dev-search
