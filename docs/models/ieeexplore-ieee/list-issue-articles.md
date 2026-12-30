# IEEE Xplore List Issue Articles API: pricing, parameters and code examples

`ieeexplore-ieee/list-issue-articles` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Flist-issue-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse everything published in an issue / proceedings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Flist-issue-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Flist-issue-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/list-issue-articles", "issue_number": "8036736", "publication_number": "8026122"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/list-issue-articles', {'issue_number': '8036736', 'publication_number': '8026122'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/list-issue-articles", {
  "issue_number": "8036736",
  "publication_number": "8026122"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/list-issue-articles", sandbase.Params{
		"issue_number": "8036736",
		"publication_number": "8026122",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/list-issue-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `issue_number` | string | yes | Pattern: ^[0-9]{1,15}$.  |
| `rows_per_page` | number |  | Rows per page.  |
| `publication_number` | string | yes | Pattern: ^[0-9]{1,15}$.  |

## Details

This endpoint returns the paginated table of contents for a specific journal issue or conference proceedings volume in IEEE Xplore. It provides full bibliographic records and metrics for all items published in that issue, ordered as they appear in the original volume. Requests require an issue identifier and a publication identifier, with optional pagination controls.

### Use cases

- Retrieve the complete table of contents for a conference proceedings volume.
- Index all articles and front matter published within a single journal issue.
- Extract article numbers to query full metadata via [ieeexplore-ieee/get-article](get-article.md).
- Audit publication metadata and pagination ranges across a specific issue.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/list-issue-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue_number": "8036736", "publication_number": "8026122"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `issue_number` | string | Yes | Pattern: ^[0-9]{1,15}$. |
| `page` | number | No | Page. |
| `publication_number` | string | Yes | Pattern: ^[0-9]{1,15}$. |
| `rows_per_page` | number | No | Rows per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "end_record": 25,
  "issue_number": "8036736",
  "next_page": 2,
  "observed_at_ms": 1798437388447,
  "page": 1,
  "publication_number": "8026122",
  "results": [
    {
      "abstract_snippet": "Presents the introductory welcome message from the conference proceedings. May include the conference officers' congratulations to all involved with the conf...",
      "access_type": "ephemera",
      "article_number": "8036737",
      "authors": [],
      "citation_count": 0,
      "content_type": "Conferences",
      "document_type": "Conference Paper",
      "doi": "10.1109/EMBC.2017.8036737",
      "download_count": 2007,
      "end_page": "20",
      "is_early_access": false,
      "issue": null,
      "issue_number": "8036736",
      "patent_citation_count": 0,
      "pdf_url": "https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8036737",
      "publication_date": "11-15 July 2017",
      "publication_number": "8026122",
      "publication_title": "2017 39th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)",
      "publication_year": "2017",
      "publisher": "IEEE",
      "start_page": "1",
      "title": "Welcome",
      "url": "https://ieeexplore.ieee.org/document/8036737",
      "volume": null
    }
  ],
  "rows_per_page": 25,
  "start_record": 0,
  "total_pages": 46,
  "total_records": 1136,
  "url": "https://ieeexplore.ieee.org/xpl/tocresult.jsp?isnumber=8036736&punumber=8026122"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `issue_number` | The unique numerical identifier of the issue or proceedings volume. |
| `publication_number` | The unique numerical identifier of the parent publication or conference. |
| `total_records` | The total number of articles and document entries contained in the issue. |
| `total_pages` | The total number of available result pages based on the configured rows per page. |
| `results[].article_number` | The unique numeric identifier for the document used to access article details. |
| `results[].title` | The title of the article, paper, or front-matter document. |
| `results[].access_type` | The categorization of the document access classification, such as 'ephemera'. |
| `results[].doi` | The Digital Object Identifier assigned to the document. |
| `results[].download_count` | The total count of times the document has been downloaded on IEEE Xplore. |
| `results[].start_page` | The starting page number of the item within the volume. |

### Notes

- Both `issue_number` and `publication_number` must be numeric strings matching the pattern `^[0-9]{1,15}$`.
- Issue IDs can be discovered from the `current_issue.issue_number` field in [ieeexplore-ieee/get-publication](get-publication.md) or from search results.
- Pagination is controlled using the `page` (1-indexed) and `rows_per_page` query parameters, with next page navigation indicated by `next_page`.
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/list-issue-articles.json`](../../../catalog/models/ieeexplore-ieee/list-issue-articles.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/list-issue-articles
