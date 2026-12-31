# RFC Editor Series Search API: pricing, parameters and code examples

`rfc-editor/search-rfcs` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Fsearch-rfcs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find RFC numbers by topic, title words, working group, author or status; then read `get_rfc` or `get_rfc_text` for a number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fsearch-rfcs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fsearch-rfcs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/search-rfcs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/search-rfcs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/search-rfcs", {});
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
	result, err := c.Run(ctx, "rfc-editor/search-rfcs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/search-rfcs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `area` | string |  | IETF area acronym, e.g. `art`, `wit`, `sec`. Pattern: ^[a-z0-9-]{1,32}$.  |
| `page` | number |  | 1-based page; pass `next_page` from the previous result.  |
| `sort` | string |  | Sort.  |
| `group` | string |  | Working or research group acronym, e.g. `httpbis`, `hybi`. Pattern: ^[a-z0-9-]{1,64}$.  |
| `query` | string |  | Free text; `*` or empty browses all RFCs matching the filters. An RFC number also matches (`6455`).  |
| `author` | string |  | Exact title-page author name as the RFC prints it, e.g. `A. Melnikov`.  |
| `status` | string |  | Exact source status name.  |
| `stream` | string |  | Exact source stream name (`ISE` is the Independent Submission stream).  |
| `per_page` | number |  | Per page.  |
| `published_to` | string |  | Latest publication date, inclusive (`YYYY-MM-DD`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest publication date, inclusive (`YYYY-MM-DD`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `include_obsoleted` | boolean |  | Include RFCs the site hides by default (obsoleted ones).  |

## Details

This API performs full-text search and filtering across published RFC documents. It accepts keywords, exact document identifiers, and metadata filters such as publication date range, working group, area, author, status, and stream. Responses include matching document records, facet counts for status and stream distributions, and pagination controls.

### Use cases

- Search for RFC identifiers and titles by technical topic keywords or phrases.
- Find all RFCs published by a specific working group or research group acronym.
- Track historical standards authored by a specific individual using their exact title-page name.
- Filter RFCs by standardization status and publication date range to review recent network standards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/search-rfcs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area` | string | No | IETF area acronym, e.g. `art`, `wit`, `sec`. Pattern: ^[a-z0-9-]{1,32}$. |
| `author` | string | No | Exact title-page author name as the RFC prints it, e.g. `A. Melnikov`. |
| `group` | string | No | Working or research group acronym, e.g. `httpbis`, `hybi`. Pattern: ^[a-z0-9-]{1,64}$. |
| `include_obsoleted` | boolean | No | Include RFCs the site hides by default (obsoleted ones). |
| `page` | number | No | 1-based page; pass `next_page` from the previous result. |
| `per_page` | number | No | Per page. |
| `published_from` | string | No | Earliest publication date, inclusive (`YYYY-MM-DD`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest publication date, inclusive (`YYYY-MM-DD`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Free text; `*` or empty browses all RFCs matching the filters. An RFC number also matches (`6455`). |
| `sort` | string | No | Sort. |
| `status` | string | No | Exact source status name. |
| `stream` | string | No | Exact source stream name (`ISE` is the Independent Submission stream). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facets": {
    "status": [
      {
        "count": 3843,
        "value": "Proposed Standard"
      }
    ],
    "stream": [
      {
        "count": 6264,
        "value": "IETF"
      }
    ]
  },
  "next_page": 2,
  "observed_at_ms": 1798472994360,
  "page": 1,
  "per_page": 10,
  "query": "*",
  "records": [
    {
      "abstract": "This document sets policy for the inclusion of characters in the\ndefinitive versions and publication formats of RFCs.  The policy for\nthe RFC Series is that ...",
      "area": {
        "acronym": "rfceditor",
        "name": "RFC Editor"
      },
      "authors": [
        {
          "affiliation": null,
          "name": "P. Hoffman"
        }
      ],
      "doc_id": "doc-164836",
      "group": {
        "acronym": "rswg",
        "name": "RFC Series Working Group",
        "type": "edwg"
      },
      "keywords": [
        "non-ASCII"
      ],
      "obsoleted": false,
      "obsoleted_by": [],
      "pages": 6,
      "publication_date_unix": 1796943047,
      "published": "2026-12-10",
      "rfc_number": 10107,
      "status": {
        "name": "Informational",
        "slug": "inf"
      },
      "stream": {
        "name": "Editorial",
        "slug": "editorial"
      },
      "title": "Text in RFCs",
      "updated": false,
      "updated_by": [],
      "url": "https://www.rfc-editor.org/info/rfc10107/"
    }
  ],
  "source_url": "https://www.rfc-editor.org/search/?q=*",
  "total": 8305
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of RFC records matching the query and filter criteria. |
| `page` | Current 1-based page number of the returned result set. |
| `next_page` | Next page number to request, or null if on the final page. |
| `records[].rfc_number` | Numeric identifier of the published RFC document. |
| `records[].title` | Full title of the RFC document. |
| `records[].abstract` | Text summary and abstract describing the scope of the RFC. |
| `records[].published` | Publication date of the document formatted as YYYY-MM-DD. |
| `records[].status.name` | Official standardization status name, such as Proposed Standard or Informational. |
| `records[].obsoleted` | Boolean flag indicating whether this RFC has been superseded by a newer document. |
| `facets.status[].count` | Number of matching documents categorized under a specific status value. |

### Notes

- Date filters `published_from` and `published_to` require exact `YYYY-MM-DD` strings.
- Obsoleted RFCs are omitted from results by default unless `include_obsoleted` is set to `true`.
- Pagination is 1-based and supports up to 50 results per page using `per_page`.
- Retrieve complete document details or raw content by passing `records[].rfc_number` to [rfc-editor/get-rfc](get-rfc.md) or [rfc-editor/get-rfc-text](get-rfc-text.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/search-rfcs.json`](../../../catalog/models/rfc-editor/search-rfcs.json) · Store page: https://www.sandbase.ai/model/rfc-editor/search-rfcs
