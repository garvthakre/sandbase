# SEC Investment Adviser Public Disclosure Search Firms API: pricing, parameters and code examples

`adviserinfo-sec/search-firms` · data API · SEC Investment Adviser Public Disclosure · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sec-investment-adviser-public-disclosure.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adviserinfo-sec%2Fsearch-firms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a firm's CRD before calling `get_firm`, or list advisers in a state or around a location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsearch-firms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adviserinfo-sec%2Fsearch-firms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adviserinfo-sec/search-firms", "query": "7691"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adviserinfo-sec/search-firms', {'query': '7691'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adviserinfo-sec/search-firms", {
  "query": "7691"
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
	result, err := c.Run(ctx, "adviserinfo-sec/search-firms", sandbase.Params{
		"query": "7691",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adviserinfo-sec/search-firms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name; combine with `state` (as the site's City, State box does).  |
| `query` | string | yes | Firm name, CRD number or SEC file number, e.g. `Fidelity`, `7691`, `801-14235`.  |
| `state` | string |  | Two-letter US state or territory code, e.g. `MA`. Pattern: ^[A-Za-z]{2}$.  |
| `cursor` | string |  | `next_cursor` from a previous page (an offset). Omit for the first page. Pattern: ^[0-9]{1,6}$.  |
| `status` | array |  | Restrict by status: `active`, `prev` (previously registered), `expelled`. Default: all.  |
| `latitude` | number |  | Latitude of the search centre (decimal degrees); needs `longitude`.  |
| `longitude` | number |  | Longitude of the search centre (decimal degrees); needs `latitude`.  |
| `page_size` | number |  | Hits per page, 1-100 (the site's own page is 12).  |
| `radius_miles` | number |  | Search radius in miles around `latitude`/`longitude` or the city; the site offers 5, 15, 25, 50 and 100 (default 25).  |
| `registration` | array |  | Restrict by registration type: `ia` (investment adviser firms), `broker` (brokerage firms), `brokeria` (dually registered). Default: all.  |

## Details

This API searches SEC Investment Adviser Public Disclosure (IAPD) records for investment adviser and brokerage firms. Searches accept text queries such as firm names, CRD numbers, or SEC file numbers, and can be filtered by US location, geographic coordinates, registration type, and active or expelled status. Results return matched firm records including CRD identifiers, registration scopes, regulatory disclosure flags, branch counts, and physical addresses.

### Use cases

- Look up an advisory firm by legal name or SEC file number to retrieve its official CRD identifier before fetching full details.
- Filter active investment advisers or broker-dealers located within a specific US city and state.
- Perform radius-based geographic searches around latitude and longitude coordinates to identify local financial practices.
- Screen firms across the IAPD index for disciplinary or regulatory disclosure histories via disclosure flags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adviserinfo-sec/search-firms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "7691"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name; combine with `state` (as the site's City, State box does). |
| `cursor` | string | No | `next_cursor` from a previous page (an offset). Omit for the first page. Pattern: ^[0-9]{1,6}$. |
| `latitude` | number | No | Latitude of the search centre (decimal degrees); needs `longitude`. |
| `longitude` | number | No | Longitude of the search centre (decimal degrees); needs `latitude`. |
| `page_size` | number | No | Hits per page, 1-100 (the site's own page is 12). |
| `query` | string | Yes | Firm name, CRD number or SEC file number, e.g. `Fidelity`, `7691`, `801-14235`. |
| `radius_miles` | number | No | Search radius in miles around `latitude`/`longitude` or the city; the site offers 5, 15, 25, 50 and 100 (default 25). |
| `registration` | array<string> | No | Restrict by registration type: `ia` (investment adviser firms), `broker` (brokerage firms), `brokeria` (dually registered). Default: all. |
| `state` | string | No | Two-letter US state or territory code, e.g. `MA`. Pattern: ^[A-Za-z]{2}$. |
| `status` | array<string> | No | Restrict by status: `active`, `prev` (previously registered), `expelled`. Default: all. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": null,
  "count": 1,
  "firms": [
    {
      "approved_finra_registration_count": 1,
      "bd_disclosure": true,
      "bd_mailing_address": {
        "city": "CHARLOTTE",
        "country": "UNITED STATES",
        "postal_code": "28255",
        "state": "NC",
        "street1": "150 N COLLEGE ST",
        "street2": "NC1-028-29-04"
      },
      "bd_office_address": {
        "city": "NEW YORK",
        "country": "UNITED STATES",
        "postal_code": "10036",
        "state": "NY",
        "street1": "ONE BRYANT PARK",
        "street2": null
      },
      "bd_scope": "ACTIVE",
      "bd_sec_number": "8-7221",
      "branches_count": 9425,
      "business_phone": "800-637-7455",
      "crd": "7691",
      "expelled_date": null,
      "ia_disclosure": true,
      "ia_name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
      "ia_office_address": {
        "city": "NEW YORK",
        "country": "United States",
        "postal_code": "10036",
        "state": "NY",
        "street1": "ONE BRYANT PARK",
        "street2": null
      },
      "ia_scope": "ACTIVE",
      "ia_sec_number": "801-14235",
      "matched_branch_offices": [],
      "name": "MERRILL LYNCH, PIERCE, FENNER & SMITH INCORPORATED",
      "other_names": [
        "MERRILL LYNCH PIERCE FENNER & SMITH"
      ],
      "url": "https://adviserinfo.sec.gov/firm/summary/7691"
    }
  ],
  "next_cursor": null,
  "observed_at_ms": 1798441266287,
  "page_size": 12,
  "query": "7691",
  "source_url": "https://api.adviserinfo.sec.gov/search/firm?query=7691&r=25&hl=true&nrows=12&start=0&sort=score+desc&wt=json",
  "start": 0,
  "state": null,
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of firm records matching the search criteria across all pages. |
| `next_cursor` | Numeric offset string used as the cursor parameter to fetch the next page of results, or null if on the final page. |
| `firms[].crd` | Unique Central Registration Depository (CRD) identifier assigned to the firm as a string. |
| `firms[].name` | Primary legal business name of the firm registered with the SEC or state regulators. |
| `firms[].ia_scope` | Current Investment Adviser (IA) registration status, such as ACTIVE. |
| `firms[].bd_scope` | Current Broker-Dealer (BD) registration status, such as ACTIVE or null if not registered as a broker. |
| `firms[].ia_disclosure` | Boolean flag indicating whether the firm has filed investment adviser disciplinary or regulatory disclosures. |
| `firms[].branches_count` | Total number of registered branch offices operated by the firm. |
| `firms[].ia_office_address` | Primary investment adviser business office location, including street address, city, state, postal code, and country. |

### Notes

- Pagination uses numeric offset cursors passed into `cursor`, with `page_size` supporting between 1 and 100 results per request up to an index ceiling of approximately 8,000.
- Coordinate searches require both `latitude` and `longitude` in decimal degrees, optionally paired with `radius_miles` (defaults to 25).
- Once you obtain a firm's CRD number, pass it to [adviserinfo-sec/get-firm](get-firm.md) to fetch comprehensive registration filings and history.
- Data comes from SEC Investment Adviser Public Disclosure and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adviserinfo-sec/search-firms.json`](../../../catalog/models/adviserinfo-sec/search-firms.json) · Store page: https://www.sandbase.ai/model/adviserinfo-sec/search-firms
