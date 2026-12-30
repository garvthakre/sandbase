# Column public notices Records Get API: pricing, parameters and code examples

`api-column-us/records-get` · data API · Column public notices · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/column-public-notices.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=api-column-us%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Re-read one record seen in records_list or search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=api-column-us%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "api-column-us/records-get", "id": "XSOrEygbZaFkiyuQXqTR-2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('api-column-us/records-get', {'id': 'XSOrEygbZaFkiyuQXqTR-2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("api-column-us/records-get", {
  "id": "XSOrEygbZaFkiyuQXqTR-2"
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
	result, err := c.Run(ctx, "api-column-us/records-get", sandbase.Params{
		"id": "XSOrEygbZaFkiyuQXqTR-2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/api-column-us/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Run id `<noticeId>-<n>` or bare notice id. Pattern: ^[A-Za-z0-9_-]{10,40}$.  |
| `state` | string |  | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`).  |
| `noticetype` | string |  | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`).  |

## Details

This API retrieves public notice records using a specific Column notice or run identifier. Requests require the record ID, US state, and exact notice type to locate and scan the relevant data segment. Passing a run ID returns a single publication instance, while a bare notice ID returns all runs associated with that notice.

### Use cases

- Fetch the full text and metadata of a specific notice identified during a bulk search.
- Retrieve all historical publication runs for a single base notice ID across its run schedule.
- Extract verified buyer contact details and document links from a known RFP or procurement notice.
- Re-verify the active publication status and newspaper details for an archived notice.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/api-column-us/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "XSOrEygbZaFkiyuQXqTR-2", "noticetype": "Request for Proposal", "state": "Montana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Run id `<noticeId>-<n>` or bare notice id. Pattern: ^[A-Za-z0-9_-]{10,40}$. |
| `noticetype` | string | No | Notice type exactly as Column indexes it (`facets` with facet=noticetype lists them, e.g. `Request for Proposal`, `Invitation to Bid`, `RFQ (Request for Qualifications)`). |
| `state` | string | No | US state name exactly as Column indexes it (`facets` with facet=state lists the 54 values, e.g. `Montana`, `Texas`, `DC`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id": "XSOrEygbZaFkiyuQXqTR-2",
  "match": "run",
  "notice_id": "XSOrEygbZaFkiyuQXqTR",
  "observed_at_ms": 1798476689769,
  "publication_id": "c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
  "record_count": 2099,
  "records": [
    {
      "api_url": "https://api.column.us/v1/column/default/search/public-notices",
      "buyer": "CITY AND COUNTY OF BUTTE-SILVER BOW",
      "buyer_type": "city",
      "category": "Request for Proposal",
      "combo": 0,
      "contact": {
        "emails": [
          "syoung@bsb.mt.gov"
        ],
        "phones": [
          "(406) 497-6256"
        ]
      },
      "description": "RFP for Improving Cadastral Framework, Corner Recordation for Butte-Silver Bow\n\n\n\nCITY AND COUNTY OF BUTTE-SILVER BOW\n\nREQUEST FOR PROPOSALS\n\nImproving MSDI ...",
      "document_urls": [
        "https://www.co.silverbow.mt.us/bids.aspx"
      ],
      "due_at": null,
      "entities": null,
      "filer": "1LtcmFtzqrw4GHH7JD77",
      "highlighted_text": null,
      "newspaper": "Montana Standard",
      "notice_id": "XSOrEygbZaFkiyuQXqTR",
      "paper_county": "Silver Bow",
      "pdf_url": null,
      "posted_at": "2026-11-07",
      "posted_at_ms": 1794009600000,
      "provenance": {
        "buyer": "derived",
        "buyer_type": "derived",
        "contact": "derived"
      },
      "publication_id": "c98d0c453a36312130423a3310bc4fdcbd26327c57520da16b94fa8d8ad6757c",
      "retrieved_at": "2026-12-28T16:51:29Z",
      "run_index": 2,
      "solicitation_number": null,
      "source_record_id": "XSOrEygbZaFkiyuQXqTR-2",
      "source_url": "https://billingsgazette.column.us/search?activeNotice=XSOrEygbZaFkiyuQXqTR-2",
      "state": "Montana",
      "status": null,
      "title": "RFP for Improving Cadastral Framework, Corner Recordation for Butte-Silver Bow"
    }
  ],
  "retrieved_at": "2026-12-28T16:51:29Z",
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
| `id` | The notice or run identifier requested in the query. |
| `match` | Indicates whether the query matched a specific 'run' or the broader base notice. |
| `publication_id` | Hexadecimal hash identifying the scanned publication segment for the state and notice type. |
| `records[].notice_id` | The root notice identifier shared across all publication runs of the notice. |
| `records[].source_record_id` | The specific run identifier in `<noticeId>-<n>` format. |
| `records[].posted_at` | The publication date of the notice run formatted as YYYY-MM-DD. |
| `records[].description` | The full textual body and legal copy of the published notice. |
| `records[].contact.emails[]` | Email addresses extracted from the notice for procurement or inquiry contacts. |
| `records[].document_urls[]` | External URLs linked within the notice body pointing to plans, specs, or bidding portals. |

### Notes

- The `state` and `noticetype` parameters must match Column's indexing exactly; accepted values can be checked via [api-column-us/facets](facets.md).
- If the record ID does not exist within the specified state and notice type segment, the endpoint returns a not-found error.
- Supplying a bare notice ID without the hyphenated run suffix returns every indexed publication run under that notice inside the `records` array.
- Use [api-column-us/records-list](records-list.md) or [api-column-us/search](search.md) to discover valid notice and run IDs.
- Data comes from Column public notices and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/api-column-us/records-get.json`](../../../catalog/models/api-column-us/records-get.json) · Store page: https://www.sandbase.ai/model/api-column-us/records-get
