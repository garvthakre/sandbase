# Lobbying Disclosure Act filings Search Filings API: pricing, parameters and code examples

`lda/search-filings` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fsearch-filings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who lobbies for a company or on an issue, how much a client paid a firm in a year, which firms or lobbyists worked a bill topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-filings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-filings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/search-filings", "client_name": "GOOGLE CLIENT SERVICES LLC"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/search-filings', {'client_name': 'GOOGLE CLIENT SERVICES LLC'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/search-filings", {
  "client_name": "GOOGLE CLIENT SERVICES LLC"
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
	result, err := c.Run(ctx, "lda/search-filings", sandbase.Params{
		"client_name": "GOOGLE CLIENT SERVICES LLC",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/search-filings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by posting time. Omit for lda.gov's default order.  |
| `issue` | string |  | Full-text search of the specific lobbying issues text. Words are OR-ed; "quoted text" is a phrase; OR and a leading - (NOT) are supported, e.g. "artificial intelligence" -defense. lda.gov has no filter on the general…  |
| `cursor` | string |  | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$.  |
| `client_id` | number |  | Client id from search_clients (one registrant-client relationship).  |
| `page_size` | number |  | Results per page (lda.gov caps pages at 25).  |
| `amount_max` | number |  | Maximum reported income or expenses, US dollars.  |
| `amount_min` | number |  | Minimum reported income or expenses, US dollars.  |
| `client_name` | string |  | Client name, case-insensitive substring (google matches GOOGLE CLIENT SERVICES LLC).  |
| `filing_type` | string |  | LDA filing type code: RR registration (LD-1), RA its amendment, Q1-Q4 quarterly reports (LD-2), 1A-4A amendments, 1T-4T terminations; Y suffix = no activity; M*/Y* are the pre-2008 semiannual forms.  |
| `filing_year` | number |  | Reporting year (filings from 1999).  |
| `lobbyist_id` | number |  | Lobbyist id from a filing's lobbying_activities.  |
| `client_state` | string |  | Client state, two-letter USPS code. Pattern: ^[A-Z]{2}$.  |
| `posted_after` | string |  | Posted on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `filing_period` | string |  | Reporting period; quarterly since 2008, mid_year/year_end before.  |
| `lobbyist_name` | string |  | Lobbyist name, case-insensitive substring.  |
| `posted_before` | string |  | Posted on or before this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `registrant_id` | number |  | Registrant id from search_registrants.  |
| `registrant_name` | string |  | Registrant (lobbying firm or in-house organization) name, case-insensitive substring.  |
| `foreign_entity_name` | string |  | Foreign entity named on the filing, substring.  |
| `affiliated_organization_name` | string |  | Affiliated organization named on the filing, substring.  |

## Details

This endpoint searches Lobbying Disclosure Act (LDA) records, including LD-1 registrations and LD-2 quarterly activity filings. It accepts filters such as client or registrant names, specific issues, lobbying amounts, filing periods, and individual lobbyists. Each result contains complete filing details, including reported expenses or income, contacted government agencies, and active lobbyists.

### Use cases

- Find all lobbying firms and in-house lobbyists registered to represent a specific corporation.
- Calculate the annual lobbying expenditures reported by an organization across multiple filing periods.
- Search for filings mentioning specific policy topics or legislative keywords to identify active advocacy groups.
- Track which government entities and agencies were contacted by lobbyists on a given issue.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/search-filings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"client_name": "GOOGLE CLIENT SERVICES LLC"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `affiliated_organization_name` | string | No | Affiliated organization named on the filing, substring. |
| `amount_max` | number | No | Maximum reported income or expenses, US dollars. |
| `amount_min` | number | No | Minimum reported income or expenses, US dollars. |
| `client_id` | number | No | Client id from search_clients (one registrant-client relationship). |
| `client_name` | string | No | Client name, case-insensitive substring (google matches GOOGLE CLIENT SERVICES LLC). |
| `client_state` | string | No | Client state, two-letter USPS code. Pattern: ^[A-Z]{2}$. |
| `cursor` | string | No | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$. |
| `filing_period` | string | No | Reporting period; quarterly since 2008, mid_year/year_end before. |
| `filing_type` | string | No | LDA filing type code: RR registration (LD-1), RA its amendment, Q1-Q4 quarterly reports (LD-2), 1A-4A amendments, 1T-4T terminations; Y suffix = no activity; M*/Y* are the pre-2008 semiannual forms. |
| `filing_year` | number | No | Reporting year (filings from 1999). |
| `foreign_entity_name` | string | No | Foreign entity named on the filing, substring. |
| `issue` | string | No | Full-text search of the specific lobbying issues text. Words are OR-ed; "quoted text" is a phrase; OR and a leading - (NOT) are supported, e.g. "artificial intelligence" -defense. lda.gov has no filter on the general issue code; it is returned per activity. |
| `lobbyist_id` | number | No | Lobbyist id from a filing's lobbying_activities. |
| `lobbyist_name` | string | No | Lobbyist name, case-insensitive substring. |
| `page_size` | number | No | Results per page (lda.gov caps pages at 25). |
| `posted_after` | string | No | Posted on or after this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `posted_before` | string | No | Posted on or before this date (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `registrant_id` | number | No | Registrant id from search_registrants. |
| `registrant_name` | string | No | Registrant (lobbying firm or in-house organization) name, case-insensitive substring. |
| `sort` | string | No | Order by posting time. Omit for lda.gov's default order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 641,
  "next_cursor": "2",
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442558946,
  "page": 1,
  "page_size": 25,
  "results": [
    {
      "affiliated_organizations": [],
      "client": {
        "client_government_entity": false,
        "client_id": 12,
        "client_self_select": true,
        "country": "US",
        "country_display": "United States of America",
        "effective_date": "1999-12-30",
        "general_description": null,
        "id": 186593,
        "name": "GOOGLE CLIENT SERVICES LLC",
        "ppb_country": "US",
        "ppb_country_display": "United States of America",
        "ppb_state": "DC",
        "ppb_state_display": "District of Columbia",
        "state": "DC",
        "state_display": "District of Columbia",
        "url": "https://lda.gov/api/v1/clients/186593/"
      },
      "conviction_disclosures": [],
      "dt_posted": "2007-08-02T00:00:00-04:00",
      "expenses": null,
      "expenses_method": null,
      "expenses_method_display": null,
      "filing_document_content_type": "application/pdf",
      "filing_document_url": "https://lda.gov/filings/public/filing/41f030d0-4fd5-43b3-a00e-a2c7716963ed/print/",
      "filing_period": "year_end",
      "filing_period_display": "Year-End (July 1 - Dec 31)",
      "filing_type": "RR",
      "filing_type_display": "Registration",
      "filing_uuid": "41f030d0-4fd5-43b3-a00e-a2c7716963ed",
      "filing_year": 2007,
      "foreign_entities": [],
      "income": null,
      "lobbying_activities": [
        {
          "description": null,
          "foreign_entity_issues": null,
          "general_issue_code": "TRD",
          "general_issue_code_display": "Trade (domestic/foreign)",
          "government_entities": [],
          "lobbyists": [
            {
              "covered_position": "N/A",
              "lobbyist": {
                "first_name": "PABLO",
                "id": 6716,
                "last_name": "CHAVEZ",
                "middle_name": "L",
                "nickname": null,
                "prefix": "mr",
                "prefix_display": "MR.",
                "suffix": null,
                "suffix_display": null
              },
              "new": true
            }
          ]
        }
      ],
      "posted_by_name": null,
      "registrant": {
        "address_1": "25 Massachusetts Avenue, NW",
        "address_2": "Ninth Floor - Google Inc.",
        "address_3": null,
        "address_4": null,
        "city": "Washington",
        "contact_name": "JOHN CONNELL",
        "contact_telephone": "+1 202-346-1100",
        "country": "US",
        "country_display": "United States of America",
        "description": null,
        "dt_updated": "2026-07-30T16:36:39.620866-04:00",
        "house_registrant_id": 39479,
        "id": 320510,
        "name": "GOOGLE CLIENT SERVICES LLC",
        "ppb_country": "US",
        "ppb_country_display": "United States of America",
        "state": "DC",
        "state_display": "District of Columbia",
        "url": "https://lda.gov/api/v1/registrants/320510/",
        "zip": "20001"
      },
      "registrant_address_1": null,
      "registrant_address_2": null,
      "registrant_city": null,
      "registrant_country": "United States of America",
      "registrant_different_address": null,
      "registrant_ppb_country": "United States of America",
      "registrant_state": null,
      "registrant_zip": null,
      "termination_date": null,
      "url": "https://lda.gov/api/v1/filings/41f030d0-4fd5-43b3-a00e-a2c7716963ed/"
    }
  ],
  "source_url": "https://lda.gov/api/v1/filings/?client_name=GOOGLE+CLIENT+SERVICES+LLC&page_size=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of filings matching the search criteria across all pages. |
| `next_cursor` | Pagination token used as the cursor query parameter to retrieve the next page of results. |
| `results[].filing_uuid` | Unique UUID identifying the specific LDA filing. |
| `results[].filing_type` | Standard LDA filing code, such as 'RR' for registrations or 'MM' and 'Q1'-'Q4' for activity reports. |
| `results[].expenses` | Total lobbying expenses incurred during the reporting period, formatted as a string in US dollars, or null. |
| `results[].income` | Total lobbying income received from the client during the reporting period in US dollars, or null. |
| `results[].client.name` | Legal name of the client organization represented in the lobbying disclosure. |
| `results[].registrant.name` | Name of the lobbying firm or self-filing organization. |
| `results[].lobbying_activities[].general_issue_code` | Three-letter LDA issue code designating the broad subject area, such as 'TRD' for Trade or 'SCI' for Science/Technology. |
| `results[].lobbying_activities[].government_entities[].name` | Name of the government body or agency contacted, such as the House of Representatives or FCC. |

### Notes

- Pagination is handled using cursor-based navigation; pass `next_cursor` from the response into the `cursor` parameter while keeping all other query parameters unchanged.
- The maximum page size is 25 records per request, with default ordering by filing posting date.
- Use [lda/search-registrants](search-registrants.md) or [lda/search-clients](search-clients.md) to obtain exact entity IDs for narrowing down filing searches.
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/search-filings.json`](../../../catalog/models/lda/search-filings.json) · Store page: https://www.sandbase.ai/model/lda/search-filings
