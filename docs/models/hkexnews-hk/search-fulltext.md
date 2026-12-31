# HKEXnews Full-Text Search API: pricing, parameters and code examples

`hkexnews-hk/search-fulltext` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Fsearch-fulltext#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search HKEXnews filing text using keywords or exact phrases. Get document URLs, match summaries, file sizes, and relevance rankings across disclosures.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fsearch-fulltext#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fsearch-fulltext#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/search-fulltext", "exact_phrase": "cornerstone investors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/search-fulltext', {'exact_phrase': 'cornerstone investors'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/search-fulltext", {
  "exact_phrase": "cornerstone investors"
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
	result, err := c.Run(ctx, "hkexnews-hk/search-fulltext", sandbase.Params{
		"exact_phrase": "cornerstone investors",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/search-fulltext` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; default 1.  |
| `sort` | string |  | relevance (default; the site's rank) or date (last modified, newest first).  |
| `keyword` | string |  | Keyword search (KeySearch). Mutually exclusive with the advanced fields.  |
| `all_words` | string |  | All words.  |
| `any_words` | string |  | Any words.  |
| `file_type` | string |  | Restrict to PDF (default), HTML documents, or all.  |
| `page_size` | number |  | Results per page; default 10.  |
| `none_words` | string |  | None words.  |
| `exact_phrase` | string |  | Exact phrase.  |

## Details

This API performs full-text searches across HKEXnews disclosures, including prospectuses, financial reports, and regulatory announcements. It accepts either a general search keyword or advanced text matching filters like exact phrases and excluded terms. Responses return matching document URLs, text match summaries, file sizes, and relevance rankings.

### Use cases

- Locating IPO prospectuses that disclose specific cornerstone investors or underwriting agreements.
- Searching corporate filings for references to specific legal disputes or regulatory inquiries.
- Tracking company mentions of proprietary technology terms or specific supplier names across annual reports.
- Finding historical announcements containing exact contract termination phrases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/search-fulltext" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"exact_phrase": "cornerstone investors"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `all_words` | string | No | All words. |
| `any_words` | string | No | Any words. |
| `exact_phrase` | string | No | Exact phrase. |
| `file_type` | string | No | Restrict to PDF (default), HTML documents, or all. |
| `keyword` | string | No | Keyword search (KeySearch). Mutually exclusive with the advanced fields. |
| `none_words` | string | No | None words. |
| `page` | number | No | 1-based page; default 1. |
| `page_size` | number | No | Results per page; default 10. |
| `sort` | string | No | relevance (default; the site's rank) or date (last modified, newest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "all_words": null,
  "any_words": null,
  "count": 10,
  "exact_phrase": "cornerstone investors",
  "file_type": "pdf",
  "keyword": null,
  "mode": "advanced",
  "next_page": 2,
  "none_words": null,
  "observed_at_ms": 1798477723080,
  "page": 1,
  "page_size": 10,
  "results": [
    {
      "file_size": "49.78KB",
      "file_type": "pdf",
      "last_modified": "16 May 2024",
      "rank": 27.7005195617676,
      "row": 1,
      "summary": "Investment Agreements”) with the cornerstone investors set out below (the “ Cornerstone Investors ”), pursuant to which the Cornerstone Investors have",
      "title": "2024051900065.pdf",
      "url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2024/0519/11214160/2024051900065.pdf"
    }
  ],
  "sort": "relevance",
  "source_url": "https://www3.hkexnews.hk/Search/ServiceWCF/Searchservice.svc/AdvSearch?category=EPSSearch&allWord=&anyWord=&exactPhrase=cornerstone+investors&noneWord=&fileT...",
  "total": 2884
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of documents matching the query across the HKEXnews archive. |
| `next_page` | The 1-based index of the next page of results, or null if there are no further pages. |
| `results[].title` | The document's file name or title as listed on HKEXnews. |
| `results[].url` | Direct HTTPS link to the hosted PDF or HTML document. |
| `results[].summary` | A text excerpt from the document showing the search terms in context. |
| `results[].file_size` | Document file size as a formatted string with units, such as '49.78KB'. |
| `results[].file_type` | File extension and document format, such as 'pdf' or 'html'. |
| `results[].last_modified` | Date the document was last updated, formatted as day, month, and year. |
| `results[].rank` | Float relevance score assigned to the match by the search index. |

### Notes

- The basic `keyword` parameter is mutually exclusive with the advanced query parameters (`all_words`, `any_words`, `exact_phrase`, and `none_words`).
- Pagination is handled via 1-based `page` and `page_size` numbers, with sorting supported by `relevance` (default) or `date` (newest first).
- To search document metadata like stock codes and announcement categories instead of full document text, use [hkexnews-hk/search-announcements](search-announcements.md).
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/search-fulltext.json`](../../../catalog/models/hkexnews-hk/search-fulltext.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/search-fulltext
