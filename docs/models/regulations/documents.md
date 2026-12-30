# Regulations.gov Documents API: pricing, parameters and code examples

`regulations/documents` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fdocuments#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List what a docket contains, find the rule or proposed rule behind a Federal Register number, or find documents open for comment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocuments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocuments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/documents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/documents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/documents", {});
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
	result, err := c.Run(ctx, "regulations/documents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records.  |
| `sort` | string |  | Sort.  |
| `agency_id` | string |  | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `docket_id` | string |  | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |
| `page_size` | number |  | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250).  |
| `posted_to` | string |  | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `fr_doc_num` | string |  | Federal Register document number, e.g. `2024-31227`. Pattern: ^[A-Za-z0-9]{1,4}-[0-9]{1,7}$.  |
| `posted_from` | string |  | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `search_term` | string |  | Search term.  |
| `document_type` | array |  | One or more regulations.gov document types.  |
| `within_comment_period` | boolean |  | True: only documents whose comment period is open now.  |

## Details

Returns a paginated list of regulatory documents, metadata, and category totals from Regulations.gov. It accepts search filters such as agency ID, docket ID, Federal Register document number, keywords, document types, date ranges, and comment period status.

### Use cases

- List all regulatory notices, proposed rules, or final rules published under a specific docket ID.
- Look up the Regulations.gov document associated with a specific Federal Register publication number.
- Find all documents currently open for public comment across a specific agency.
- Track newly posted regulatory documents by filtering for a recent posted-date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `docket_id` | string | No | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `document_type` | array<string> | No | One or more regulations.gov document types. |
| `fr_doc_num` | string | No | Federal Register document number, e.g. `2024-31227`. Pattern: ^[A-Za-z0-9]{1,4}-[0-9]{1,7}$. |
| `page` | number | No | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records. |
| `page_size` | number | No | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250). |
| `posted_from` | string | No | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `posted_to` | string | No | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `search_term` | string | No | Search term. |
| `sort` | string | No | Sort. |
| `within_comment_period` | boolean | No | True: only documents whose comment period is open now. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "document_type_counts": [
    {
      "count": 737119,
      "label": "Other"
    }
  ],
  "documents": [
    {
      "agency_id": "FERC",
      "allow_late_comments": false,
      "comment_end_date": "2027-02-27T04:59:59Z",
      "comment_start_date": "2026-12-28T05:00:00Z",
      "docket_id": null,
      "document_id": "FERC-2026-7592-0001",
      "document_type": "Notice",
      "fr_doc_num": "2026-26310",
      "last_modified_date": "2026-12-28T18:25:37Z",
      "object_id": "09000064b97e0b57",
      "open_for_comment": true,
      "posted_date": "2026-12-28T05:00:00Z",
      "subtype": null,
      "title": "Commission Information Collection Activities (Ferc-583); Comment Request; Extension",
      "url": "https://www.regulations.gov/document/FERC-2026-7592-0001",
      "withdrawn": false,
      "within_comment_period": true
    }
  ],
  "has_next": true,
  "next_page": 2,
  "observed_at_ms": 1798473453753,
  "page": 1,
  "page_size": 25,
  "source_url": "https://api.regulations.gov/v4/documents?sort=-postedDate&page%5Bsize%5D=25&page%5Bnumber%5D=1",
  "total_count": 2008678,
  "total_pages": 40
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of documents matching the filter criteria across all available pages. |
| `document_type_counts[].label` | Name of the document category, such as 'Notice', 'Other', or 'Supporting & Related Material'. |
| `document_type_counts[].count` | Total number of documents matching the search criteria that fall under this specific category. |
| `documents[].document_id` | Unique Regulations.gov identifier for the document, such as 'FERC-2026-7592-0001'. |
| `documents[].agency_id` | Acronym of the federal agency responsible for the document, such as 'FERC' or 'SEC'. |
| `documents[].fr_doc_num` | Federal Register publication document number, or null if not applicable. |
| `documents[].posted_date` | ISO 8601 UTC timestamp indicating when the document was posted to Regulations.gov. |
| `documents[].open_for_comment` | Boolean indicating whether the document is currently accepting public comments. |
| `documents[].comment_end_date` | ISO 8601 UTC timestamp indicating when the public comment period closes, or null if no deadline is set. |
| `has_next` | Boolean indicating whether another page of results is available. |

### Notes

- Pagination is 1-based and strictly limited to 40 pages per query; narrow date windows using `posted_from` and `posted_to` (`YYYY-MM-DD`) to access older or deeper records.
- Page size (`page_size`) must be an integer between 5 and 250 records per request.
- Agency acronyms passed to `agency_id` must match Regulations.gov identifiers, which can be verified using [regulations/agencies](agencies.md).
- To retrieve individual document content or download attached files, use [regulations/document](document.md) with a specific `document_id`.
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/documents.json`](../../../catalog/models/regulations/documents.json) · Store page: https://www.sandbase.ai/model/regulations/documents
