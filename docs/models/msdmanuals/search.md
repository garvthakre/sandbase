# MSD Manuals Keyword Search API: pricing, parameters and code examples

`msdmanuals/search` · data API · MSD Manuals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/msd-manuals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=msdmanuals%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find topics or other content by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=msdmanuals%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "msdmanuals/search", "query": "анемия"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('msdmanuals/search', {'query': 'анемия'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("msdmanuals/search", {
  "query": "анемия"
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
	result, err := c.Run(ctx, "msdmanuals/search", sandbase.Params{
		"query": "анемия",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/msdmanuals/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search words in the locale's language.  |
| `locale` | string |  | Locale.  |
| `edition` | string |  | Edition.  |
| `page_size` | number |  | Hits per page (the site uses 20).  |

## Details

This API performs full-text search across MSD Manuals content for a specified edition and locale, returning matching topics, tables, images, and quizzes sorted by relevance. It requires a text query and accepts optional parameters for edition, locale, page number, and page size.

### Use cases

- Search for medical topics and disease overviews using clinical keywords.
- Retrieve media assets such as tables and clinical images associated with a condition.
- Filter and explore search results categorized by section and template facets.
- Find specific topic identifiers to retrieve complete entry data with the topic endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/msdmanuals/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "анемия"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `edition` | string | No | Edition. |
| `locale` | string | No | Locale. |
| `page` | number | No | Page. |
| `page_size` | number | No | Hits per page (the site uses 20). |
| `query` | string | Yes | Search words in the locale's language. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "edition": "professional",
  "facets": {
    "sections": [],
    "templates": []
  },
  "hits": [],
  "locale": "en",
  "next_page": null,
  "observed_at_ms": 1798441660970,
  "page": 1,
  "page_size": 20,
  "query": "анемия",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search hits returned in the current response page. |
| `total` | The total number of matching items found across all pages. |
| `page` | The current page number of the search results. |
| `page_size` | The maximum number of hits requested per page. |
| `next_page` | The index of the next page of results, or null if no further pages exist. |
| `edition` | The MSD Manuals edition searched, such as 'professional'. |
| `locale` | The language and regional locale code applied to the search. |
| `hits` | An array of search result objects containing topic, table, quiz, or image metadata. |
| `facets.sections` | An array of aggregation counts broken down by manual sections. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search request was processed. |

### Notes

- Results are paginated using `page` and `page_size`, which defaults to 20 items per page.
- Queries in languages that do not match the selected `locale` will return an empty `hits` array and zero `total` results.
- When search hits return topic entries, follow up with [msdmanuals/get-topic](get-topic.md) using the topic identifier to fetch full content.
- Data comes from MSD Manuals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/msdmanuals/search.json`](../../../catalog/models/msdmanuals/search.json) · Store page: https://www.sandbase.ai/model/msdmanuals/search
