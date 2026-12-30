# IEEE Xplore Search Articles API: pricing, parameters and code examples

`ieeexplore-ieee/search-articles` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: find documents on a topic, resolve a DOI to an article number, or list an author's publications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/search-articles", "query": "cuffless blood pressure ECG PPG"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/search-articles', {'query': 'cuffless blood pressure ECG PPG'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/search-articles", {
  "query": "cuffless blood pressure ECG PPG"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/search-articles", sandbase.Params{
		"query": "cuffless blood pressure ECG PPG",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string |  | Exact DOI to resolve, e.g. 10.1109/EMBC.2017.8036930 (a https://doi.org/ prefix is accepted). Sent as a fielded DOI query.  |
| `page` | number |  | 1-based page number; pass next_page from the previous result to continue.  |
| `sort` | string |  | Sort.  |
| `query` | string |  | Free-text query (IEEE Xplore basic search syntax; fielded terms such as "Document Title":term work). At least one of query, doi or author_id is required.  |
| `year_to` | number |  | Latest publication year (inclusive). Defaults to 2100 when only year_from is given.  |
| `author_id` | string |  | Restrict to one IEEE Xplore author id (from authors[].author_id or get_author); lists that author's publications when query is omitted. Pattern: ^[0-9]{1,18}$.  |
| `year_from` | number |  | Earliest publication year (inclusive). Defaults to 1800 when only year_to is given.  |
| `content_types` | array |  | Restrict to these content types (site facet ContentType).  |
| `rows_per_page` | number |  | Rows per page.  |

## Details

This API searches IEEE Xplore for journal articles, conference papers, standards, and books using keywords, DOIs, or author IDs. It returns matching bibliographic records, citation metrics, truncated abstracts, and aggregate facets for publication year and content type. Requests require at least one search criterion: query, doi, or author_id.

### Use cases

- Discover recent IEEE conference and journal papers on a specific research topic.
- Resolve a known DOI string to an internal IEEE article number and direct document URL.
- List and paginate through all published works associated with an IEEE author ID.
- Filter technical publications by content type and publication year ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cuffless blood pressure ECG PPG"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author_id` | string | No | Restrict to one IEEE Xplore author id (from authors[].author_id or get_author); lists that author's publications when query is omitted. Pattern: ^[0-9]{1,18}$. |
| `content_types` | array<string> | No | Restrict to these content types (site facet ContentType). |
| `doi` | string | No | Exact DOI to resolve, e.g. 10.1109/EMBC.2017.8036930 (a https://doi.org/ prefix is accepted). Sent as a fielded DOI query. |
| `page` | number | No | 1-based page number; pass next_page from the previous result to continue. |
| `query` | string | No | Free-text query (IEEE Xplore basic search syntax; fielded terms such as "Document Title":term work). At least one of query, doi or author_id is required. |
| `rows_per_page` | number | No | Rows per page. |
| `sort` | string | No | Sort. |
| `year_from` | number | No | Earliest publication year (inclusive). Defaults to 1800 when only year_to is given. |
| `year_to` | number | No | Latest publication year (inclusive). Defaults to 2100 when only year_from is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author_id": null,
  "doi": null,
  "end_record": 25,
  "facets": [
    {
      "id": "ContentType",
      "name": "Content Type",
      "options": [
        {
          "count": 112,
          "id": "ContentType:Conferences",
          "name": "Conferences"
        }
      ]
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798442354138,
  "page": 1,
  "query": "cuffless blood pressure ECG PPG",
  "results": [
    {
      "abstract_snippet": "Pulse transit time (PTT) has been identified as a potential indicator to estimate blood pressure (BP) continuously and cufflessly in the previous studies, bu...",
      "access_type": "locked",
      "article_number": "8036930",
      "authors": [
        {
          "author_id": "37067863900",
          "name": "Wan-Hua Lin"
        }
      ],
      "citation_count": 36,
      "content_type": "Conferences",
      "document_type": "Conference Paper",
      "doi": "10.1109/EMBC.2017.8036930",
      "download_count": 2490,
      "end_page": "741",
      "is_early_access": false,
      "issue": null,
      "issue_number": "8036736",
      "patent_citation_count": 0,
      "pdf_url": "https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8036930",
      "publication_date": "11-15 July 2017",
      "publication_number": "8026122",
      "publication_title": "2017 39th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)",
      "publication_year": "2017",
      "publisher": "IEEE",
      "start_page": "738",
      "title": "Using a new PPG indicator to increase the accuracy of PTT-based continuous cuffless blood pressure estimation",
      "url": "https://ieeexplore.ieee.org/document/8036930",
      "volume": null
    }
  ],
  "rows_per_page": 25,
  "search_url": "https://ieeexplore.ieee.org/search/searchresult.jsp?newsearch=true&queryText=cuffless+blood+pressure+ECG+PPG",
  "start_record": 0,
  "total_pages": 7,
  "total_records": 155
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].article_number` | Unique numeric identifier for the document in IEEE Xplore, returned as a string. |
| `results[].title` | Full title of the article, paper, standard, or book chapter. |
| `results[].authors[].author_id` | Numeric IEEE identifier string for the specific author. |
| `results[].doi` | Digital Object Identifier assigned to the publication. |
| `results[].abstract_snippet` | Truncated preview of the document abstract ending in an ellipsis. |
| `results[].citation_count` | Total count of external citations referencing this publication. |
| `results[].publication_year` | Year the document was officially published, represented as a four-digit string. |
| `facets[].options[].count` | Total number of matching documents available within a given facet category or year. |
| `next_page` | Next 1-based page number to fetch, or null if there are no further pages. |

### Notes

- At least one of query, doi, or author_id must be provided in the request payload.
- Pass the value from next_page into page along with the original parameters to navigate through results.
- Use [ieeexplore-ieee/get-article](get-article.md) with a returned article_number to retrieve the full abstract, indexed keywords, and complete metadata.
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/search-articles.json`](../../../catalog/models/ieeexplore-ieee/search-articles.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/search-articles
