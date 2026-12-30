# OSTI.GOV Research Records API Search Records API: pricing, parameters and code examples

`osti/search-records` · data API · OSTI.GOV Research Records API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osti-gov-research-records-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osti%2Fsearch-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding US Department of Energy scientific papers, technical reports, patents, datasets, or conference proceedings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osti%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osti%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osti/search-records"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osti/search-records', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osti/search-records", {});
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
	result, err := c.Run(ctx, "osti/search-records", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osti/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | One-based page number (default 1).  |
| `limit` | number |  | Results per page (rows, default 20, max 100).  |
| `query` | string |  | Full-text search query (q parameter).  |
| `title` | string |  | Optional title filter.  |
| `author` | string |  | Optional author name filter.  |
| `continuation` | string |  | Opaque page cursor from a previous call.  |
| `product_type` | string |  | Optional product type (e.g. Journal Article, Technical Report, Dataset, Conference).  |
| `publication_date_end` | string |  | Optional end publication date (MM/DD/YYYY or YYYY-MM-DD).  |
| `publication_date_start` | string |  | Optional start publication date (MM/DD/YYYY or YYYY-MM-DD).  |

## Details

This API searches the U.S. Department of Energy's OSTI.GOV scientific and technical research database and returns matching bibliographic records, descriptions, and download links. All query parameters are optional, allowing searches by keyword, title, author, product type, and publication date range.

### Use cases

- Locate peer-reviewed journal articles and technical reports funded by specific DOE program offices.
- Retrieve datasets and full-text document URLs associated with a specific researcher's name.
- Filter scientific publications produced across national laboratories within a defined date range.
- Discover conference proceedings and technical reports on specialized energy topics using free-text queries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osti/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Optional author name filter. |
| `continuation` | string | No | Opaque page cursor from a previous call. |
| `limit` | number | No | Results per page (rows, default 20, max 100). |
| `page` | number | No | One-based page number (default 1). |
| `product_type` | string | No | Optional product type (e.g. Journal Article, Technical Report, Dataset, Conference). |
| `publication_date_end` | string | No | Optional end publication date (MM/DD/YYYY or YYYY-MM-DD). |
| `publication_date_start` | string | No | Optional start publication date (MM/DD/YYYY or YYYY-MM-DD). |
| `query` | string | No | Full-text search query (q parameter). |
| `title` | string | No | Optional title filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "2",
  "items": [
    {
      "authors": [
        "Mann, Novia [Virginia Institute of Marine Science] (ORCID:0000000321081965)"
      ],
      "citation_url": "https://www.osti.gov/biblio/3030230",
      "description": "Microorganisms within wetland ecosystems are essential to ecosystem function, driving carbon and nutrient cycling through a range of biogeochemical processes...",
      "doi": "10.15485/3030230",
      "entry_date": "2026-11-26T03:02:00Z",
      "fulltext_url": "https://www.osti.gov/servlets/purl/3030230",
      "journal_name": null,
      "language": "English",
      "osti_id": "3030230",
      "product_type": "Dataset",
      "publication_date": "2028-01-01T00:00:00Z",
      "publisher": null,
      "report_number": null,
      "research_orgs": [
        "COMPASS-FME"
      ],
      "sponsor_orgs": [
        "ESS-DIVE"
      ],
      "subjects": [
        "16S"
      ],
      "title": "EXCHANGE Campaign 2 - 16S (EC2-16S): Microbial Sequence Analysis Across the Terrestrial-Aquatic Continuum of Mid-Atlantic Coastal Ecosystems"
    }
  ],
  "limit": 20,
  "page": 1,
  "source_url": "https://www.osti.gov/api/v1/records?rows=20&page=1",
  "total_count": 5180926
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of research records matching the search criteria. |
| `continuation` | An opaque string cursor used to retrieve the next page of results. |
| `items[].osti_id` | The unique numeric identifier assigned to the research record by OSTI. |
| `items[].title` | The primary title of the research record or publication. |
| `items[].authors[]` | Author name string, typically formatted with affiliation in brackets and an ORCID identifier if available. |
| `items[].doi` | The Digital Object Identifier assigned to the output. |
| `items[].product_type` | The category of the record, such as Dataset, Technical Report, or Journal Article. |
| `items[].publication_date` | The publication date formatted as an ISO 8601 UTC timestamp. |
| `items[].fulltext_url` | The direct URL to access or download the full text or source data file. |
| `items[].sponsor_orgs[]` | The funding or sponsoring Department of Energy offices and organizations. |

### Notes

- Date filter parameters (`publication_date_start` and `publication_date_end`) accept strings formatted as either `MM/DD/YYYY` or `YYYY-MM-DD`.
- Pagination can be controlled using `page` (1-based index) and `limit` (up to 100 records per page), or by passing the returned `continuation` token into subsequent calls.
- To retrieve comprehensive metadata for an individual record returned in search results, use the `osti_id` with [osti/get-record](get-record.md).
- Data comes from OSTI.GOV Research Records API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osti/search-records.json`](../../../catalog/models/osti/search-records.json) · Store page: https://www.sandbase.ai/model/osti/search-records
