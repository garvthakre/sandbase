# Lobbying Disclosure Act filings Report Details API: pricing, parameters and code examples

`lda/get-filing` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fget-filing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a filing UUID or an lda.gov filing link and need its full contents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-filing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-filing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/get-filing", "filing_uuid": "aa78f8fd-3392-4a53-abf6-ba906fdccf57"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/get-filing', {'filing_uuid': 'aa78f8fd-3392-4a53-abf6-ba906fdccf57'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/get-filing", {
  "filing_uuid": "aa78f8fd-3392-4a53-abf6-ba906fdccf57"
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
	result, err := c.Run(ctx, "lda/get-filing", sandbase.Params{
		"filing_uuid": "aa78f8fd-3392-4a53-abf6-ba906fdccf57",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/get-filing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to filing_uuid: a pasted https://lda.gov/filings/public/filing/{uuid}/print/ or https://lda.gov/api/v1/filings/{uuid}/ link (lda.senate.gov links are accepted too).  |
| `filing_uuid` | string |  | Filing UUID from search_filings. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$.  |

## Details

This API retrieves the full details of a single Lobbying Disclosure Act (LD-1 or LD-2) filing. It requires either a filing UUID or a public lda.gov filing link as an input parameter. The response includes registrant and client metadata, filing dates and types, financial disclosures, and specific lobbying activities with associated lobbyists.

### Use cases

- Review specific issue codes, descriptions, and lobbyists disclosed in a quarterly LD-2 activity report.
- Verify client details, registration effective dates, and contact information on an initial LD-1 registration.
- Inspect covered government positions previously held by individual lobbyists listed on a filing.
- Retrieve the direct printable document URL and posting timestamp for archival verification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/get-filing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filing_uuid": "aa78f8fd-3392-4a53-abf6-ba906fdccf57"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filing_uuid` | string | No | Filing UUID from search_filings. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$. |
| `url` | string | No | Alternative to filing_uuid: a pasted https://lda.gov/filings/public/filing/{uuid}/print/ or https://lda.gov/api/v1/filings/{uuid}/ link (lda.senate.gov links are accepted too). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filing": {
    "affiliated_organizations": [],
    "client": {
      "client_government_entity": null,
      "client_id": 63549,
      "client_self_select": false,
      "country": "US",
      "country_display": "United States of America",
      "effective_date": "2025-01-03",
      "general_description": "technology",
      "id": 63549,
      "name": "GOOGLE CLIENT SERVICES LLC",
      "ppb_country": "US",
      "ppb_country_display": "United States of America",
      "ppb_state": "DC",
      "ppb_state_display": "District of Columbia",
      "state": "DC",
      "state_display": "District of Columbia",
      "url": "https://lda.gov/api/v1/clients/63549/"
    },
    "conviction_disclosures": [],
    "dt_posted": "2025-01-14T09:53:08-05:00",
    "expenses": null,
    "expenses_method": null,
    "expenses_method_display": null,
    "filing_document_content_type": "text/html",
    "filing_document_url": "https://lda.gov/filings/public/filing/aa78f8fd-3392-4a53-abf6-ba906fdccf57/print/",
    "filing_period": "first_quarter",
    "filing_period_display": "1st Quarter (Jan 1 - Mar 31)",
    "filing_type": "RR",
    "filing_type_display": "Registration",
    "filing_uuid": "aa78f8fd-3392-4a53-abf6-ba906fdccf57",
    "filing_year": 2025,
    "foreign_entities": [],
    "income": null,
    "lobbying_activities": [
      {
        "description": "online consumer protection, intellectual property, privacy and data security",
        "foreign_entity_issues": null,
        "general_issue_code": "CSP",
        "general_issue_code_display": "Consumer Issues/Safety/Products",
        "government_entities": [],
        "lobbyists": [
          {
            "covered_position": null,
            "lobbyist": {
              "first_name": "JAMES",
              "id": 148215,
              "last_name": "JOCHUM",
              "middle_name": null,
              "nickname": null,
              "prefix": null,
              "prefix_display": null,
              "suffix": null,
              "suffix_display": null
            },
            "new": true
          }
        ]
      }
    ],
    "posted_by_name": "James J. Jochum",
    "registrant": {
      "address_1": "3250 ARROWHEAD CIR",
      "address_2": "APT B",
      "address_3": null,
      "address_4": null,
      "city": "Fairfax",
      "contact_name": "JAMES JOCHUM",
      "contact_telephone": "+1 202-281-4886",
      "country": "US",
      "country_display": "United States of America",
      "description": null,
      "dt_updated": "2026-07-01T08:32:46.584999-04:00",
      "house_registrant_id": 56781,
      "id": 401109102,
      "name": "JAMES JOCHUM",
      "ppb_country": "US",
      "ppb_country_display": "United States of America",
      "state": "VA",
      "state_display": "Virginia",
      "url": "https://lda.gov/api/v1/registrants/401109102/",
      "zip": "22030"
    },
    "registrant_address_1": "3250 ARROWHEAD CIR",
    "registrant_address_2": "APT B",
    "registrant_city": "Fairfax",
    "registrant_country": "United States of America",
    "registrant_different_address": null,
    "registrant_ppb_country": null,
    "registrant_state": "VA",
    "registrant_zip": "22030",
    "termination_date": null,
    "url": "https://lda.gov/api/v1/filings/aa78f8fd-3392-4a53-abf6-ba906fdccf57/"
  },
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442540268,
  "source_url": "https://lda.gov/api/v1/filings/aa78f8fd-3392-4a53-abf6-ba906fdccf57/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `filing.filing_uuid` | The standard 36-character hyphenated UUID identifying the filing. |
| `filing.filing_type_display` | Human-readable name of the filing type, such as Registration or quarterly report. |
| `filing.filing_year` | The four-digit calendar year covered by the filing. |
| `filing.client.name` | The legal name of the organization or entity retaining lobbying representation. |
| `filing.registrant.name` | The name of the individual lobbyist or firm registered to lobby. |
| `filing.income` | Total lobbying income received during the filing period in USD, or null if not applicable. |
| `filing.expenses` | Total lobbying expenses incurred during the filing period in USD, or null if not applicable. |
| `filing.lobbying_activities[].general_issue_code` | The standardized three-letter code representing the general issue category (for example, CSP for Consumer Issues/Safety/Products). |
| `filing.lobbying_activities[].description` | Narrative text describing the specific policy issues, bills, or topics addressed during lobbying. |
| `observed_at_ms` | Epoch timestamp in milliseconds recording when this record was retrieved. |

### Notes

- Requests accept either a 36-character `filing_uuid` or a full lda.gov or lda.senate.gov filing `url`.
- Filing UUIDs can be retrieved using [lda/search-filings](search-filings.md).
- Financial fields such as `income` and `expenses` will be `null` on registration filings (LD-1) or where only one side of the disclosure applies.
- Additional details on the filing's parties can be looked up with [lda/get-client](get-client.md) and [lda/get-registrant](get-registrant.md).
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/get-filing.json`](../../../catalog/models/lda/get-filing.json) · Store page: https://www.sandbase.ai/model/lda/get-filing
