# Regulations.gov Comments API: pricing, parameters and code examples

`regulations/comments` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fcomments#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Enumerate who commented on a docket or document, then read a comment with `comment`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fcomments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fcomments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/comments", "docket_id": "EPA-HQ-OAR-2024-0358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/comments', {'docket_id': 'EPA-HQ-OAR-2024-0358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/comments", {
  "docket_id": "EPA-HQ-OAR-2024-0358"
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
	result, err := c.Run(ctx, "regulations/comments", sandbase.Params{
		"docket_id": "EPA-HQ-OAR-2024-0358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/comments` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records.  |
| `sort` | string |  | Sort.  |
| `agency_id` | string |  | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$.  |
| `docket_id` | string |  | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |
| `page_size` | number |  | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250).  |
| `posted_to` | string |  | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `document_id` | string |  | Only comments filed on this document; resolved to `filter[commentOnId]`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |
| `posted_from` | string |  | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `search_term` | string |  | Search term.  |
| `last_modified_from` | string |  | `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS` (UTC), inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}( [0-9]{2}:[0-9]{2}:[0-9]{2})?$.  |
| `comment_on_object_id` | string |  | The 16-hex objectId of the document commented on (`document.object_id`); alternative to `document_id`. Pattern: ^[0-9a-f]{16}$.  |

## Details

This API lists public comments submitted on Regulations.gov filtered by docket, document, agency, keyword, or date range. Every request requires at least one filter parameter, such as docket_id, document_id, or agency_id. Responses include comment metadata, submitter titles, agency breakdowns, and pagination controls.

### Use cases

- Enumerate all public comments submitted on a specific regulatory docket.
- Monitor new public submissions for a proposed rule using posted or last-modified date filters.
- Search for public feedback containing specific keywords across agency rulemakings.
- Collect comment identifiers to retrieve detailed submission text and attachments using [regulations/comment](comment.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/comments" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"docket_id": "EPA-HQ-OAR-2024-0358"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_id` | string | No | Agency acronym as regulations.gov uses it (`EPA`, `FDA`, `DOT`); see `agencies`. Pattern: ^[A-Za-z0-9-]{1,20}$. |
| `comment_on_object_id` | string | No | The 16-hex objectId of the document commented on (`document.object_id`); alternative to `document_id`. Pattern: ^[0-9a-f]{16}$. |
| `docket_id` | string | No | Regulations.gov docket id, e.g. `EPA-HQ-OAR-2024-0358`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `document_id` | string | No | Only comments filed on this document; resolved to `filter[commentOnId]`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `last_modified_from` | string | No | `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS` (UTC), inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}( [0-9]{2}:[0-9]{2}:[0-9]{2})?$. |
| `page` | number | No | 1-based page number. Regulations.gov serves at most 40 pages per filter set; narrow the filters (dates) to reach deeper records. |
| `page_size` | number | No | Records per page, 5-250 (regulations.gov refuses fewer than 5 and more than 250). |
| `posted_from` | string | No | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `posted_to` | string | No | `YYYY-MM-DD`, inclusive. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `search_term` | string | No | Search term. |
| `sort` | string | No | Sort. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_counts": [
    {
      "agency_id": "EPA",
      "count": 21
    }
  ],
  "comment_on_object_id": null,
  "comments": [
    {
      "agency_id": "EPA",
      "comment_id": "EPA-HQ-OAR-2024-0358-0119",
      "document_type": "Public Submission",
      "last_modified_date": "2026-11-11T02:08:38Z",
      "object_id": "09000064b96d6892",
      "posted_date": "2026-11-10T05:00:00Z",
      "title": "Comment submitted by Steve Wolff",
      "url": "https://www.regulations.gov/comment/EPA-HQ-OAR-2024-0358-0119",
      "withdrawn": false
    }
  ],
  "has_next": false,
  "next_page": null,
  "observed_at_ms": 1798476740687,
  "page": 1,
  "page_size": 25,
  "source_url": "https://api.regulations.gov/v4/comments?filter%5BdocketId%5D=EPA-HQ-OAR-2024-0358&sort=-postedDate&page%5Bsize%5D=25&page%5Bnumber%5D=1",
  "total_count": 21,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of posted comments matching the applied search filters. |
| `total_pages` | Total number of pagination pages available based on the requested page_size. |
| `agency_counts[].agency_id` | Acronym of the federal agency that received the comments. |
| `agency_counts[].count` | Number of matching comments associated with the agency. |
| `comments[].comment_id` | Unique Regulations.gov identifier for the public comment. |
| `comments[].title` | Title or submitter description assigned to the comment. |
| `comments[].posted_date` | UTC timestamp in ISO 8601 format when the comment was published. |
| `comments[].last_modified_date` | UTC timestamp in ISO 8601 format indicating the last modification time of the comment record. |
| `comments[].object_id` | Internal 16-character hexadecimal identifier for the comment object. |
| `comments[].withdrawn` | Boolean indicating whether the comment has been removed or withdrawn from public display. |

### Notes

- At least one filter parameter (such as docket_id, document_id, comment_on_object_id, agency_id, or search_term) must be provided.
- The page_size parameter must be an integer between 5 and 250.
- Regulations.gov caps results at 40 pages per query; paginate larger datasets by sorting on lastModifiedDate and advancing last_modified_from.
- Full comment contents and document attachments can be fetched using the comment_id with [regulations/comment](comment.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/comments.json`](../../../catalog/models/regulations/comments.json) · Store page: https://www.sandbase.ai/model/regulations/comments
