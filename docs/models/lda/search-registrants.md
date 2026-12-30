# Lobbying Disclosure Act filings Search Registrants API: pricing, parameters and code examples

`lda/search-registrants` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fsearch-registrants#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a lobbying firm or in-house organization to its registrant_id before searching filings or contributions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-registrants#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-registrants#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/search-registrants", "name": "Akin Gump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/search-registrants', {'name': 'Akin Gump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/search-registrants", {
  "name": "Akin Gump"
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
	result, err := c.Run(ctx, "lda/search-registrants", sandbase.Params{
		"name": "Akin Gump",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/search-registrants` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Registrant name, case-insensitive substring.  |
| `sort` | string |  | Sort.  |
| `state` | string |  | Registrant state, two-letter USPS code. Pattern: ^[A-Z]{2}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$.  |
| `country` | string |  | Registrant country, ISO 3166 alpha-2 (US, CA, GB, ...). Pattern: ^[A-Z]{2}$.  |
| `page_size` | number |  | Results per page (lda.gov caps pages at 25).  |
| `updated_after` | string |  | Registrant record updated on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `updated_before` | string |  | Registrant record updated on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API searches Lobbying Disclosure Act (LDA) registrants, including external lobbying firms and in-house lobbying organizations, returning their official identifiers, business descriptions, addresses, and contact points. Queries accept parameters such as substring name matches, two-letter state or country codes, and record update dates. It is typically used to locate an entity's unique registrant ID prior to searching associated filings or political contributions.

### Use cases

- Resolving an organization or firm name to its Senate registrant ID to filter filings in [lda/search-filings](search-filings.md).
- Finding all registered lobbying organizations operating out of a specific US state or country code.
- Monitoring recently modified or newly filed registrant records within a given calendar range.
- Extracting designated compliance contact names and phone numbers for specific lobbying firms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/search-registrants" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Akin Gump"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Registrant country, ISO 3166 alpha-2 (US, CA, GB, ...). Pattern: ^[A-Z]{2}$. |
| `cursor` | string | No | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$. |
| `name` | string | No | Registrant name, case-insensitive substring. |
| `page_size` | number | No | Results per page (lda.gov caps pages at 25). |
| `sort` | string | No | Sort. |
| `state` | string | No | Registrant state, two-letter USPS code. Pattern: ^[A-Z]{2}$. |
| `updated_after` | string | No | Registrant record updated on or after this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `updated_before` | string | No | Registrant record updated on or before this date. Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "next_cursor": null,
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442558945,
  "page": 1,
  "page_size": 25,
  "results": [
    {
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
    }
  ],
  "source_url": "https://lda.gov/api/v1/registrants/?registrant_name=Akin+Gump&page_size=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of registrant records matching the search query across all pages. |
| `next_cursor` | Pagination cursor string to pass into the cursor parameter for the next page, or null if on the last page. |
| `results[].id` | Unique numerical Senate registrant identifier. |
| `results[].house_registrant_id` | Numerical registrant identifier assigned by the U.S. House of Representatives. |
| `results[].name` | Full legal name of the lobbying firm or in-house organization. |
| `results[].description` | General business categorization or description of the registrant, such as 'Law firm'. |
| `results[].contact_name` | Name of the primary contact person on file for the registrant. |
| `results[].dt_updated` | ISO 8601 formatted date and time with timezone offset indicating when the registrant record was last modified. |

### Notes

- Filter parameters state and country require two-letter codes (USPS state abbreviations like 'DC' and ISO 3166-1 alpha-2 country codes like 'US').
- Date filters updated_after and updated_before must match the YYYY-MM-DD pattern.
- The page_size parameter is capped at 25 results per page; paginate by passing the returned next_cursor value into subsequent requests.
- Resolved registrant id values can be used to pull detailed organization records with [lda/get-registrant](get-registrant.md) or to query disclosures via [lda/search-filings](search-filings.md).
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/search-registrants.json`](../../../catalog/models/lda/search-registrants.json) · Store page: https://www.sandbase.ai/model/lda/search-registrants
