# Florida DBPR licensing registry Get License Detail API: pricing, parameters and code examples

`myfloridalicense/get-license-detail` · data API · Florida DBPR licensing registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/florida-dbpr-licensing-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=myfloridalicense%2Fget-license-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_licenses, with a row's detail_id, for the full license record and current status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fget-license-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=myfloridalicense%2Fget-license-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "myfloridalicense/get-license-detail", "detail_id": "E941FBE6942475F84E3177712B2CF505"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('myfloridalicense/get-license-detail', {'detail_id': 'E941FBE6942475F84E3177712B2CF505'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("myfloridalicense/get-license-detail", {
  "detail_id": "E941FBE6942475F84E3177712B2CF505"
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
	result, err := c.Run(ctx, "myfloridalicense/get-license-detail", sandbase.Params{
		"detail_id": "E941FBE6942475F84E3177712B2CF505",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/myfloridalicense/get-license-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `detail_id` | string | yes | The 32-hex licensee id from search_licenses, or a pasted LicenseDetail?ID= / LicenseDetail.asp?id= URL.  |

## Details

This API retrieves detailed license records from the Florida Department of Business and Professional Regulation (DBPR) registry. It requires a 32-character hexadecimal detail ID or a direct license detail URL. The response includes license status, issue and expiration dates, licensee address, DBA names, and qualification details.

### Use cases

- Verifying whether a contractor's Florida professional license is currently active and in good standing.
- Confirming business DBA names, alternate trade names, and registered physical addresses for compliance checks.
- Monitoring upcoming license expiration dates for licensed professionals and businesses in Florida.
- Obtaining the numeric internal ID needed to query license relationships and complaint history.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/myfloridalicense/get-license-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"detail_id": "E941FBE6942475F84E3177712B2CF505"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `detail_id` | string | Yes | The 32-hex licensee id from search_licenses, or a pasted LicenseDetail?ID= / LicenseDetail.asp?id= URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternate_names": [
    "<tr><td><strong>AARDVARK PLUMBING CO</strong></td></tr>"
  ],
  "county": "Hillsborough",
  "dba_name": "AARDVARK PLUMBING INC",
  "detail_id": "E941FBE6942475F84E3177712B2CF505",
  "expires": "2028-08-31",
  "internal_id": "830082",
  "license_number": "CFC056678",
  "license_type": "Certified Plumbing Contractor",
  "licensure_date": "1993-05-25",
  "main_address": "1515 E KNOLLWOOD STREET, TAMPA Florida 33610",
  "name": "SMITH, LAWRENCE C",
  "name_type": "Primary Name",
  "observed_at_ms": 1798437877808,
  "primary_status": "Current",
  "rank": "Cert Plumbing",
  "secondary_status": "Active",
  "source_url": "https://www.myfloridalicense.com/portalsearches/VerifyLicensee/LicenseDetail?ID=E941FBE6942475F84E3177712B2CF505",
  "special_qualifications": [
    {
      "effective": "2010-01-29",
      "name": "Construction Business",
      "scope": null
    }
  ],
  "status": "Current,Active"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `license_number` | Official state license identifier string issued by the DBPR. |
| `license_type` | Full category or classification name of the issued license. |
| `status` | Combined primary and secondary license standing as reported by the registry. |
| `licensure_date` | Original license grant date formatted as YYYY-MM-DD. |
| `expires` | Current license expiration date formatted as YYYY-MM-DD. |
| `main_address` | Registered primary physical address, including street, city, state, and postal code. |
| `internal_id` | Numeric ID string used by DBPR forms to link related records and complaint filings. |
| `special_qualifications[].effective` | Date on which a specific qualification or endorsement took effect, formatted as YYYY-MM-DD. |
| `special_qualifications[].name` | Title or description of the special qualification or endorsement held under the license. |

### Notes

- The `detail_id` parameter accepts either the 32-character hex ID obtained from [myfloridalicense/search-licenses](search-licenses.md) or a full LicenseDetail URL.
- If the requested `detail_id` does not exist or has been removed from the registry, the API returns a not_found error.
- Use the returned `internal_id` value to query complaint records using [myfloridalicense/get-license-complaints](get-license-complaints.md).
- Data comes from Florida DBPR licensing registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/myfloridalicense/get-license-detail.json`](../../../catalog/models/myfloridalicense/get-license-detail.json) · Store page: https://www.sandbase.ai/model/myfloridalicense/get-license-detail
