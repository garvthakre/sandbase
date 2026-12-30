# DataCite Search Dois API: pricing, parameters and code examples

`datacite/search-dois` · data API · DataCite · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/datacite.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datacite%2Fsearch-dois#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find research datasets, software releases, or repositories registered with DataCite DOIs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fsearch-dois#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datacite%2Fsearch-dois#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datacite/search-dois", "query": "climate change"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datacite/search-dois', {'query': 'climate change'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datacite/search-dois", {
  "query": "climate change"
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
	result, err := c.Run(ctx, "datacite/search-dois", sandbase.Params{
		"query": "climate change",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datacite/search-dois` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `sort` | string |  | Sort order.  |
| `query` | string | yes | Search query string.  |
| `page_size` | number |  | Results per page (1-100, default 10).  |
| `published` | string |  | Publication year or range filter, e.g. 2024.  |
| `resource_type_id` | string |  | Resource type filter such as dataset or software.  |

## Details

The DataCite Search Dois API retrieves research outputs registered with DataCite, including datasets, software repositories, and academic publications. It accepts a search query string alongside optional filters for publication year, resource type, sort order, and pagination parameters.

### Use cases

- Find open-access scientific datasets matching specific topic keywords.
- Discover research software releases registered with persistent DOIs.
- Filter scholarly outputs by publication year to track new outputs in a discipline.
- Retrieve DOI identifiers to fetch full record metadata using datacite/get-doi.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datacite/search-dois" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "climate change"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (default 1). |
| `page_size` | number | No | Results per page (1-100, default 10). |
| `published` | string | No | Publication year or range filter, e.g. 2024. |
| `query` | string | Yes | Search query string. |
| `resource_type_id` | string | No | Resource type filter such as dataset or software. |
| `sort` | string | No | Sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "citation_count": 0,
      "creators": [
        "Mishra, Rajesh Kumar"
      ],
      "doi": "10.5281/zenodo.25722832",
      "publication_year": 2026,
      "publisher": "AMERICAN JOURNAL OFSUSTAINABLE CITY AND SOCIETY (AJSCS)",
      "resource_type": "",
      "resource_type_general": "JournalArticle",
      "title": "Sustainable Tourism Development as a Pillar of Viksit Bharat",
      "url": "https://zenodo.org/doi/10.5281/zenodo.25722832"
    }
  ],
  "page": 1,
  "page_size": 10,
  "query": "climate change",
  "total": 338963
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].doi` | The persistent Digital Object Identifier registered for the research output. |
| `items[].title` | The primary title of the published resource or dataset. |
| `items[].creators[]` | The names of authors, researchers, or organizations credited with creating the resource. |
| `items[].publication_year` | The four-digit calendar year the resource was published. |
| `items[].publisher` | The name of the institution, repository, or journal that published or hosts the item. |
| `items[].resource_type_general` | The standardized category of the item, such as JournalArticle, Dataset, or Text. |
| `items[].url` | The landing page or direct URL associated with the registered DOI. |
| `items[].citation_count` | The number of recorded citations referencing this DOI. |
| `total` | The total count of matching records found across DataCite for the given query. |

### Notes

- Pagination is 1-based using `page` and `page_size`, with `page_size` supporting values between 1 and 100 (defaults to 10).
- Filter records by resource category using `resource_type_id` (e.g., 'dataset' or 'software'), or restrict by publication date using the `published` string.
- You can inspect full metadata for an individual identifier returned in `items[].doi` using [datacite/get-doi](get-doi.md).
- Data comes from DataCite and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datacite/search-dois.json`](../../../catalog/models/datacite/search-dois.json) · Store page: https://www.sandbase.ai/model/datacite/search-dois
