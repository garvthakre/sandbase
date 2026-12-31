# IEEE Xplore Article Details API: pricing, parameters and code examples

`ieeexplore-ieee/get-article` · data API · IEEE Xplore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ieee-xplore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ieeexplore-ieee%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known document.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ieeexplore-ieee%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ieeexplore-ieee/get-article", "article_number": "8036930"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ieeexplore-ieee/get-article', {'article_number': '8036930'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ieeexplore-ieee/get-article", {
  "article_number": "8036930"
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
	result, err := c.Run(ctx, "ieeexplore-ieee/get-article", sandbase.Params{
		"article_number": "8036930",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ieeexplore-ieee/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doi` | string |  | DOI of the document (resolved with one extra search call).  |
| `url` | string |  | A https://ieeexplore.ieee.org/document/{n} or /abstract/document/{n} URL.  |
| `article_number` | string |  | IEEE Xplore article number (the number in /document/{n}). Pattern: ^[0-9]{1,15}$.  |

## Details

This endpoint returns the complete bibliographic metadata and abstract for a single IEEE Xplore document. It accepts an IEEE article number, a digital object identifier (DOI), or a standard IEEE Xplore document URL. Returned data includes author details with affiliations, publication dates, keyword taxonomies, citation counts, and document links.

### Use cases

- Retrieve the abstract and author institutional affiliations for a specific research paper.
- Verify whether a publication is flagged as open access before attempting to retrieve the full text.
- Collect citation and reference counts to assess the bibliometric impact of a paper.
- Extract indexed IEEE, author, and MeSH keywords for academic literature tagging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ieeexplore-ieee/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_number": "8036930"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_number` | string | No | IEEE Xplore article number (the number in /document/{n}). Pattern: ^[0-9]{1,15}$. |
| `doi` | string | No | DOI of the document (resolved with one extra search call). |
| `url` | string | No | A https://ieeexplore.ieee.org/document/{n} or /abstract/document/{n} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Pulse transit time (PTT) has been identified as a potential indicator to estimate blood pressure (BP) continuously and cufflessly in the previous studies, bu...",
  "article_number": "8036930",
  "authors": [
    {
      "affiliations": [
        "Shenzhen College of Advanced Technology, University of Chinese Academy of Sciences, Shenzhen, China"
      ],
      "author_id": "37067863900",
      "first_name": "Wan-Hua",
      "last_name": "Lin",
      "name": "Wan-Hua Lin",
      "orcid": null
    }
  ],
  "citation_count": 36,
  "conference_location": "Jeju, Korea (South)",
  "content_type": "Conferences",
  "copyright": "2017 IEEE",
  "date_of_insertion": "14 September 2017",
  "display_publication_date": "11-15 July 2017",
  "document_type": "Conference Publication",
  "doi": "10.1109/EMBC.2017.8036930",
  "doi_url": "https://doi.org/10.1109/EMBC.2017.8036930",
  "end_page": "741",
  "is_early_access": false,
  "is_open_access": false,
  "isbn": [
    {
      "format": "Electronic ISBN",
      "value": "978-1-5090-2809-2"
    }
  ],
  "issn": [
    {
      "format": "Electronic ISSN",
      "value": "1558-4615"
    }
  ],
  "issue": null,
  "issue_number": "8036736",
  "keywords": [
    {
      "terms": [
        "Estimation"
      ],
      "type": "IEEE Keywords"
    }
  ],
  "observed_at_ms": 1798442344241,
  "pdf_url": "https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8036930",
  "publication_date": "July 2017",
  "publication_number": "8026122",
  "publication_title": "2017 39th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)",
  "publication_topics": [
    "Bioengineering"
  ],
  "publication_url": "https://ieeexplore.ieee.org/xpl/conhome/8026122/proceeding",
  "publication_year": "2017",
  "publisher": "IEEE",
  "pubmed_id": "29059978",
  "reference_count": 11,
  "start_page": "738",
  "title": "Using a new PPG indicator to increase the accuracy of PTT-based continuous cuffless blood pressure estimation",
  "url": "https://ieeexplore.ieee.org/document/8036930",
  "volume": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_number` | Unique numeric identifier assigned to the document by IEEE Xplore, formatted as a string. |
| `doi` | Digital Object Identifier assigned to the document. |
| `authors[].author_id` | Platform-specific identifier string for the author. |
| `authors[].affiliations[]` | Institutional affiliation text for the author at the time of publication. |
| `is_open_access` | Boolean indicating whether the document is open access. |
| `citation_count` | Total number of documents in IEEE Xplore that cite this publication. |
| `reference_count` | Total number of cited references included in the document's bibliography. |
| `keywords[].type` | Taxonomy or category classification for the group of keywords, such as 'IEEE Keywords' or 'Author Keywords'. |
| `keywords[].terms[]` | Individual keyword or subject index phrases within the group. |
| `pdf_url` | URL pointing to the document's PDF stamp view on IEEE Xplore. |

### Notes

- Provide exactly one document identifier: an `article_number` (1 to 15 digits), a `doi`, or a full `url`.
- Searching by `doi` performs a lookup step to resolve the corresponding IEEE article number.
- To discover article numbers from a text query, use [ieeexplore-ieee/search-articles](search-articles.md).
- To retrieve the document's full bibliography or incoming citations, use [ieeexplore-ieee/get-article-references](get-article-references.md) and [ieeexplore-ieee/get-article-citations](get-article-citations.md).
- Data comes from IEEE Xplore and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ieeexplore-ieee/get-article.json`](../../../catalog/models/ieeexplore-ieee/get-article.json) · Store page: https://www.sandbase.ai/model/ieeexplore-ieee/get-article
