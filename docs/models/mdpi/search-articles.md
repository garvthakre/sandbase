# MDPI Search Articles API: pricing, parameters and code examples

`mdpi/search-articles` · data API · MDPI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mdpi.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mdpi%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find MDPI papers on a topic or list recent articles in one MDPI journal before reading one with get_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mdpi%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mdpi%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mdpi/search-articles", "query": "inferior alveolar canal deep learning CBCT"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mdpi/search-articles', {'query': 'inferior alveolar canal deep learning CBCT'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mdpi/search-articles", {
  "query": "inferior alveolar canal deep learning CBCT"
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
	result, err := c.Run(ctx, "mdpi/search-articles", sandbase.Params{
		"query": "inferior alveolar canal deep learning CBCT",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mdpi/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | relevance (default with a query; needs one) or newest.  |
| `limit` | number |  | Articles per page (default 10).  |
| `query` | string |  | Keywords matched against title, authors, abstract and other bibliographic fields.  |
| `offset` | number |  | Results to skip (default 0).  |
| `journal` | string |  | Limit to one journal by electronic ISSN (1424-8220) or MDPI code (sensors).  |
| `from_date` | string |  | Earliest publication date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until_date` | string |  | Latest publication date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API searches MDPI journal articles and returns bibliographic metadata, including DOIs, titles, authors, abstracts, publication dates, and journal issue information. Requests can be filtered by keyword query, journal code or ISSN, and publication date range.

### Use cases

- Find recent academic papers matching specific topic keywords across MDPI journals.
- List articles published in a single journal by specifying its electronic ISSN or MDPI journal code.
- Filter research papers within a specific publication date window for systematic literature reviews.
- Collect article DOIs and URLs before fetching full article details with [mdpi/get-article](get-article.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mdpi/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "inferior alveolar canal deep learning CBCT"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from_date` | string | No | Earliest publication date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `journal` | string | No | Limit to one journal by electronic ISSN (1424-8220) or MDPI code (sensors). |
| `limit` | number | No | Articles per page (default 10). |
| `offset` | number | No | Results to skip (default 0). |
| `query` | string | No | Keywords matched against title, authors, abstract and other bibliographic fields. |
| `sort` | string | No | relevance (default with a query; needs one) or newest. |
| `until_date` | string | No | Latest publication date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "abstract": "Background/Objectives: The inferior alveolar nerve block (IANB) has a high failure rate, and studying the spatial position of the mandibular foramen (MF) may...",
      "article_number": "4022",
      "authors": [
        "Ra’fat I. Farah"
      ],
      "doi": "10.3390/diagnostics16234022",
      "doi_url": "https://doi.org/10.3390/diagnostics16234022",
      "issn": "2075-4418",
      "issue": "23",
      "journal": "Diagnostics",
      "license_url": "https://creativecommons.org/licenses/by/4.0/",
      "published_on": "2026-11-30",
      "title": "Three-Dimensional Location of the Mandibular Foramen on Deep-Learning-Segmented CBCT Models: Implications for Inferior Alveolar Nerve Block",
      "url": "https://www.mdpi.com/2075-4418/16/23/4022",
      "volume": "16"
    }
  ],
  "count": 10,
  "from_date": null,
  "journal": null,
  "next_offset": 10,
  "observed_at_ms": 1798442720884,
  "offset": 0,
  "query": "inferior alveolar canal deep learning CBCT",
  "sort": "relevance",
  "total": 76547,
  "until_date": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of article metadata records matching the search criteria. |
| `articles[].title` | The title of the published paper. |
| `articles[].doi` | The Digital Object Identifier assigned to the article. |
| `articles[].authors[]` | Full names of the authors who contributed to the article. |
| `articles[].abstract` | Text summary of the article, provided when deposited. |
| `articles[].published_on` | The publication date in YYYY-MM-DD format. |
| `articles[].journal` | The full name of the publishing journal. |
| `articles[].url` | Direct URL to the article page on mdpi.com. |
| `total` | The total number of articles matching the query across all pages. |
| `next_offset` | The offset value to supply in the next request to fetch the following page of results. |

### Notes

- Results can be paginated using `limit` (up to 50 items per page, default 10) and `offset` (supports up to 1000).
- Filter by dates using the `from_date` and `until_date` parameters formatted as YYYY-MM-DD.
- Results can be ordered by `relevance` (requires a search query) or `newest`.
- To view full contents or download assets for an article found in search results, use [mdpi/get-article](get-article.md) with the article DOI.
- Data comes from MDPI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mdpi/search-articles.json`](../../../catalog/models/mdpi/search-articles.json) · Store page: https://www.sandbase.ai/model/mdpi/search-articles
