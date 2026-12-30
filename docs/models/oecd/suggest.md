# OECD data and publications Suggest API: pricing, parameters and code examples

`oecd/suggest` · data API · OECD data and publications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-and-publications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oecd%2Fsuggest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To expand a partial topic into the phrases oecd.org knows, or to jump straight to a prominent publication.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsuggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsuggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oecd/suggest", "query": "steel exp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oecd/suggest', {'query': 'steel exp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oecd/suggest", {
  "query": "steel exp"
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
	result, err := c.Run(ctx, "oecd/suggest", sandbase.Params{
		"query": "steel exp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oecd/suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Partial query, for example `steel exp`.  |

## Details

This API provides type-ahead search suggestions and publication quick links from oecd.org based on a partial text query. It takes a single string input and returns completed search phrases along with matching publications and direct URLs.

### Use cases

- Build an autocomplete search bar for applications querying OECD reports and policy papers.
- Direct users directly to relevant OECD publications without requiring a full search results page.
- Discover standard phrasing and keywords used across OECD content for a specific economic topic.
- Validate user inputs against recognized OECD topics prior to executing full document queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oecd/suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "steel exp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Partial query, for example `steel exp`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475040040,
  "query": "steel exp",
  "quick_links": [
    {
      "content_type": "Working paper",
      "id": "038617c0ab43a00a14e219a0cc415ff9c8a9e163d5a826f99c768c973797e2f4",
      "title": "The structure of steel exports: Changes in specialisation and the role of innovation",
      "url": "https://www.oecd.org/en/publications/the-structure-of-steel-exports_5jrxfmstf0xt-en.html"
    }
  ],
  "source_url": "https://api.oecd.org/webcms/search/auto-complete?searchTerm=steel+exp&siteName=oecd",
  "suggestions": [
    "steel expand access"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds recorded when the response was generated. |
| `query` | The search term submitted in the request. |
| `quick_links[]` | Array of specific publication records that match the query fragment. |
| `quick_links[].content_type` | Document classification, such as 'Working paper' or 'Report'. |
| `quick_links[].id` | Unique hex identifier for the publication. |
| `quick_links[].title` | Title of the matched publication. |
| `quick_links[].url` | Direct URL to the publication page on the OECD website. |
| `source_url` | Upstream OECD auto-complete endpoint URL used to fulfill the request. |
| `suggestions[]` | List of recommended query phrase completions matching the input fragment. |

### Notes

- The query parameter accepts incomplete phrases and keywords without special wildcards.
- To execute full keyword searches across documents rather than receiving autocomplete recommendations, use [oecd/search-publications](search-publications.md).
- This endpoint returns a small fixed set of immediate suggestions and quick links; it does not support offset-based pagination.
- Data comes from OECD data and publications and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oecd/suggest.json`](../../../catalog/models/oecd/suggest.json) · Store page: https://www.sandbase.ai/model/oecd/suggest
