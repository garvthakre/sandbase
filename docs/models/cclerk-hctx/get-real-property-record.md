# Harris County Clerk records search Get Real Property Record API: pricing, parameters and code examples

`cclerk-hctx/get-real-property-record` · data API · Harris County Clerk records search · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/harris-county-clerk-records-search.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cclerk-hctx%2Fget-real-property-record#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a Harris County Clerk file number and need the indexed recording.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fget-real-property-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cclerk-hctx%2Fget-real-property-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cclerk-hctx/get-real-property-record", "file_number": "RP-2026-375745"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cclerk-hctx/get-real-property-record', {'file_number': 'RP-2026-375745'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cclerk-hctx/get-real-property-record", {
  "file_number": "RP-2026-375745"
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
	result, err := c.Run(ctx, "cclerk-hctx/get-real-property-record", sandbase.Params{
		"file_number": "RP-2026-375745",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cclerk-hctx/get-real-property-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `file_number` | string | yes | Recording file number, e.g. RP-2026-375745. Pattern: ^[A-Za-z0-9-]{1,20}$.  |

## Details

This API retrieves a single Harris County, Texas real property recording using its unique file number. It returns instrument details including recording dates, document types, party names with their legal roles, legal property descriptions, and a direct link to the recorded document images. The endpoint requires only the recording's alphanumeric file number.

### Use cases

- Retrieve grantor and grantee names for a specific deed file number during title verification.
- Check property legal descriptions such as block, lot, and subdivision for recorded land documents.
- Obtain the official document viewing URL and page count for recorded instruments in Harris County.
- Confirm recording dates and instrument classifications after locating a file number via property index searches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cclerk-hctx/get-real-property-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"file_number": "RP-2026-375745"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file_number` | string | Yes | Recording file number, e.g. RP-2026-375745. Pattern: ^[A-Za-z0-9-]{1,20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798473572902,
  "record": {
    "document_access": "registered_login_required",
    "document_url": "https://www.cclerk.hctx.net/applications/websearch/EComm/ViewEdocs.aspx?ID=ihpahpMbvcoWkF5RdbzIVf1JK3STjBfyXCCiXbmP04f9wrWFFkv3vmN9bJbn4cAiAizA7BCV5LgisL86I9...",
    "file_date": "09/15/2026",
    "file_date_iso": "2026-09-15",
    "file_number": "RP-2026-375745",
    "film_code": "RP-2026-375745",
    "has_related_documents": true,
    "instrument_type": "DEED",
    "legal_descriptions": [
      {
        "abstract": null,
        "block": "9",
        "comment": null,
        "description": "DEERBROOK ESTATES AMEDING PLAT NO 1",
        "lot": "20",
        "misc": null,
        "outlot": null,
        "reserve": null,
        "section": "1",
        "tract": null,
        "unit": null
      }
    ],
    "page": null,
    "page_count": 7,
    "parties": [
      {
        "name": "LYONS DONALD A SR",
        "role": "Grantor"
      }
    ],
    "volume": null
  },
  "results_url": "https://www.cclerk.hctx.net/applications/websearch/RP_R.aspx?ID=ELD/2XNlulRHzKZT6qnlkv/ScMAfrY1pAXmQDiOW/H4KpTjLyq1XeOmvqdEZJTWB80480ANQQbs4KTd8s4DAZZPkOFY1D...",
  "source": "https://www.cclerk.hctx.net/applications/websearch/RP.aspx"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds recording when the property record data was fetched. |
| `record.file_number` | The official Harris County Clerk recording file number matching the request. |
| `record.file_date_iso` | The date the document was recorded, formatted as an ISO 8601 string (YYYY-MM-DD). |
| `record.instrument_type` | The classification of the recorded real property document, such as DEED or LIEN. |
| `record.document_url` | Direct URL to view the scanned document on the Harris County Clerk site, requiring registered user login. |
| `record.page_count` | Total number of pages contained in the recorded document. |
| `record.parties[].name` | Full legal name of an individual or entity listed on the recording. |
| `record.parties[].role` | Legal role of the party on the instrument, such as Grantor or Grantee. |
| `record.legal_descriptions[].description` | Subdivision or parcel description associated with the property. |
| `record.has_related_documents` | Boolean flag indicating whether other indexed filings are linked to this instrument. |

### Notes

- The `file_number` parameter accepts alphanumeric characters and hyphens up to 20 characters (for example, `RP-2026-375745`).
- If the file number does not exist in the clerk's index, the API indicates `not_found`.
- Accessing the imaged document at `record.document_url` requires an authenticated login on the county clerk portal.
- To discover file numbers using property names or dates, use [cclerk-hctx/search-real-property](search-real-property.md).
- Data comes from Harris County Clerk records search and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cclerk-hctx/get-real-property-record.json`](../../../catalog/models/cclerk-hctx/get-real-property-record.json) · Store page: https://www.sandbase.ai/model/cclerk-hctx/get-real-property-record
