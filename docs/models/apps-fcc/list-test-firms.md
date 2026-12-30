# FCC Equipment Authorization List Test Firms API: pricing, parameters and code examples

`apps-fcc/list-test-firms` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Flist-test-firms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find accredited test laboratories recognized by the FCC, by name or city.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flist-test-firms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flist-test-firms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/list-test-firms"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/list-test-firms', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/list-test-firms", {});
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
	result, err := c.Run(ctx, "apps-fcc/list-test-firms", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/list-test-firms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City.  |
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page.  |
| `page_size` | number |  | Rows per page (the form's show_records; 500 accepted by the site).  |
| `test_firm_name` | string |  | Firm name prefix.  |

## Details

This API lists FCC-recognized accredited testing laboratories used for equipment authorization testing. Requests can be filtered by firm name prefix or city, with support for pagination controls.

### Use cases

- Verify the accreditation status and designation expiry of a prospective testing laboratory.
- Locate FCC-recognized testing facilities operating within a specific city or region.
- Retrieve official accreditation scopes and FCC test firm identifiers for compliance documentation.
- Audit active Mutual Recognition Agreements (MRAs) and associated foreign accreditation bodies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/list-test-firms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City. |
| `cursor` | string | No | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page. |
| `page_size` | number | No | Rows per page (the form's show_records; 500 accepted by the site). |
| `test_firm_name` | string | No | Firm name prefix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from_record": 1,
  "observed_at_ms": 1798437080841,
  "source_url": "https://apps.fcc.gov/oetcf/eas/reports/TestFirmSearchResult.cfm",
  "test_firm_type": "A",
  "test_firms": [
    {
      "accreditation": "Australian Communications and Media Authority",
      "address": "90 Indian Drive",
      "application_id": "Sokzc7/CyxgB7r+zqlz5CA==",
      "city": "Keysborough, VIC",
      "contact_name": "Simon Grilj",
      "contact_title": "Managing Director",
      "country": "Australia",
      "designation_number": "AU0006",
      "email": "simon@compeng.com.au",
      "expiration_date": "2027-11-30",
      "fax": null,
      "firm_name": "Compliance Engineering Services",
      "location": "Australia",
      "mail_stop": null,
      "mra": "APEC TEL",
      "phone": "613-97633079",
      "po_box": null,
      "scopes_url": "https://apps.fcc.gov/oetcf/eas/reports/ViewTestFirmAccredScopes.cfm?calledFromFrame=N&RequestTimeout=500&regnum_specified=N&test_firm_id=8151",
      "state": null,
      "test_firm_id": "8151",
      "zip_code": "3173"
    }
  ],
  "to_record": 25,
  "total_count": 593
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | The total number of accredited test firms matching the search criteria. |
| `from_record` | The 1-based starting record offset for the current page of results. |
| `to_record` | The 1-based ending record offset for the current page of results. |
| `test_firms[].firm_name` | The registered legal name of the accredited testing firm. |
| `test_firms[].designation_number` | The unique FCC designation identifier assigned to the testing laboratory. |
| `test_firms[].expiration_date` | The expiration date of the laboratory's FCC accreditation in YYYY-MM-DD format. |
| `test_firms[].accreditation` | The recognized accreditation body that authorized the testing laboratory. |
| `test_firms[].mra` | The Mutual Recognition Agreement framework under which the firm operates, such as APEC TEL. |
| `test_firms[].scopes_url` | A direct URL to view the laboratory's detailed accredited testing scopes. |
| `test_firms[].test_firm_id` | The internal numeric identifier assigned to the firm in the FCC database. |

### Notes

- Pagination is controlled using `page_size` and a 1-based starting record offset passed via `cursor`.
- The `test_firm_name` parameter matches laboratory names using a prefix search.
- To find Telecommunication Certification Bodies rather than test labs, use [apps-fcc/list-tcbs](list-tcbs.md).
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/list-test-firms.json`](../../../catalog/models/apps-fcc/list-test-firms.json) · Store page: https://www.sandbase.ai/model/apps-fcc/list-test-firms
