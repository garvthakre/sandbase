# Utah Business Registration Get Filing History API: pricing, parameters and code examples

`businessregistration-utah/get-filing-history` · data API · Utah Business Registration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/utah-business-registration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=businessregistration-utah%2Fget-filing-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a business_id from search_entities and need the chronological filings of the entity (formation, annual reports, amendments, dissolution).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fget-filing-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fget-filing-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "businessregistration-utah/get-filing-history", "business_id": "6296390"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('businessregistration-utah/get-filing-history', {'business_id': '6296390'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("businessregistration-utah/get-filing-history", {
  "business_id": "6296390"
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
	result, err := c.Run(ctx, "businessregistration-utah/get-filing-history", sandbase.Params{
		"business_id": "6296390",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/businessregistration-utah/get-filing-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of the filing history grid (10 rows per page).  |
| `business_id` | string | yes | The registry's internal business id (digits), or a pasted BusinessSearch/BusinessInformation URL carrying businessId=.  |
| `reservation_id` | string |  | For Name Reservation rows: the reservation_id of the search row. Omit (or pass 0) for entities. Pattern: ^[0-9]{1,12}$.  |

## Details

This endpoint retrieves paginated filing history records for a registered Utah business entity or name reservation. It requires a registry business ID or reservation ID and returns file dates, document types, filing numbers, and document download request parameters. Results are returned in chronological pages of 10 records.

### Use cases

- Auditing an entity's statutory compliance and historical annual report submissions.
- Reviewing historical amendments, mergers, or dissolution filings during due diligence.
- Extracting the form payload and URL needed to retrieve filing document PDFs directly from the registry.
- Tracking filing approval statuses and effective dates over the lifecycle of a business.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/businessregistration-utah/get-filing-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_id": "6296390"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_id` | string | Yes | The registry's internal business id (digits), or a pasted BusinessSearch/BusinessInformation URL carrying businessId=. |
| `page` | number | No | 1-based page of the filing history grid (10 rows per page). |
| `reservation_id` | string | No | For Name Reservation rows: the reservation_id of the search row. Omit (or pass 0) for entities. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "business_id": "6296390",
  "count": 10,
  "entity_name": "ADOBE INC.",
  "filings": [
    {
      "document_request": {
        "form": {
          "hdFilingId": "6146392",
          "hdFilingName": "Annual Report",
          "hdIsOnline": "true",
          "hdTransactionID": "1196956",
          "hdnOCHistoryId": "0"
        },
        "method": "POST",
        "url": "https://businessregistration.utah.gov/BusinessSearch/DownloadReportForExternalFilingHistory"
      },
      "document_type": "Annual Report",
      "effective_date": "07/08/2026 04:22 AM",
      "effective_date_iso": "2026-07-08",
      "file_date": "07/08/2026 04:22 AM",
      "file_date_iso": "2026-07-08",
      "filing_id": "6146392",
      "filing_number": "2607081086084B",
      "filing_status": "Approved",
      "oc_history_id": "0",
      "source": "External",
      "transaction_id": "1196956"
    }
  ],
  "items_from": 1,
  "items_to": 10,
  "observed_at_ms": 1798473434059,
  "page": 1,
  "page_count": 2,
  "reservation_id": null,
  "source_url": "https://businessregistration.utah.gov/BusinessSearch/BusinessInformation?businessId=6296390",
  "total": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filings[].document_type` | The classification of the filing, such as "Annual Report". |
| `filings[].file_date_iso` | The date the filing was submitted, formatted as an ISO 8601 calendar date (YYYY-MM-DD). |
| `filings[].filing_number` | The unique tracking or document number assigned to the filing by the registry. |
| `filings[].filing_status` | The processing status of the document, such as "Approved". |
| `filings[].document_request.url` | The POST endpoint URL used by the registry to generate the filing PDF. |
| `filings[].document_request.form` | An object containing the key-value form fields required to download the filing document PDF. |
| `page` | The current 1-based page index of the results. |
| `total` | The total number of filings on record for the entity. |

### Notes

- Obtain an entity's identifier using [businessregistration-utah/search-entities](search-entities.md) or look up entity details using [businessregistration-utah/get-entity](get-entity.md).
- Results are fixed at 10 items per page; pass the 1-based `page` parameter to navigate additional records.
- For Name Reservation records, provide the `reservation_id` from the search response instead of `business_id`.
- Returns a `not_found` error if the provided `business_id` does not exist in the registry.
- Data comes from Utah business registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/businessregistration-utah/get-filing-history.json`](../../../catalog/models/businessregistration-utah/get-filing-history.json) · Store page: https://www.sandbase.ai/model/businessregistration-utah/get-filing-history
