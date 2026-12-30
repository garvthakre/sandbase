# Florida DBPR licensing registry Search Licenses API: pricing, parameters and code examples

`myfloridalicense/search-licenses` · data API · Florida DBPR licensing registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-dbpr-licensing-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfloridalicense%2Fsearch-licenses#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a licensee and its detail_id; then call get_license_detail for the full record.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fsearch-licenses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fsearch-licenses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfloridalicense/search-licenses", "license_number": "CFC056678"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfloridalicense/search-licenses', {'license_number': 'CFC056678'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfloridalicense/search-licenses", {
  "license_number": "CFC056678"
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
	result, err := c.Run(ctx, "myfloridalicense/search-licenses", sandbase.Params{
		"license_number": "CFC056678",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfloridalicense/search-licenses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City of the main address, as the site spells it (e.g. TAMPA). Name searches only.  |
| `board` | string |  | DBPR board code as used by the site's Board select (e.g. 06 Construction Industry Licensing Board, 25 Real Estate Commission). Name searches only. Pattern: ^[0-9]{1,3}$.  |
| `state` | string |  | Two-letter state of the main address (e.g. FL). Name searches only. Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Florida county code as used by the site's County select (e.g. 39 Hillsborough, 47 Leon, 23 Dade; 79 Out of State, 80 Foreign). Name searches only. Pattern: ^[0-9]{1,2}$.  |
| `cursor` | string |  | Continuation from a previous page: `<page>:<total_records>` as returned in `continuation`. return the same search fields again. Pattern: ^[0-9]{1,6}:[0-9]{1,9}$.  |
| `org_name` | string |  | Organization / establishment name or name fragment (e.g. AARDVARK).  |
| `per_page` | number |  | Rows per page (the site's RecordsPerPage choices).  |
| `last_name` | string |  | Individual's last name (the site matches from the beginning of the name).  |
| `first_name` | string |  | First name.  |
| `middle_name` | string |  | Middle name.  |
| `exact_prefix` | boolean |  | The site's 'Search Names Beginning with Exactly What You Typed' checkbox (SearchPartName=True). In the recorded samples it did not change the result set.  |
| `license_type` | string |  | The site's LicenseType code within the board (e.g. 0604 with board 06). Name searches only; requires board. Pattern: ^[0-9]{1,6}$.  |
| `license_number` | string |  | Exact license number as printed by the DBPR (e.g. CFC056678, SL3295874, CAM9515). When given, the name fields and filters are ignored except include_historic and per_page.  |
| `include_historic` | boolean |  | SearchHistoric=Y: also return licenses that are no longer current.  |

## Details

This API searches the Florida Department of Business and Professional Regulation (DBPR) licensee registry and returns matching license records, statuses, addresses, and unique record identifiers. Searches run either by exact license number or by individual or business name with optional filters for board, county, city, and license type. It is typically used as the initial discovery step to obtain a license's detail identifier before fetching full records.

### Use cases

- Verify whether a Florida contractor or professional holds an active license using their license number.
- Look up registered DBPR licenses for an individual by first and last name within a specific county.
- Find commercial establishments and their operating 'Doing Business As' (DBA) names using an organization name fragment.
- Retrieve the 32-character detail identifier required to inspect disciplinary complaints or related entities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfloridalicense/search-licenses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"license_number": "CFC056678"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | DBPR board code as used by the site's Board select (e.g. 06 Construction Industry Licensing Board, 25 Real Estate Commission). Name searches only. Pattern: ^[0-9]{1,3}$. |
| `city` | string | No | City of the main address, as the site spells it (e.g. TAMPA). Name searches only. |
| `county` | string | No | Florida county code as used by the site's County select (e.g. 39 Hillsborough, 47 Leon, 23 Dade; 79 Out of State, 80 Foreign). Name searches only. Pattern: ^[0-9]{1,2}$. |
| `cursor` | string | No | Continuation from a previous page: `<page>:<total_records>` as returned in `continuation`. return the same search fields again. Pattern: ^[0-9]{1,6}:[0-9]{1,9}$. |
| `exact_prefix` | boolean | No | The site's 'Search Names Beginning with Exactly What You Typed' checkbox (SearchPartName=True). In the recorded samples it did not change the result set. |
| `first_name` | string | No | First name. |
| `include_historic` | boolean | No | SearchHistoric=Y: also return licenses that are no longer current. |
| `last_name` | string | No | Individual's last name (the site matches from the beginning of the name). |
| `license_number` | string | No | Exact license number as printed by the DBPR (e.g. CFC056678, SL3295874, CAM9515). When given, the name fields and filters are ignored except include_historic and per_page. |
| `license_type` | string | No | The site's LicenseType code within the board (e.g. 0604 with board 06). Name searches only; requires board. Pattern: ^[0-9]{1,6}$. |
| `middle_name` | string | No | Middle name. |
| `org_name` | string | No | Organization / establishment name or name fragment (e.g. AARDVARK). |
| `per_page` | number | No | Rows per page (the site's RecordsPerPage choices). |
| `state` | string | No | Two-letter state of the main address (e.g. FL). Name searches only. Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data_as_of": "2026-12-28T02:23:00",
  "observed_at_ms": 1798442646562,
  "page": 1,
  "results": [
    {
      "addresses": [
        {
          "address": "1515 E KNOLLWOOD STREET TAMPA, FL 33610",
          "label": "Main Address"
        }
      ],
      "detail_id": "E941FBE6942475F84E3177712B2CF505",
      "detail_url": "https://www.myfloridalicense.com/portalsearches/VerifyLicensee/LicenseDetail?ID=E941FBE6942475F84E3177712B2CF505",
      "expires": "2028-08-31",
      "license_number": "CFC056678",
      "license_type": "Certified Plumbing Contractor",
      "name": "AARDVARK PLUMBING INC",
      "name_type": "DBA",
      "primary_status": "Current",
      "rank": "Cert Plumbing",
      "secondary_status": "Active",
      "status": "Current, Active"
    }
  ],
  "search_type": "license_number",
  "source_url": "https://www.myfloridalicense.com/portalsearches/VerifyLicensee/Results",
  "total_pages": 1,
  "total_records": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data_as_of` | ISO 8601 timestamp representing the registry's most recent nightly database refresh. |
| `results[].detail_id` | The 32-character hexadecimal identifier used to query detailed records, relations, and complaints for this license. |
| `results[].license_number` | The official license identifier issued by the DBPR, such as CFC056678. |
| `results[].name` | The licensee name or entity trade name associated with this result row. |
| `results[].name_type` | Indicates whether the row reflects the licensee's primary legal name ('Primary') or an alternate business name ('DBA'). |
| `results[].status` | Combined licensing status string, typically pairing primary and secondary standing such as 'Current, Active'. |
| `results[].expires` | Expiration date of the license formatted as YYYY-MM-DD. |
| `results[].addresses[].address` | Single-line physical or mailing street address including city, state, and ZIP code. |
| `total_records` | Total number of result rows matching the search criteria across all pages. |

### Notes

- Providing `license_number` runs a direct search and ignores any name, city, county, or board filter parameters.
- Pagination requires passing the `cursor` formatted as `<page>:<total_records>` alongside the original search arguments.
- A search yielding no matches returns an HTTP 200 response with an empty `results` array and `total_records` set to 0, not an error.
- Pass the returned `detail_id` into [myfloridalicense/get-license-detail](get-license-detail.md) or [myfloridalicense/get-license-complaints](get-license-complaints.md) to access complete licensee profiles and complaint histories.
- Data comes from Florida DBPR licensing registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfloridalicense/search-licenses.json`](../../../catalog/models/myfloridalicense/search-licenses.json) · Store page: https://www.sandbase.ai/model/myfloridalicense/search-licenses
