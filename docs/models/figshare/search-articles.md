# Figshare (figshare.com) Search Articles API: pricing, parameters and code examples

`figshare/search-articles` · data API · Figshare (figshare.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/figshare-figshare-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=figshare%2Fsearch-articles#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

When searching Figshare for scientific datasets, code repositories, figures, or supplementary research outputs by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Fsearch-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=figshare%2Fsearch-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "figshare/search-articles", "query": "machine learning"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('figshare/search-articles', {'query': 'machine learning'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("figshare/search-articles", {
  "query": "machine learning"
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
	result, err := c.Run(ctx, "figshare/search-articles", sandbase.Params{
		"query": "machine learning",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/figshare/search-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `order` | string |  | Optional sort field.  |
| `query` | string | yes | Search keywords (e.g. 'machine learning', 'CRISPR dataset').  |
| `item_type` | number |  | Optional Figshare item_type ID (e.g. 1=figure, 3=dataset, 9=software).  |
| `page_size` | number |  | Results per page (default 10).  |
| `order_direction` | string |  | Optional sort direction.  |

## Details

This API searches public Figshare research outputs including datasets, figures, posters, papers, and software based on keyword queries. It accepts an optional search query alongside filters for item type, sorting preference, and pagination settings. Responses contain a list of matching articles with publication metadata, DOIs, and direct links.

### Use cases

- Find open-access scientific datasets matching specific experimental or domain keywords.
- Retrieve supplementary figures and materials linked to academic publications by DOI or title.
- Locate open research software packages and code repositories hosted on Figshare.
- Track recently published journal contributions and research artifacts within specific disciplines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/figshare/search-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "machine learning"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_type` | number | No | Optional Figshare item_type ID (e.g. 1=figure, 3=dataset, 9=software). |
| `order` | string | No | Optional sort field. |
| `order_direction` | string | No | Optional sort direction. |
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Results per page (default 10). |
| `query` | string | Yes | Search keywords (e.g. 'machine learning', 'CRISPR dataset'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "api_url": "https://api.figshare.com/v2/articles/35501244",
      "defined_type_name": "journal contribution",
      "doi": "10.1021/acs.jcim.6c03227.s001",
      "id": 35501244,
      "modified_date": "2026-12-28T07:05:44Z",
      "published_date": "2026-12-28T07:05:44Z",
      "title": "QSARmil: A Package\nfor Molecular Multi-Instance Machine\nLearning",
      "url": "https://acs.figshare.com/articles/journal_contribution/QSARmil_A_Package_for_Molecular_Multi-Instance_Machine_Learning/35501244"
    }
  ],
  "continuation": {
    "next_page": 2
  },
  "page": 1,
  "page_size": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of research items matching the search query and filter criteria. |
| `articles[].id` | Unique integer identifier for the Figshare article. |
| `articles[].title` | Title or file name of the published research output. |
| `articles[].doi` | Digital Object Identifier assigned to the article, represented as a standard DOI string. |
| `articles[].defined_type_name` | Human-readable classification of the output type, such as 'dataset' or 'journal contribution'. |
| `articles[].published_date` | UTC publication timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SSZ). |
| `articles[].url` | Public web URL where the article and its associated files can be viewed in a browser. |
| `articles[].api_url` | Direct API endpoint URL to fetch detailed metadata for this specific article. |
| `continuation.next_page` | Integer indicating the next page number available for pagination, or null if no further pages exist. |
| `page_size` | Number of article records returned per page. |

### Notes

- Results are paginated using 1-based indexing via the 'page' parameter and default to 10 items per page.
- Filter by specific research artifact formats using the numeric 'item_type' parameter (such as 1 for figure, 3 for dataset, or 9 for software).
- To retrieve full article details including file download links and authors using an article ID, use [figshare/get-article](get-article.md).
- Data comes from Figshare (figshare.com) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/figshare/search-articles.json`](../../../catalog/models/figshare/search-articles.json) · Store page: https://www.sandbase.ai/model/figshare/search-articles
