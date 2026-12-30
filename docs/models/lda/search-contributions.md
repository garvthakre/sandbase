# Lobbying Disclosure Act filings Search Contributions API: pricing, parameters and code examples

`lda/search-contributions` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fsearch-contributions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which members of Congress a lobbyist or firm gave to, contributions to a campaign committee by registered lobbyists, a firm's PAC giving.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-contributions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-contributions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/search-contributions", "registrant_id": 682}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/search-contributions', {'registrant_id': 682})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/search-contributions", {
  "registrant_id": 682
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
	result, err := c.Run(ctx, "lda/search-contributions", sandbase.Params{
		"registrant_id": 682,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/search-contributions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order by posting time. Omit for lda.gov's default order.  |
| `payee` | string |  | Payee name on an item (e.g. a campaign committee), substring.  |
| `cursor` | string |  | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$.  |
| `honoree` | string |  | Honoree name on an item (e.g. a member of Congress), substring.  |
| `page_size` | number |  | Results per page (lda.gov caps pages at 25).  |
| `amount_max` | number |  | An item of at most this amount, US dollars.  |
| `amount_min` | number |  | An item of at least this amount, US dollars.  |
| `contributor` | string |  | Contributor name on an item, substring.  |
| `filing_type` | string |  | MM mid-year, MA mid-year amendment, YY year-end, YA year-end amendment.  |
| `filing_year` | number |  | Reporting year (LD-203 reports exist from 2008).  |
| `lobbyist_id` | number |  | Lobbyist id.  |
| `posted_after` | string |  | Report posted on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `filing_period` | string |  | Filing period.  |
| `lobbyist_name` | string |  | Lobbyist name, case-insensitive substring.  |
| `posted_before` | string |  | Report posted on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `registrant_id` | number |  | Registrant id from search_registrants.  |
| `registrant_name` | string |  | Registrant name, case-insensitive substring; matches the registrant's own report and its lobbyists' reports.  |
| `contribution_type` | string |  | Item type: feca (FECA contribution), he (honorary expenses), me (meeting expenses), ple (presidential library), pic (presidential inaugural committee).  |
| `contribution_date_after` | string |  | An item dated on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `contribution_date_before` | string |  | An item dated on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `exclude_lobbyist_reports` | boolean |  | true keeps only reports filed by organizations (registrants), dropping individual lobbyists' reports.  |

## Details

This API searches federal Lobbying Disclosure Act LD-203 contribution reports filed semiannually by registered organizations and individual lobbyists. It accepts filters such as registrant ID, lobbyist name, reporting year, contribution amounts, dates, and specific honorees or payees. Each matching record includes filing metadata, filer details, associated PACs, and itemized political or honorary contributions.

### Use cases

- Identify campaign committee contributions made by specific registered lobbyists.
- Track political action committee (PAC) disbursements associated with a lobbying firm.
- Search for honorary or meeting expense payments directed toward specific members of Congress.
- Filter semiannual political contributions by minimum and maximum dollar amounts within a date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/search-contributions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"registrant_id": 682}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `amount_max` | number | No | An item of at most this amount, US dollars. |
| `amount_min` | number | No | An item of at least this amount, US dollars. |
| `contribution_date_after` | string | No | An item dated on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `contribution_date_before` | string | No | An item dated on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `contribution_type` | string | No | Item type: feca (FECA contribution), he (honorary expenses), me (meeting expenses), ple (presidential library), pic (presidential inaugural committee). |
| `contributor` | string | No | Contributor name on an item, substring. |
| `cursor` | string | No | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$. |
| `exclude_lobbyist_reports` | boolean | No | true keeps only reports filed by organizations (registrants), dropping individual lobbyists' reports. |
| `filing_period` | string | No | Filing period. |
| `filing_type` | string | No | MM mid-year, MA mid-year amendment, YY year-end, YA year-end amendment. |
| `filing_year` | number | No | Reporting year (LD-203 reports exist from 2008). |
| `honoree` | string | No | Honoree name on an item (e.g. a member of Congress), substring. |
| `lobbyist_id` | number | No | Lobbyist id. |
| `lobbyist_name` | string | No | Lobbyist name, case-insensitive substring. |
| `page_size` | number | No | Results per page (lda.gov caps pages at 25). |
| `payee` | string | No | Payee name on an item (e.g. a campaign committee), substring. |
| `posted_after` | string | No | Report posted on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `posted_before` | string | No | Report posted on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `registrant_id` | number | No | Registrant id from search_registrants. |
| `registrant_name` | string | No | Registrant name, case-insensitive substring; matches the registrant's own report and its lobbyists' reports. |
| `sort` | string | No | Order by posting time. Omit for lda.gov's default order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2975,
  "next_cursor": "2",
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442549604,
  "page": 1,
  "page_size": 25,
  "results": [
    {
      "address_1": "AKIN GUMP STRAUSS HAUER & FELD",
      "address_2": "1333 NEW HAMPSHIRE AVENUE, N.W.",
      "city": "WASHINGTON, D.C.",
      "comments": null,
      "contact_name": null,
      "contribution_items": [],
      "country": "US",
      "country_display": "United States of America",
      "dt_posted": "2008-07-12T09:59:19-04:00",
      "filer_type": "lobbyist",
      "filer_type_display": "Lobbyist",
      "filing_document_content_type": "text/html",
      "filing_document_url": "https://lda.gov/filings/public/contribution/cae91c7f-f7b6-40dc-ba88-d7776884d063/print/",
      "filing_period": "mid_year",
      "filing_period_display": "Mid-Year (Jan 1 - Jun 30)",
      "filing_type": "MM",
      "filing_type_display": "Mid-Year Report",
      "filing_uuid": "cae91c7f-f7b6-40dc-ba88-d7776884d063",
      "filing_year": 2008,
      "lobbyist": {
        "first_name": "PETER",
        "id": 43793,
        "last_name": "HUTT",
        "middle_name": "BARTON",
        "nickname": null,
        "prefix": "mr",
        "prefix_display": "MR.",
        "suffix": "ii",
        "suffix_display": "II"
      },
      "no_contributions": true,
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
      "url": "https://lda.gov/api/v1/contributions/cae91c7f-f7b6-40dc-ba88-d7776884d063/",
      "zip": "20036-1564"
    }
  ],
  "source_url": "https://lda.gov/api/v1/contributions/?registrant_id=682&page_size=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of LD-203 contribution reports matching the query criteria across all pages. |
| `next_cursor` | Opaque pagination string to provide in the cursor parameter of the next request, or null when on the last page. |
| `results[].filing_uuid` | Unique identifier string for the specific contribution filing. |
| `results[].filer_type` | Category of the filing entity, such as 'lobbyist' or 'registrant'. |
| `results[].dt_posted` | Timestamp indicating when the report was submitted and posted, in ISO 8601 format with timezone offset. |
| `results[].no_contributions` | Boolean flag indicating whether the filer reported zero qualifying contributions for the period. |
| `results[].contribution_items` | List of individual reported contribution entries, including amounts, payees, honorees, and dates. |
| `results[].lobbyist.id` | Unique integer identifier assigned to the individual lobbyist who filed the report. |
| `results[].registrant.id` | Unique integer identifier assigned to the lobbying organization or firm. |
| `results[].filing_document_url` | Direct URL to the official printable HTML version of the filed LD-203 report. |

### Notes

- Pagination is handled via cursor tokens; pass the next_cursor value from the response into the cursor parameter while keeping all other filters identical.
- Page sizes are capped at 25 results per request.
- Date filters for contributions and posting windows must use the YYYY-MM-DD format.
- To obtain a registrant ID for filtering, use [lda/search-registrants](search-registrants.md), or retrieve detailed filing data with [lda/get-contribution-report](get-contribution-report.md).
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/search-contributions.json`](../../../catalog/models/lda/search-contributions.json) · Store page: https://www.sandbase.ai/model/lda/search-contributions
