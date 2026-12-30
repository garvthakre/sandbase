# Lobbying Disclosure Act filings Search Clients API: pricing, parameters and code examples

`lda/search-clients` · data API · Lobbying Disclosure Act filings · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/lobbying-disclosure-act-filings.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lda%2Fsearch-clients#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find which firms lobby for a company, or resolve a client to client_id values for search_filings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-clients#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lda%2Fsearch-clients#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lda/search-clients", "name": "Google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lda/search-clients', {'name': 'Google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lda/search-clients", {
  "name": "Google"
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
	result, err := c.Run(ctx, "lda/search-clients", sandbase.Params{
		"name": "Google",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lda/search-clients` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Client name, case-insensitive substring.  |
| `sort` | string |  | Order by client name or by the date the representation took effect.  |
| `state` | string |  | Client state, two-letter USPS code. Pattern: ^[A-Z]{2}$.  |
| `cursor` | string |  | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$.  |
| `country` | string |  | Client country, ISO 3166 alpha-2. Pattern: ^[A-Z]{2}$.  |
| `page_size` | number |  | Results per page (lda.gov caps pages at 25).  |
| `registrant_id` | number |  | Only clients of this registrant.  |
| `registrant_name` | string |  | Only clients of registrants whose name contains this, case-insensitive.  |

## Details

This API searches Lobbying Disclosure Act client records by client name, registrant, state, or country. Each record represents a specific registrant's representation of a client, returning the client details, the representing firm, and the effective date of representation. Requests accept filters such as substring name searches, registrant identifiers, and geographic codes.

### Use cases

- Find all lobbying firms currently or historically hired to represent a given company.
- Lookup client identifiers (client_id) to use as filters in [lda/search-filings](search-filings.md).
- List all lobbying clients registered under a specific registrant identifier.
- Monitor when new lobbying representations took effect for an organization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lda/search-clients" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Client country, ISO 3166 alpha-2. Pattern: ^[A-Z]{2}$. |
| `cursor` | string | No | next_cursor from the previous page of the same search; keep every other input unchanged. Pattern: ^[0-9]{1,6}$. |
| `name` | string | No | Client name, case-insensitive substring. |
| `page_size` | number | No | Results per page (lda.gov caps pages at 25). |
| `registrant_id` | number | No | Only clients of this registrant. |
| `registrant_name` | string | No | Only clients of registrants whose name contains this, case-insensitive. |
| `sort` | string | No | Order by client name or by the date the representation took effect. |
| `state` | string | No | Client state, two-letter USPS code. Pattern: ^[A-Z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 71,
  "next_cursor": "2",
  "notice": "Source: U.S. Senate Office of Public Records, Lobbying Disclosure Act database (lda.gov), retrieved at observed_at_ms. Senate Office of Public Records cannot...",
  "observed_at_ms": 1798442554375,
  "page": 1,
  "page_size": 25,
  "results": [
    {
      "client_government_entity": null,
      "client_id": 52683,
      "client_self_select": false,
      "country": "US",
      "country_display": "United States of America",
      "effective_date": "2022-07-15",
      "general_description": "Technology company",
      "id": 52683,
      "name": "GOOGLE CLIENT SERVICES LLC",
      "ppb_country": "US",
      "ppb_country_display": "United States of America",
      "ppb_state": "CA",
      "ppb_state_display": "California",
      "registrant": {
        "address_1": "555 12th Street NW",
        "address_2": "Suite 1100",
        "address_3": null,
        "address_4": null,
        "city": "Washington",
        "contact_name": "KENISHA RUSSELL",
        "contact_telephone": "+1 202-434-7310",
        "country": "US",
        "country_display": "United States of America",
        "description": "Government relations consulting firm",
        "dt_updated": "2026-07-30T09:02:35.483554-04:00",
        "house_registrant_id": 33962,
        "id": 25603,
        "name": "ML STRATEGIES, LLC",
        "ppb_country": "US",
        "ppb_country_display": "United States of America",
        "state": "DC",
        "state_display": "District of Columbia",
        "url": "https://lda.gov/api/v1/registrants/25603/",
        "zip": "20004"
      },
      "state": "CA",
      "state_display": "California",
      "url": "https://lda.gov/api/v1/clients/52683/"
    }
  ],
  "source_url": "https://lda.gov/api/v1/clients/?client_name=Google&page_size=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of client representation records matching the query. |
| `next_cursor` | Pagination cursor string to pass into the cursor parameter for the next page of results. |
| `results[].client_id` | Unique integer identifier for the client entity. |
| `results[].name` | Official registered name of the lobbying client. |
| `results[].effective_date` | Date the lobbying representation took effect, in YYYY-MM-DD format. |
| `results[].general_description` | Text description of the client's business activities or industry. |
| `results[].state` | Two-letter USPS abbreviation for the client's state or territory. |
| `results[].registrant.id` | Unique integer identifier for the lobbying firm or registrant. |
| `results[].registrant.name` | Full legal name of the lobbying firm or organization representing the client. |

### Notes

- Results are paginated using cursor-based pagination; supply the returned next_cursor value into the cursor query parameter while keeping all other parameters identical.
- The page_size parameter is capped at 25 results per page.
- State filters require two-letter USPS codes (e.g., 'CA') and country filters require ISO 3166-1 alpha-2 codes (e.g., 'US').
- An organization that hires multiple lobbying firms will have distinct client records for each firm; collect all relevant client_id values before querying [lda/search-filings](search-filings.md).
- Data comes from Lobbying Disclosure Act filings and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lda/search-clients.json`](../../../catalog/models/lda/search-clients.json) · Store page: https://www.sandbase.ai/model/lda/search-clients
