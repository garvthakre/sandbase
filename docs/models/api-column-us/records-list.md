# Column public notices Records List API: pricing, parameters and code examples

`api-column-us/records-list` · data API · Column public notices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/column-public-notices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-column-us%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A complete snapshot of a segment for a downstream combiner.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-column-us/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-column-us/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-column-us/records-list", {});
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
	result, err := c.Run(ctx, "api-column-us/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-column-us/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state` | string |  | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`).  |
| `cursor` | string |  | next_cursor from the previous page of the same segment and page_size. Carries the pinned publication_id.  |
| `page_size` | number |  | Runs per page. The whole segment is fetched regardless; this only sizes the returned slice.  |
| `noticetype` | string |  | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`).  |
| `published_to` | string |  | Latest run date (UTC calendar day, inclusive). Not before published_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest run date (UTC calendar day, inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves paginated lists of public notice runs for a specific segment defined by a US state and notice type, with optional publication date filters. Each call returns up to 1,000 records sorted ascending by publication timestamp and notice run ID. It includes detailed metadata such as notice text, buyer details, associated newspapers, solicitation numbers, and provenance tags.

### Use cases

- Export full historical snapshots of state-level RFPs and bids to feed downstream procurement databases.
- Track public notice publication runs across local newspapers for specific public agencies.
- Ingest procurement contact emails and phone numbers extracted from published legal notices.
- Monitor changes and updates to public solicitations across specific publication date ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-column-us/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page of the same segment and page_size. Carries the pinned publication_id. |
| `noticetype` | string | No | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`). |
| `page_size` | number | No | Runs per page. The whole segment is fetched regardless; this only sizes the returned slice. |
| `published_from` | string | No | Earliest run date (UTC calendar day, inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest run date (UTC calendar day, inclusive). Not before published_from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `state` | string | No | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_cursor": "v1.af30daf290931a1a.1000.c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
  "observed_at_ms": 1798473392801,
  "offset": 0,
  "page_size": 1000,
  "publication_id": "c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
  "record_count": 2099,
  "records": [
    {
      "api_url": "https://api.column.us/v1/column/default/search/public-notices",
      "buyer": "Wildrose Fire Protection District",
      "buyer_type": "special-district",
      "category": "Request for Proposal",
      "combo": 0,
      "contact": {
        "emails": [
          "info@questcdn.com"
        ],
        "phones": [
          "952-233-1632"
        ]
      },
      "description": "\n\nADVERTISEMENT FOR BIDS\n\n\n\n\nWildrose Fire Protection District\n\nWildrose Firehall Addition\n\nWildrose, ND\n\n\n\n\nSealed Lump Sum Bids will be received for Wildro...",
      "document_urls": [
        "https://www.questcdn.com"
      ],
      "due_at": "2023-01-24",
      "entities": {
        "agency_name": "Wildrose Fire Protection District",
        "bid_number": "8349037",
        "due_date_raw": "2023-01-24T14:00:00Z",
        "due_date_standardized": "2023-01-24T12:00:00.000Z",
        "project_name": "Wildrose Firehall Addition"
      },
      "filer": "bAe7lLHZXyeXcOvW1eAx",
      "highlighted_text": null,
      "newspaper": "Sidney Herald",
      "notice_id": "alO45E0jB7kzYKRXfSo1",
      "paper_county": "Richland",
      "pdf_url": null,
      "posted_at": "2022-12-21",
      "posted_at_ms": 1671580800000,
      "provenance": {
        "buyer": "source",
        "buyer_type": "derived",
        "contact": "derived",
        "due_at": "source",
        "solicitation_number": "source",
        "status": "derived"
      },
      "publication_id": "c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
      "retrieved_at": "2026-12-28T15:56:32Z",
      "run_index": 0,
      "solicitation_number": "8349037",
      "source_record_id": "alO45E0jB7kzYKRXfSo1-0",
      "source_url": "https://billingsgazette.column.us/search?activeNotice=alO45E0jB7kzYKRXfSo1-0",
      "state": "Montana",
      "status": "closed",
      "title": "ADVERTISEMENT FOR BIDS"
    }
  ],
  "retrieved_at": "2026-12-28T15:56:32Z",
  "returned": 1000,
  "segment": {
    "noticetype": "Request for Proposal",
    "published_from": null,
    "published_to": null,
    "state": "Montana"
  },
  "source_url": "https://api.column.us/v1/column/default/search/public-notices"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | Pagination cursor string for retrieving the next slice of results, encoding the pinned publication ID and offset. |
| `publication_id` | SHA-256 hash representing the full snapshot state of the segment at retrieval time. |
| `record_count` | Total number of notice runs available across the entire matching segment. |
| `records[].source_record_id` | Unique identifier for the individual notice publication run, composed of the notice ID and run index. |
| `records[].notice_id` | Unique identifier for the parent public notice. |
| `records[].buyer` | Name of the government agency or organization issuing the notice. |
| `records[].posted_at` | Publication date of the specific notice run in YYYY-MM-DD format. |
| `records[].due_at` | Submission deadline for the solicitation in YYYY-MM-DD format, or null if not specified. |
| `records[].contact.emails[]` | Email addresses extracted from the notice text or metadata for inquiries. |
| `records[].provenance.buyer` | Origin of the buyer field, indicating whether it was directly provided by the source or derived. |

### Notes

- Valid values for `state` and `noticetype` must match exact indexed strings, which can be discovered using [api-column-us/facets](facets.md).
- Every page request recalculates the segment SHA-256; if the publication updates between pages, the API returns an `invalid_input` error with code `publication_changed`, requiring pagination to restart from the beginning.
- Segments are capped at 10,000 runs; if a segment reaches this limit, split the requests into narrower windows using `published_from` and `published_to` (YYYY-MM-DD format).
- To retrieve individual notice details by ID rather than a segment list, use [api-column-us/records-get](records-get.md).
- Data comes from Column public notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-column-us/records-list.json`](../../../catalog/models/api-column-us/records-list.json) · Store page: https://www.sandbase.ai/model/api-column-us/records-list
