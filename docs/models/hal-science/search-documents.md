# HAL Open Archive Search Documents API: pricing, parameters and code examples

`hal-science/search-documents` · data API · HAL Open Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hal-open-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hal-science%2Fsearch-documents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when searching HAL (hal.science) for academic articles, preprints, conference papers, theses, or open-access French and international research.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hal-science%2Fsearch-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hal-science/search-documents", "query": "Lecun"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hal-science/search-documents', {'query': 'Lecun'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hal-science/search-documents", {
  "query": "Lecun"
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
	result, err := c.Run(ctx, "hal-science/search-documents", sandbase.Params{
		"query": "Lecun",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hal-science/search-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Result ordering. Defaults to relevance.  |
| `limit` | number |  | Maximum number of documents to return (1-50). Defaults to 10.  |
| `query` | string | yes | Search query text (keywords, title, author, or Solr expression).  |
| `start` | number |  | Zero-based result offset for pagination. Defaults to 0.  |
| `domain` | string |  | Optional HAL scientific domain code prefix (e.g. info, math, phys, spi, shs, sdv).  |
| `doc_type` | string |  | Optional HAL document type code (e.g. ART, COMM, THESE, UNDEFINED, OUV, COUV, POSTER, REPORT).  |
| `open_access_only` | boolean |  | When true, restrict results to open-access documents with full text.  |

## Details

This API searches scholarly documents indexed in the HAL Open Archive repository based on keyword queries or Solr expressions. It accepts filters for scientific domain prefixes, document types, and full-text open-access availability. Each result contains bibliographic metadata including authors, publication dates, document identifiers, and download links when accessible.

### Use cases

- Find open-access PDF preprints and journal articles authored by a specific researcher.
- Retrieve recent computer science conference papers and journal publications by domain code.
- Check bibliographic metadata and persistent DOI or HAL identifiers for scientific publications.
- Monitor research output across specific academic institutions or disciplines over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hal-science/search-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Lecun"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doc_type` | string | No | Optional HAL document type code (e.g. ART, COMM, THESE, UNDEFINED, OUV, COUV, POSTER, REPORT). |
| `domain` | string | No | Optional HAL scientific domain code prefix (e.g. info, math, phys, spi, shs, sdv). |
| `limit` | number | No | Maximum number of documents to return (1-50). Defaults to 10. |
| `open_access_only` | boolean | No | When true, restrict results to open-access documents with full text. |
| `query` | string | Yes | Search query text (keywords, title, author, or Solr expression). |
| `sort` | string | No | Result ordering. Defaults to relevance. |
| `start` | number | No | Zero-based result offset for pagination. Defaults to 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "10",
  "items": [
    {
      "abstract_text": "L’entérocolite ulcéro-nécrosante (ECUN) est la maladie digestive la plus grave du nouveau-né prématuré et fait partie des urgences chirurgicale en néonatalog...",
      "authors": [
        "Sophia Schönherr-Hellec"
      ],
      "doc_type": "ART",
      "docid": "5131498",
      "doi": null,
      "domains": [
        "0.sdv"
      ],
      "hal_id": "hal-05131498",
      "journal_title": "Médecine thérapeutique pédiatrie-MTP",
      "keywords": [
        "Entérocolite-ulcéronécrosante"
      ],
      "languages": [
        "fr"
      ],
      "open_access": false,
      "pdf_url": null,
      "publication_date": "2017",
      "submitted_date": "2025-06-26 14:45:01",
      "subtitle": null,
      "title": "Dysbiose et microbiote intestinal du nouveau-né prématuré : l’entérocolite ulcéro-nécrosante",
      "uri": "https://hal.science/hal-05131498v1",
      "version": 1
    }
  ],
  "limit": 10,
  "query": "Lecun",
  "start": 0,
  "total_found": 73
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | String offset token indicating the starting index for the next page of results. |
| `total_found` | Total count of matching documents found in the archive for the given query. |
| `items[].hal_id` | Unique HAL identifier assigned to the document, such as hal-05083427. |
| `items[].doc_type` | HAL document type classification code, such as ART for journal article or COUV for book chapter. |
| `items[].open_access` | Boolean indicating whether the full-text document is openly accessible. |
| `items[].pdf_url` | Direct download URL for the full-text PDF, or null if not available. |
| `items[].domains[]` | Hierarchical subject domain code string, such as 0.info or 1.info.info-ai. |
| `items[].publication_date` | Date the document was published, formatted as YYYY, YYYY-MM, or YYYY-MM-DD. |
| `items[].uri` | Web URL pointing to the document's landing page on the HAL platform. |

### Notes

- Pagination is controlled using the start offset and limit parameters (maximum 50 items per page), with continuation indicating the next page offset.
- Set open_access_only to true to filter results strictly to records with downloadable full text in pdf_url.
- To look up detailed information on specific authors discovered in search results, use [hal-science/search-authors](search-authors.md), or inspect full record metadata via [hal-science/get-document](get-document.md).
- Data comes from HAL Open Archive and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hal-science/search-documents.json`](../../../catalog/models/hal-science/search-documents.json) · Store page: https://www.sandbase.ai/model/hal-science/search-documents
