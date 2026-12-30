# Lobbying Disclosure Act filings Get Contribution Report API: pricing, parameters and code examples

`lda/get-contribution-report` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fget-contribution-report#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an LD-203 report UUID or link and need its itemized contributions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-contribution-report#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fget-contribution-report#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/get-contribution-report", "filing_uuid": "eca52fb6-986e-444c-be93-806b1c71fd4e"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/get-contribution-report', {'filing_uuid': 'eca52fb6-986e-444c-be93-806b1c71fd4e'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/get-contribution-report", {
  "filing_uuid": "eca52fb6-986e-444c-be93-806b1c71fd4e"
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
	result, err := c.Run(ctx, "lda/get-contribution-report", sandbase.Params{
		"filing_uuid": "eca52fb6-986e-444c-be93-806b1c71fd4e",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/get-contribution-report` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to filing_uuid: a pasted https://lda.gov/filings/public/contribution/{uuid}/print/ or https://lda.gov/api/v1/contributions/{uuid}/ link.  |
| `filing_uuid` | string |  | LD-203 report UUID from search_contributions. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$.  |

## Details

This API retrieves a single Lobbying Disclosure Act (LDA) LD-203 contribution report using its unique report UUID or public URL. It returns metadata about the reporting period, details on the filer and affiliated registrant, and an itemized list of political contributions. Each contribution record includes the amount, date, contributor, payee, and honoree.

### Use cases

- Look up all political donations itemized on a specific lobbyist's year-end or mid-year contribution filing.
- Track financial support directed toward specific political candidates or PACs by lobbyists from a target law firm.
- Audit LD-203 filing compliance by inspecting reported PAC associations and certification details.
- Resolve full filing contents after finding contribution report identifiers via the [lda/search-contributions](search-contributions.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/get-contribution-report" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filing_uuid": "eca52fb6-986e-444c-be93-806b1c71fd4e"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filing_uuid` | string | No | LD-203 report UUID from search_contributions. Pattern: ^[0-9A-Fa-f]{8}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{4}-[0-9A-Fa-f]{12}$. |
| `url` | string | No | Alternative to filing_uuid: a pasted https://lda.gov/filings/public/contribution/{uuid}/print/ or https://lda.gov/api/v1/contributions/{uuid}/ link. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contribution_report": {
    "address_1": "2001 K Street, NW",
    "address_2": null,
    "city": "Washington",
    "comments": null,
    "contact_name": null,
    "contribution_items": [
      {
        "amount": "5000.00",
        "contribution_type": "feca",
        "contribution_type_display": "FECA",
        "contributor_name": "SELF",
        "date": "2025-08-22",
        "honoree_name": "Senator Adam Schiff",
        "payee_name": "FRONTLINE USA PAC"
      }
    ],
    "country": "US",
    "country_display": "United States of America",
    "dt_posted": "2026-01-17T13:55:34-05:00",
    "filer_type": "lobbyist",
    "filer_type_display": "Lobbyist",
    "filing_document_content_type": "text/html",
    "filing_document_url": "https://lda.gov/filings/public/contribution/eca52fb6-986e-444c-be93-806b1c71fd4e/print/",
    "filing_period": "year_end",
    "filing_period_display": "Year-End (July 1 - Dec 31)",
    "filing_type": "YY",
    "filing_type_display": "Year-End Report",
    "filing_uuid": "eca52fb6-986e-444c-be93-806b1c71fd4e",
    "filing_year": 2025,
    "lobbyist": {
      "first_name": "BRIAN",
      "id": 52134,
      "last_name": "POMPER",
      "middle_name": "ARTHUR",
      "nickname": null,
      "prefix": "mr",
      "prefix_display": "MR.",
      "suffix": null,
      "suffix_display": null
    },
    "no_contributions": false,
    "pacs": [],
    "registrant": {
      "address_1": "2001 K St NW",
      "address_2": null,
      "address_3": null,
      "address_4": null,
      "city": "WASHINGTON",
      "contact_name": "BRIAN POMPER",
      "contact_telephone": "+1 202-887-4000",
      "country": "US",
      "country_display": "United States of America",
      "description": "Law firm",
      "dt_updated": "2026-07-30T23:00:42.376033-04:00",
      "house_registrant_id": 31784,
      "id": 682,
      "name": "AKIN GUMP STRAUSS HAUER & FELD",
      "ppb_country": "US",
      "ppb_country_display": "United States of America",
      "state": "DC",
      "state_display": "District of Columbia",
      "url": "https://lda.gov/api/v1/registrants/682/",
      "zip": "20006"
    },
    "state": "DC",
    "state_display": "District of Columbia",
    "url": "https://lda.gov/api/v1/contributions/eca52fb6-986e-444c-be93-806b1c71fd4e/",
    "zip": "20006"
  },
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442539357,
  "source_url": "https://lda.gov/api/v1/contributions/eca52fb6-986e-444c-be93-806b1c71fd4e/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contribution_report.filing_uuid` | The unique UUID identifier assigned to this specific LD-203 contribution report. |
| `contribution_report.filer_type` | The role classification of the entity submitting the filing, such as 'lobbyist' or 'registrant'. |
| `contribution_report.filing_year` | The calendar year covered by the report as an integer. |
| `contribution_report.filing_period_display` | Human-readable label for the reporting window, such as 'Year-End (July 1 - Dec 31)'. |
| `contribution_report.lobbyist.id` | Internal integer identifier for the lobbyist named on the contribution filing. |
| `contribution_report.registrant.name` | The legal name of the organization or lobbying firm registered under the LDA. |
| `contribution_report.contribution_items[].amount` | The monetary value of the individual contribution as a numeric string in US dollars. |
| `contribution_report.contribution_items[].date` | The date the contribution was made, formatted as an ISO 8601 string (YYYY-MM-DD). |
| `contribution_report.contribution_items[].honoree_name` | The official or candidate recognized or supported by the contribution. |
| `contribution_report.contribution_items[].payee_name` | The specific entity or political committee that received the contribution payment. |

### Notes

- You must provide either 'filing_uuid' (a standard 36-character UUID) or 'url' pointing to the lda.gov contribution page.
- To discover report UUIDs across filers, use [lda/search-contributions](search-contributions.md).
- If the filer had no reportable donations during the period, 'no_contributions' is true and 'contribution_items' is empty.
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/get-contribution-report.json`](../../../catalog/models/lda/get-contribution-report.json) · Store page: https://www.sandbase.ai/model/lda/get-contribution-report
