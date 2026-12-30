# Column public notices Search API: pricing, parameters and code examples

`api-column-us/search` · data API · Column public notices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/column-public-notices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-column-us%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Ad-hoc questions (`cadastral` notices in Montana, newest RFPs this month).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-column-us/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-column-us/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-column-us/search", {});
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
	result, err := c.Run(ctx, "api-column-us/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-column-us/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page. Column caps page * page_size at 10,000.  |
| `query` | string |  | Full-text keywords; prefix a word with `-` to exclude it. Empty = browse.  |
| `state` | string |  | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`).  |
| `county` | string |  | Optional `county` filter, exact Column value (the index mixes `Cascade` and `Cascade County`).  |
| `newspaper` | string |  | Optional `newspapername` filter, e.g. `Billings Gazette`.  |
| `page_size` | number |  | Page size.  |
| `noticetype` | string |  | Optional notice type filter (exact Column value). Null = all types.  |
| `published_to` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API performs full-text keyword searches across Column's indexed public notices, ordered by newest first. Searches can be scoped using state, county, newspaper, notice type, and publication date range filters. An empty query string browses notices matching the specified filters.

### Use cases

- Find recent requests for proposals (RFPs) published across newspapers in Montana.
- Monitor election notices in Lewis and Clark County for specific ballot measures.
- Search for public notices containing cadastral or land survey terms.
- Track notices published by a specific newspaper over a custom date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-column-us/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Optional `county` filter, exact Column value (the index mixes `Cascade` and `Cascade County`). |
| `newspaper` | string | No | Optional `newspapername` filter, e.g. `Billings Gazette`. |
| `noticetype` | string | No | Optional notice type filter (exact Column value). Null = all types. |
| `page` | number | No | 1-based page. Column caps page * page_size at 10,000. |
| `page_size` | number | No | Page size. |
| `published_from` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Full-text keywords; prefix a word with `-` to exclude it. Empty = browse. |
| `state` | string | No | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters": {
    "county": null,
    "newspaper": null,
    "noticetype": null,
    "published_from": null,
    "published_to": null,
    "state": "Montana"
  },
  "next_page": 2,
  "observed_at_ms": 1798473392511,
  "page": 1,
  "page_size": 20,
  "publication_id": "a8d27bf6804ec03d28fa058c824350f72e70f9ae4057148637959c5710ada95a",
  "query": "",
  "records": [
    {
      "api_url": "https://api.column.us/v1/column/default/search/public-notices",
      "buyer": null,
      "buyer_type": null,
      "category": "Notice of Election",
      "combo": 0,
      "contact": {
        "emails": [
          "elections@lccountymt.gov"
        ],
        "phones": [
          "406-447-8339"
        ]
      },
      "description": "Notice of Method of Counting Ballots for the City of Helena Public Safety Services Levy\n\n\n\n\n\n\nAbsentee ballots will be publicly counted for the March 2027 Ci...",
      "document_urls": [],
      "due_at": null,
      "entities": null,
      "filer": "9rnT4x2qCqEPrk4iPp6T",
      "highlighted_text": null,
      "newspaper": "Helena Independent Record",
      "notice_id": "XwjAcn6BnAbcYJAKK8AO",
      "paper_county": "Lewis and Clark",
      "pdf_url": null,
      "posted_at": "2027-03-02",
      "posted_at_ms": 1803945600000,
      "provenance": {
        "contact": "derived"
      },
      "publication_id": "a8d27bf6804ec03d28fa058c824350f72e70f9ae4057148637959c5710ada95a",
      "retrieved_at": "2026-12-28T15:56:32Z",
      "run_index": 0,
      "solicitation_number": null,
      "source_record_id": "XwjAcn6BnAbcYJAKK8AO-0",
      "source_url": "https://billingsgazette.column.us/search?activeNotice=XwjAcn6BnAbcYJAKK8AO-0",
      "state": "Montana",
      "status": null,
      "title": "Notice of Method of Counting Ballots for the City of Helena Public Safety Services Levy"
    }
  ],
  "retrieved_at": "2026-12-28T15:56:32Z",
  "returned": 20,
  "source_url": "https://api.column.us/v1/column/default/search/public-notices",
  "total_capped": true,
  "total_pages": 500,
  "total_results": 10000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].notice_id` | Unique identifier for the public notice in Column's system. |
| `records[].source_record_id` | Identifier for the specific publication run of the notice, appending the run index to the notice ID. |
| `records[].title` | Headline or title of the public notice. |
| `records[].description` | Text excerpt or full content of the notice. |
| `records[].category` | Notice type or classification, such as 'Notice of Election'. |
| `records[].newspaper` | Name of the newspaper where the notice was published. |
| `records[].posted_at` | Publication date formatted as YYYY-MM-DD. |
| `records[].contact.emails[]` | Email addresses extracted from the notice content. |
| `total_results` | Total count of matching notices, subject to an upper cap indicated by total_capped. |
| `publication_id` | Hash identifying the specific slice of returned records. |

### Notes

- Prefix words with `-` in the `query` field to exclude them from search results.
- Results are paginated with `page` and `page_size`, but the product of `page * page_size` is capped at 10,000.
- Exact values for `state` can be looked up using [api-column-us/facets](facets.md).
- For complete data snapshots instead of ad-hoc search queries, use [api-column-us/records-list](records-list.md).
- Data comes from Column public notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-column-us/search.json`](../../../catalog/models/api-column-us/search.json) · Store page: https://www.sandbase.ai/model/api-column-us/search
