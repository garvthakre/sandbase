# FCC Equipment Authorization Search Grantees API: pricing, parameters and code examples

`apps-fcc/search-grantees` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Fsearch-grantees#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve a company to its grantee code(s) before an FCC ID search, or to look up who holds a grantee code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fsearch-grantees#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fsearch-grantees#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/search-grantees", "grantee_code": "IPH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/search-grantees', {'grantee_code': 'IPH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/search-grantees", {
  "grantee_code": "IPH"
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
	result, err := c.Run(ctx, "apps-fcc/search-grantees", sandbase.Params{
		"grantee_code": "IPH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/search-grantees` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `frn` | string |  | FCC Registration Number.  |
| `city` | string |  | City.  |
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page.  |
| `zip_code` | string |  | Zip code.  |
| `page_size` | number |  | Rows per page (the form's show_records; 500 accepted by the site).  |
| `grantee_code` | string |  | Exact grantee code, e.g. IPH.  |
| `grantee_name` | string |  | Grantee name prefix, e.g. Garmin.  |

## Details

This API searches the FCC Equipment Authorization System grantee registry and returns company registration profiles, grantee codes, contact personnel, and postal addresses. Queries can be filtered by grantee code, company name prefix, FCC Registration Number (FRN), city, or ZIP code.

### Use cases

- Resolve a company name to its FCC grantee code prior to querying equipment authorizations.
- Look up the legal business name, contact person, and address assigned to an unknown grantee code.
- Find all registered equipment authorization applicants operating within a specific city or ZIP code.
- Locate the direct URL and internal applicant ID for a grantee's FCC exhibit documents.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/search-grantees" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grantee_code": "IPH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City. |
| `cursor` | string | No | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page. |
| `frn` | string | No | FCC Registration Number. |
| `grantee_code` | string | No | Exact grantee code, e.g. IPH. |
| `grantee_name` | string | No | Grantee name prefix, e.g. Garmin. |
| `page_size` | number | No | Rows per page (the form's show_records; 500 accepted by the site). |
| `zip_code` | string | No | Zip code. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from_record": 1,
  "grantees": [
    {
      "applicant_id": "6860",
      "attachments_url": "https://apps.fcc.gov/oetcf/eas/reports/GranteeViewExhibitReport.cfm?mode=Exhibits&calledFromFrame=N&RequestTimeout=500&applicant_id=6860",
      "city": "Olathe",
      "contact_name": "Ben Karsak",
      "country": "United States",
      "date_received": "1998-04-14",
      "grantee_code": "IPH",
      "grantee_name": "Garmin International Inc",
      "mailing_address": null,
      "po_box": null,
      "state": "Kansas",
      "zip_code": "66062"
    }
  ],
  "observed_at_ms": 1798442245920,
  "source_url": "https://apps.fcc.gov/oetcf/eas/reports/GranteeSearchResult.cfm?tcb_code=",
  "to_record": 1,
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `grantees[].grantee_code` | The unique 3- or 5-character alphanumeric identifier assigned by the FCC to the grantee. |
| `grantees[].grantee_name` | The registered legal entity or business name of the grantee. |
| `grantees[].applicant_id` | The internal FCC numeric identifier for the applicant, used to locate exhibit filings. |
| `grantees[].contact_name` | The name of the designated representative or contact person for the grantee. |
| `grantees[].date_received` | The registration date on file with the FCC, formatted as YYYY-MM-DD. |
| `grantees[].city` | The city of the grantee's registered physical or mailing address. |
| `grantees[].state` | The state or region of the grantee's registered address. |
| `grantees[].country` | The country of the grantee's registered address. |
| `grantees[].attachments_url` | A direct URL linking to the FCC's hosted exhibit report for this applicant. |
| `total_count` | The total number of grantee records matching the search criteria. |

### Notes

- The grantee_name parameter functions as a prefix search rather than an exact match.
- Pagination is handled using page_size and a 1-based record offset passed into the cursor parameter.
- Queries yielding no matching records return a 200 response with an empty grantees list and total_count set to 0.
- Obtained grantee codes can be used to query device certifications in [lookup-fcc-id](lookup-fcc-id.md) or [search-authorizations](search-authorizations.md).
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/search-grantees.json`](../../../catalog/models/apps-fcc/search-grantees.json) · Store page: https://www.sandbase.ai/model/apps-fcc/search-grantees
