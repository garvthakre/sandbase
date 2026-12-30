# OECD data and publications Search Publications API: pricing, parameters and code examples

`oecd/search-publications` · data API · OECD data and publications · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-and-publications.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=oecd%2Fsearch-publications#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For OECD analysis and publications rather than statistics: steel excess capacity reports, Steel Outlook editions, trade policy notes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsearch-publications#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=oecd%2Fsearch-publications#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "oecd/search-publications", "query": "7210"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('oecd/search-publications', {'query': '7210'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("oecd/search-publications", {
  "query": "7210"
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
	result, err := c.Run(ctx, "oecd/search-publications", sandbase.Params{
		"query": "7210",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/oecd/search-publications` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search terms.  |
| `facets` | array |  | Tag ids from a previous result's `facets[].tags[].id`, for example `oecd-content-types:publications/reports` or `oecd-languages:en`.  |
| `language` | string |  | Interface language.  |
| `page_size` | number |  | Page size.  |
| `max_publication_year` | number |  | Max publication year.  |
| `min_publication_year` | number |  | Min publication year.  |

## Details

This API searches OECD publications, reports, policy papers, working papers, and news articles across oecd.org. It returns matching document metadata alongside faceted category counts for narrowing down search results. Requests accept a text search query, year limits, language codes, pagination settings, and facet tag identifiers.

### Use cases

- Finding specific annual reports such as the OECD Steel Outlook or Economic Outlook.
- Searching for working papers and policy notes on specific trade or environmental topics.
- Filtering OECD publications within a defined range of publication years.
- Retrieving report summaries, titles, and publication links filtered by content type tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/oecd/search-publications" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "7210"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facets` | array<string> | No | Tag ids from a previous result's `facets[].tags[].id`, for example `oecd-content-types:publications/reports` or `oecd-languages:en`. |
| `language` | string | No | Interface language. |
| `max_publication_year` | number | No | Max publication year. |
| `min_publication_year` | number | No | Min publication year. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Search terms. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facets": [],
  "facets_applied": [],
  "language": "en",
  "max_publication_year": null,
  "min_publication_year": null,
  "next_page": null,
  "observed_at_ms": 1798475038980,
  "page": 1,
  "page_size": 10,
  "query": "7210",
  "results": [],
  "returned": 0,
  "source_url": "https://api.oecd.org/webcms/search/faceted-search?siteName=oecd&searchTerm=7210&interfaceLanguage=en&orderBy=mostRelevant&pageSize=10&page=1",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results` | List of publication records and web content items matching the search criteria. |
| `facets` | List of available category groups and tags with item counts for refining the search. |
| `facets_applied` | List of facet tag identifiers currently active on the search query. |
| `total` | Total number of documents matching the search criteria across all pages. |
| `returned` | Count of result items included in the current response page. |
| `page` | Current page number of the returned results. |
| `page_size` | Number of results requested per page. |
| `next_page` | Page number for the subsequent batch of results, or null if no further pages exist. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds recording when the search was executed. |
| `source_url` | Upstream OECD search URL generated for the query. |

### Notes

- Narrow results by passing tag strings from `facets[].tags[].id` into the `facets` request array, such as `oecd-content-types:publications/reports`.
- Pagination is controlled using `page` and `page_size`; if there are no more results, `next_page` is null.
- When a query yields no results, `total` and `returned` are 0, and `results` is an empty array.
- To find statistical time series datasets rather than analytical reports, use [oecd/search-datasets](search-datasets.md).
- Data comes from OECD data and publications and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/oecd/search-publications.json`](../../../catalog/models/oecd/search-publications.json) · Store page: https://www.sandbase.ai/model/oecd/search-publications
