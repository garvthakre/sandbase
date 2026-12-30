# ERIC (US Department of Education) Search Records API: pricing, parameters and code examples

`ed-gov/search-records` · data API · ERIC (US Department of Education) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eric-us-department-of-education.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ed-gov%2Fsearch-records#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding peer-reviewed education research papers, policy reports, and literature reviews in ERIC.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ed-gov%2Fsearch-records#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ed-gov%2Fsearch-records#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ed-gov/search-records"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ed-gov/search-records', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ed-gov/search-records", {});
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
	result, err := c.Run(ctx, "ed-gov/search-records", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ed-gov/search-records` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum records per page (default 20, max 200).  |
| `query` | string |  | Free-text search query (e.g. literacy, early childhood math).  |
| `author` | string |  | Filter by author name.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `subject` | string |  | Filter by ERIC subject descriptor.  |
| `year_to` | number |  | Maximum publication year (inclusive).  |
| `year_from` | number |  | Minimum publication year (inclusive).  |
| `continuation` | string |  | Opaque offset cursor from a previous page.  |
| `peer_reviewed` | boolean |  | Filter by peer-reviewed status.  |
| `publication_type` | string |  | Filter by publication type (e.g. Journal Articles, Reports - Research).  |

## Details

This API searches the Education Resources Information Center (ERIC) database and returns matching bibliographic records, including publication details, abstracts, subject tags, and identifiers. It accepts filters for keywords, authors, subjects, publication types, peer-review status, and publication year ranges.

### Use cases

- Find peer-reviewed journal articles and research reports on specific educational topics such as bilingual education.
- Retrieve dissertations and books published by a specific researcher or academic author.
- Filter education literature reviews within a defined multi-year publication window.
- Track publication records and abstracts for institutional policy analysis and evidence-based practice reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ed-gov/search-records" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `author` | string | No | Filter by author name. |
| `continuation` | string | No | Opaque offset cursor from a previous page. |
| `limit` | number | No | Maximum records per page (default 20, max 200). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `peer_reviewed` | boolean | No | Filter by peer-reviewed status. |
| `publication_type` | string | No | Filter by publication type (e.g. Journal Articles, Reports - Research). |
| `query` | string | No | Free-text search query (e.g. literacy, early childhood math). |
| `subject` | string | No | Filter by ERIC subject descriptor. |
| `year_from` | number | No | Minimum publication year (inclusive). |
| `year_to` | number | No | Maximum publication year (inclusive). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "authors": [
        "Paulina Yourupi-Sandy"
      ],
      "description": "The Federated States of Micronesia National Department of Education (FSM NDOE) requested support from the Region 18 Comprehensive Center (R18CC) to build Nat...",
      "full_text_url": null,
      "id": "ED659153",
      "isbns": [],
      "issns": [],
      "languages": [
        "English"
      ],
      "peer_reviewed": true,
      "publication_types": [
        "Reports - Descriptive"
      ],
      "publication_year": 2024,
      "publisher": "Pacific Resources for Education and Learning. 1136 Union Mall, PH 1A, 9th Floor, Honolulu, HI 96813. Tel: 800-377-4773; Tel: 808-441-1385; Fax: 888-512-7599;...",
      "source": null,
      "subjects": [
        "Bilingual Education"
      ],
      "title": "Bi/Multilingual Programs: Evidence-Based Practices for Implementation, Monitoring, and Evaluation",
      "url": "https://eric.ed.gov/?id=ED659153"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://api.ies.ed.gov/eric/?search=*%3A*&rows=20&start=0&format=json",
  "total": 2153240
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique ERIC accession identifier for the record (e.g., ED659153). |
| `items[].title` | Full title of the publication. |
| `items[].authors[]` | Name of an author or editor credited on the publication. |
| `items[].description` | Abstract or summary text of the publication. |
| `items[].peer_reviewed` | Boolean indicating whether the work was published in a peer-reviewed source. |
| `items[].publication_year` | Four-digit year the work was published. |
| `items[].publication_types[]` | Categorical genre of the document, such as Books or Reports - Descriptive. |
| `items[].subjects[]` | ERIC descriptor tag indexing the topical focus of the document. |
| `items[].url` | Web URL pointing directly to the publication record on the ERIC website. |
| `total` | Total count of records in the database matching the search parameters. |

### Notes

- Pagination is controlled using offset and limit parameters, with limit defaulting to 20 and capped at 200 items per request.
- Subsequent result pages can also be requested by supplying the opaque continuation string returned from previous responses.
- Year boundaries must be four-digit integers supplied to year_from and year_to, both inclusive.
- To retrieve full details for an individual document by its ERIC ID, use [ed-gov/get-record](get-record.md).
- Data comes from ERIC (US Department of Education) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ed-gov/search-records.json`](../../../catalog/models/ed-gov/search-records.json) · Store page: https://www.sandbase.ai/model/ed-gov/search-records
