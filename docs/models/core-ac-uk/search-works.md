# CORE Open Access Research Search Works API: pricing, parameters and code examples

`core-ac-uk/search-works` · data API · CORE Open Access Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/core-open-access-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=core-ac-uk%2Fsearch-works#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when searching CORE (core.ac.uk) for open-access scholarly articles, PDFs, DOIs, or citation metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fsearch-works#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=core-ac-uk%2Fsearch-works#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "core-ac-uk/search-works", "query": "harvard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('core-ac-uk/search-works', {'query': 'harvard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("core-ac-uk/search-works", {
  "query": "harvard"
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
	result, err := c.Run(ctx, "core-ac-uk/search-works", sandbase.Params{
		"query": "harvard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/core-ac-uk/search-works` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Result ordering. Defaults to relevance.  |
| `limit` | number |  | Maximum number of works to return (1-50). Defaults to 10.  |
| `query` | string | yes | Search query text or CORE query expression.  |
| `offset` | number |  | Zero-based result offset for pagination. Defaults to 0.  |

## Details

This API searches open-access research papers, preprints, and academic datasets indexed by CORE. It requires a text search query or query expression, with optional parameters for pagination and sorting.

### Use cases

- Finding open-access preprints and articles matching specific scientific keywords.
- Retrieving DOIs and repository links for literature reviews and bibliographic databases.
- Discovering scholarly datasets and papers published by specific universities or organizations.
- Aggregating author names, publication years, and fields of study for academic research tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/core-ac-uk/search-works" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "harvard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of works to return (1-50). Defaults to 10. |
| `offset` | number | No | Zero-based result offset for pagination. Defaults to 0. |
| `query` | string | Yes | Search query text or CORE query expression. |
| `sort` | string | No | Result ordering. Defaults to relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "10",
  "items": [
    {
      "abstract_text": "This dataset is the final product of the Harvard University Archives Spring 2022 Pforzheimer Fellowship project \"Harvard and HBCUs\". It was created by Pforzh...",
      "arxiv_id": null,
      "authors": [
        "Harvard University Archives"
      ],
      "citation_count": 0,
      "data_providers": [
        {
          "id": 1546,
          "name": "Harvard Dataverse"
        }
      ],
      "document_type": null,
      "doi": "10.7910/dvn/xh2is5",
      "download_url": null,
      "field_of_study": "Arts and Humanities",
      "id": 166095663,
      "language": null,
      "published_date": "2023-09-15T01:00:00+01:00",
      "publisher": "Harvard Dataverse",
      "pubmed_id": null,
      "source_fulltext_urls": [],
      "title": "Harvard and HBCU Connections: Pre-1946",
      "work_url": "https://core.ac.uk/works/166095663",
      "year_published": 2023
    }
  ],
  "limit": 10,
  "offset": 0,
  "query": "harvard",
  "total_hits": 704003
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_hits` | Total count of research works matching the search query. |
| `items[].id` | Unique integer identifier for the work in CORE. |
| `items[].title` | Title of the research publication, dataset, or preprint. |
| `items[].abstract_text` | Summary or abstract text of the work. |
| `items[].doi` | Digital Object Identifier assigned to the work, or null if unavailable. |
| `items[].authors[]` | Names of individual authors or institutional creators of the work. |
| `items[].published_date` | Publication timestamp in ISO 8601 format with timezone offset, or null if not recorded. |
| `items[].field_of_study` | Academic discipline or category assigned to the publication. |
| `items[].data_providers[].name` | Name of the institutional repository, archive, or journal platform hosting the record. |
| `items[].work_url` | Direct URL to the work's record page on core.ac.uk. |

### Notes

- Pagination is controlled using the `offset` parameter along with `limit`, which accepts values between 1 and 50 (defaults to 10).
- Fields such as `doi`, `arxiv_id`, `pubmed_id`, and `download_url` will be null if the original repository did not provide them.
- Pass an item's integer ID into [core-ac-uk/get-work](get-work.md) to fetch full metadata for a specific record.
- Data comes from CORE Open Access Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/core-ac-uk/search-works.json`](../../../catalog/models/core-ac-uk/search-works.json) · Store page: https://www.sandbase.ai/model/core-ac-uk/search-works
