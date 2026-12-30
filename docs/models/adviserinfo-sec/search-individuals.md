# SEC Investment Adviser Public Disclosure Search Individuals API: pricing, parameters and code examples

`adviserinfo-sec/search-individuals` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Fsearch-individuals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a person's CRD before calling `get_individual`, or list the representatives registered at a firm.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsearch-individuals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsearch-individuals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/search-individuals", "firm": "7691"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/search-individuals', {'firm': '7691'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/search-individuals", {
  "firm": "7691"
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
	result, err := c.Run(ctx, "adviserinfo-sec/search-individuals", sandbase.Params{
		"firm": "7691",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/search-individuals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name; combine with `state` (as the site's City, State box does).  |
| `firm` | string |  | Firm name or firm CRD number to restrict to, e.g. `Vanguard`, `7691`.  |
| `sort` | string |  | `relevance` (default) or `name` (last, first, middle name ascending).  |
| `query` | string |  | Individual name or CRD number, e.g. `john smith`, `5202152`. Optional when `firm` is given.  |
| `state` | string |  | Two-letter US state or territory code, e.g. `MA`. Pattern: ^[A-Za-z]{2}$.  |
| `cursor` | string |  | `next_cursor` from a previous page (an offset). Omit for the first page. Pattern: ^[0-9]{1,6}$.  |
| `status` | array |  | Restrict by status: `active`, `prev` (previously registered), `bar` (barred). Default: all.  |
| `latitude` | number |  | Latitude of the search centre (decimal degrees); needs `longitude`.  |
| `longitude` | number |  | Longitude of the search centre (decimal degrees); needs `latitude`.  |
| `page_size` | number |  | Hits per page, 1-100 (the site's own page is 12).  |
| `radius_miles` | number |  | Search radius in miles around `latitude`/`longitude` or the city; the site offers 5, 15, 25, 50 and 100 (default 25).  |
| `registration` | array |  | Restrict by registration type. Default: all.  |
| `include_previous_employments` | boolean |  | Also match previous employments (`includePrevious`, default true).  |

## Details

This API searches the SEC Investment Adviser Public Disclosure (IAPD) database for individual investment adviser representatives and brokers. Queries can filter by individual name or CRD number, firm name or CRD, geographic location, registration type, and registration status. Each result includes the individual's CRD number, scope of registrations, disclosure flags, and matching employment records.

### Use cases

- Look up an individual's CRD number by name before retrieving their full profile with [adviserinfo-sec/get-individual](get-individual.md).
- List all registered representatives currently or previously employed by a specific firm's CRD.
- Search for active investment advisers operating within a specific city or radius coordinates.
- Verify whether a broker or adviser has recorded regulatory disclosures or permanent bars.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/search-individuals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"firm": "7691"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name; combine with `state` (as the site's City, State box does). |
| `cursor` | string | No | `next_cursor` from a previous page (an offset). Omit for the first page. Pattern: ^[0-9]{1,6}$. |
| `firm` | string | No | Firm name or firm CRD number to restrict to, e.g. `Vanguard`, `7691`. |
| `include_previous_employments` | boolean | No | Also match previous employments (`includePrevious`, default true). |
| `latitude` | number | No | Latitude of the search centre (decimal degrees); needs `longitude`. |
| `longitude` | number | No | Longitude of the search centre (decimal degrees); needs `latitude`. |
| `page_size` | number | No | Hits per page, 1-100 (the site's own page is 12). |
| `query` | string | No | Individual name or CRD number, e.g. `john smith`, `5202152`. Optional when `firm` is given. |
| `radius_miles` | number | No | Search radius in miles around `latitude`/`longitude` or the city; the site offers 5, 15, 25, 50 and 100 (default 25). |
| `registration` | array<string> | No | Restrict by registration type. Default: all. |
| `sort` | string | No | `relevance` (default) or `name` (last, first, middle name ascending). |
| `state` | string | No | Two-letter US state or territory code, e.g. `MA`. Pattern: ^[A-Za-z]{2}$. |
| `status` | array<string> | No | Restrict by status: `active`, `prev` (previously registered), `bar` (barred). Default: all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "firm": "7691",
  "individuals": [
    {
      "approved_finra_registration_count": 0,
      "bd_scope": "InActive",
      "crd": "2266159",
      "current_ia_employments": [],
      "employments_count": 0,
      "first_name": "MATTHEW",
      "ia_disclosure": false,
      "ia_scope": "NotInScope",
      "industry_days": null,
      "industry_start_date": null,
      "last_name": "MCGOWAN",
      "matched_current_employments": [],
      "matched_previous_employments": [
        {
          "bd_sec_number": "8-7221",
          "branch_city": null,
          "branch_state": null,
          "branch_zip": null,
          "firm_crd": "7691",
          "firm_name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
          "ia_only": false,
          "ia_sec_number": "801-14235"
        }
      ],
      "middle_name": "JOSEPH",
      "name_suffix": null,
      "other_names": [],
      "permanent_bar": null,
      "url": "https://adviserinfo.sec.gov/individual/summary/2266159"
    }
  ],
  "next_cursor": "12",
  "observed_at_ms": 1798442788098,
  "page_size": 12,
  "query": null,
  "source_url": "https://api.adviserinfo.sec.gov/search/individual?firm=7691&r=25&includePrevious=true&hl=true&nrows=12&start=0&sort=score+desc&wt=json",
  "start": 0,
  "total": 106479
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of individuals matching the search criteria across all pages. |
| `next_cursor` | Offset token string to pass into the `cursor` parameter for the next page of results. |
| `individuals[].crd` | Central Registration Depository (CRD) identifier assigned to the individual. |
| `individuals[].ia_scope` | Current Investment Adviser registration scope status, such as Active or NotInScope. |
| `individuals[].bd_scope` | Current Broker-Dealer registration scope status, such as Active, InActive, or LegacyNonArchived. |
| `individuals[].ia_disclosure` | Boolean flag indicating whether the individual has any disclosure events on record. |
| `individuals[].industry_start_date` | Date the individual started in the financial industry, formatted as YYYY-MM-DD, or null if unrecorded. |
| `individuals[].matched_current_employments[].firm_crd` | CRD number of the currently active firm associated with the search match. |
| `individuals[].matched_previous_employments[].firm_name` | Legal name of a prior employer that matched the search query. |
| `individuals[].url` | Direct URL to the individual's public summary profile on the SEC adviserinfo website. |

### Notes

- Either `query` or `firm` must be provided to run a search.
- Pagination uses offset tokens returned in `next_cursor` and accepts `page_size` values between 1 and 100, with index offsets supported up to approximately 8000.
- Geographic searches require both `latitude` and `longitude` decimal coordinates or a combined `city` and two-letter `state` code.
- Once an individual's CRD is identified, you can fetch their full regulatory history and exam qualifications using [adviserinfo-sec/get-individual](get-individual.md).
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/search-individuals.json`](../../../catalog/models/adviserinfo-sec/search-individuals.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/search-individuals
