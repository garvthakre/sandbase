# Apple Support Article Search API: pricing, parameters and code examples

`support-apple/search` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find an article_id (numeric docid) for `article` or `tech_specs`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/search", "query": "iphone fast charging"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/search', {'query': 'iphone fast charging'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/search", {
  "query": "iphone fast charging"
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
	result, err := c.Run(ctx, "support-apple/search", sandbase.Params{
		"query": "iphone fast charging",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based result page; the site serves at most 5 pages of 15.  |
| `query` | string | yes | Free-text search query.  |
| `locale` | string |  | Site locale in path form (en-us, en-gb, de-de). Converted to the search API's en_US form. Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `doctype` | string |  | Result type filter as the site names it: support-articles (knowledge base), DOCUMENTATIONS (user guides), DISCUSSIONS (community threads).  |
| `product` | string |  | Optional product family code from the site's filter panel, e.g. PF9 iPhone, PF22 iPad, PF28 Apple Watch, PF1 Mac desktops, PF2 Mac notebooks, PF10 Apple TV. Pattern: ^PF[0-9]{1,3}$.  |
| `include_archived` | boolean |  | Include archived articles.  |

## Details

This endpoint searches the Apple Support knowledge base across support articles, user guide documentation, and community discussion threads. It accepts a free-text search query along with optional filters for document type, product family, regional locale, and page number. Each response returns up to 15 matching items containing document titles, summaries, publication dates, and article identifiers.

### Use cases

- Looking up numeric article IDs required to fetch full content or technical specifications.
- Finding troubleshooting articles isolated to a specific product family such as iPhone or Mac notebooks.
- Locating localized Apple Support documentation and URLs across different regional site locales.
- Filtering knowledge base queries to include or exclude community discussion threads and archived articles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone fast charging"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doctype` | string | No | Result type filter as the site names it: support-articles (knowledge base), DOCUMENTATIONS (user guides), DISCUSSIONS (community threads). |
| `include_archived` | boolean | No | Include archived articles. |
| `locale` | string | No | Site locale in path form (en-us, en-gb, de-de). Converted to the search API's en_US form. Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `page` | number | No | 1-based result page; the site serves at most 5 pages of 15. |
| `product` | string | No | Optional product family code from the site's filter panel, e.g. PF9 iPhone, PF22 iPad, PF28 Apple Watch, PF1 Mac desktops, PF2 Mac notebooks, PF10 Apple TV. Pattern: ^PF[0-9]{1,3}$. |
| `query` | string | Yes | Free-text search query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "locale": "en_US",
  "next_page": 2,
  "observed_at_ms": 1798474318709,
  "page": 1,
  "per_page": 15,
  "query": "iphone fast charging",
  "results": [
    {
      "article_id": "102574",
      "categories": [
        "productcategory/PF9/PL133/504266"
      ],
      "description": "Find out what you need to fast charge your iPhone.",
      "docid": "102574",
      "kind": "article",
      "last_modified": "Oct 22, 2026",
      "published_at": "2026-10-22T18:29:12.012Z",
      "title": "Fast charge your iPhone",
      "url": "https://support.apple.com/en-us/102574"
    }
  ],
  "source_url": "https://support.apple.com/kb/index?page=ajax&locale=en_US&query=iphone+fast+charging&product=&doctype=&currentPage=1&includeArchived=false&requestid=",
  "total_results": 7483
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].article_id` | The unique numeric identifier string for the document. |
| `results[].title` | The title or headline of the support document. |
| `results[].description` | A short summary or excerpt of the document's content. |
| `results[].url` | The direct web URL to the document on the Apple Support site. |
| `results[].published_at` | The publication date and time formatted as an ISO 8601 UTC string. |
| `results[].last_modified` | The human-readable calendar date when the document was last updated. |
| `results[].categories[]` | Internal taxonomy and product hierarchy tags associated with the document. |
| `total_results` | The total count of matching documents found for the search query. |
| `next_page` | The 1-based index of the following page of results, or null if no further pages are available. |

### Notes

- Results are paginated at 15 items per page and capped at a maximum of 5 pages (75 results total).
- Product filters accept codes formatted as `PF` followed by numbers, such as `PF9` for iPhone, `PF22` for iPad, or `PF2` for Mac notebooks.
- Results can be restricted using `doctype` to `support-articles` (knowledge base), `DOCUMENTATIONS` (user guides), or `DISCUSSIONS` (community threads).
- Use the returned `article_id` to retrieve full document contents via [support-apple/article](article.md) or hardware details via [support-apple/tech-specs](tech-specs.md).
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/search.json`](../../../catalog/models/support-apple/search.json) · Store page: https://www.sandbase.ai/model/support-apple/search
