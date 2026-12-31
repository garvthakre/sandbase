# GovInfo Document Search API: pricing, parameters and code examples

`govinfo/search` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find documents when you do not have an identifier yet.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/search", "query": "collection:USCODE usctitlenum:18 uscsectionnum:2256"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/search', {'query': 'collection:USCODE usctitlenum:18 uscsectionnum:2256'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/search", {
  "query": "collection:USCODE usctitlenum:18 uscsectionnum:2256"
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
	result, err := c.Run(ctx, "govinfo/search", sandbase.Params{
		"query": "collection:USCODE usctitlenum:18 uscsectionnum:2256",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page index; pass `next_page` from the previous result.  |
| `year` | string |  | Publication year facet (`publishdatehier`). Pattern: ^[0-9]{4}$.  |
| `query` | string | yes | GovInfo query: plain words, quoted phrases and field operators, e.g. `collection:USCODE usctitlenum:18 uscsectionnum:2256`.  |
| `page_size` | number |  | Page size.  |
| `historical` | boolean |  | Include superseded (historical) editions. The site default is true; false keeps only current documents.  |
| `collections` | array |  | Collection codes to restrict to (the `accodenav` facet), e.g. `USCODE`, `CFR`, `FR`, `BILLS`, `PLAW`. See `collections`.  |

## Details

This API executes full-text searches across GovInfo collections and returns matching documents, direct content URLs, and aggregation facets. It requires a query string supporting plain text, phrases, and field operators, with optional filters for collection codes, publication year, superseded editions, and pagination.

### Use cases

- Locate congressional bills, hearings, or public laws matching specific keywords when document identifiers are unknown.
- Search historical editions of the U.S. Code or Code of Federal Regulations published in a specific year.
- Retrieve direct PDF and HTML download links for government publications matching phrase queries.
- Discover package and granule identifiers needed to request complete text from document-specific endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "collection:USCODE usctitlenum:18 uscsectionnum:2256"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collections` | array<string> | No | Collection codes to restrict to (the `accodenav` facet), e.g. `USCODE`, `CFR`, `FR`, `BILLS`, `PLAW`. See `collections`. |
| `historical` | boolean | No | Include superseded (historical) editions. The site default is true; false keeps only current documents. |
| `page` | number | No | 0-based page index; pass `next_page` from the previous result. |
| `page_size` | number | No | Page size. |
| `query` | string | Yes | GovInfo query: plain words, quoted phrases and field operators, e.g. `collection:USCODE usctitlenum:18 uscsectionnum:2256`. |
| `year` | string | No | Publication year facet (`publishdatehier`). Pattern: ^[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "effective_query": "usctitlenum:18 uscsectionnum:2256 AND collection:USCODE",
  "facets": [
    {
      "buckets": [
        {
          "count": 30,
          "display_value": "United States Code",
          "value": "USCODE"
        }
      ],
      "display_name": "Collection",
      "name": "accodenav"
    }
  ],
  "next_page": 1,
  "observed_at_ms": 1798441770315,
  "page": 0,
  "page_size": 10,
  "query": "collection:USCODE usctitlenum:18 uscsectionnum:2256",
  "results": [
    {
      "collection_code": "USCODE",
      "details_url": "https://www.govinfo.gov/app/details/USCODE-2005-title18/USCODE-2005-title18-partI-chap110-sec2256",
      "granule_id": "USCODE-2005-title18-partI-chap110-sec2256",
      "historical": true,
      "html_size": "10.9 KB",
      "html_url": "https://www.govinfo.gov/content/pkg/USCODE-2005-title18/html/USCODE-2005-title18-partI-chap110-sec2256.htm",
      "index": 1,
      "line1": "18 U.S.C. 2256 - Definitions for chapter",
      "line2": "United States Code. Title 18: CRIMES AND CRIMINAL PROCEDURE. CHAPTER 110: SEXUAL EXPLOITATION AND OTHER ABUSE OF CHILDREN. Edition 2005.",
      "package_id": "USCODE-2005-title18",
      "pdf_size": "30.7 KB",
      "pdf_url": "https://www.govinfo.gov/content/pkg/USCODE-2005-title18/pdf/USCODE-2005-title18-partI-chap110-sec2256.pdf",
      "teaser": "... OF CHILDREN Sec. 2256 - Definitions for chapter §2256. Definitions for chapter For the purposes of this chapter, the term— (1) “minor” means any person u...",
      "title": "Definitions for chapter",
      "url": "https://www.govinfo.gov/content/pkg/USCODE-2005-title18/html/USCODE-2005-title18-partI-chap110-sec2256.htm"
    }
  ],
  "total_count": 30
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of documents matching the query across all available pages. |
| `effective_query` | The finalized search query string processed by the search index, including combined field filters. |
| `next_page` | The 0-based page index to submit in subsequent requests to retrieve the next page of results, or null if on the last page. |
| `results[].package_id` | Identifier of the parent document collection or volume, such as a full U.S. Code title edition. |
| `results[].granule_id` | Unique identifier for the specific document, section, or granule within the package. |
| `results[].teaser` | A text excerpt showing search query matches in their surrounding document context. |
| `results[].pdf_url` | Direct URL to download the document as a PDF file. |
| `results[].historical` | Boolean flag indicating whether the document is an older, superseded edition. |
| `facets[].buckets[].count` | The number of matching documents associated with this specific facet bucket value. |

### Notes

- Pagination uses a 0-based `page` index, and `page_size` accepts values up to 50.
- The `year` filter requires a four-digit string format (`YYYY`), while setting `historical` to `false` filters out superseded editions.
- If you already have a target citation for federal statutes, prefer [govinfo/uscode-section](uscode-section.md) for current text or [govinfo/uscode-section-versions](uscode-section-versions.md) for all historical versions.
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/search.json`](../../../catalog/models/govinfo/search.json) · Store page: https://www.sandbase.ai/model/govinfo/search
