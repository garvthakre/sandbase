# FCC Equipment Authorization TCB Directory API: pricing, parameters and code examples

`apps-fcc/list-tcbs` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Flist-tcbs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List FCC-recognized Telecommunication Certification Bodies, scopes, and contact details by filtering on TCB code, organization name, city, or scope ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flist-tcbs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flist-tcbs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/list-tcbs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/list-tcbs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/list-tcbs", {});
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
	result, err := c.Run(ctx, "apps-fcc/list-tcbs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/list-tcbs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City.  |
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page.  |
| `tcb_code` | string |  | TCB code, e.g. US0101.  |
| `tcb_name` | string |  | TCB name prefix.  |
| `page_size` | number |  | Rows per page (the form's show_records; 500 accepted by the site).  |
| `tcb_scope` | string |  | Scope code A1..A4, B1..B4. Pattern: ^[AB][1-4]$.  |

## Details

This API lists FCC-recognized Telecommunication Certification Bodies (TCBs) along with their approved scopes, codes, and contact details. It accepts optional search filters such as TCB code, organization name prefix, city, and scope identifier. Sending an empty request returns all registered TCB records across paginated results.

### Use cases

- Look up valid TCB codes to use as search filters in equipment authorization queries.
- Identify certification bodies authorized for a specific equipment scope such as A1 or B2.
- Retrieve official contact and address details for a given certification firm by name or code.
- Audit active Telecommunication Certification Bodies and their scope authorizations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/list-tcbs" \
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
| `tcb_code` | string | No | TCB code, e.g. US0101. |
| `tcb_name` | string | No | TCB name prefix. |
| `tcb_scope` | string | No | Scope code A1..A4, B1..B4. Pattern: ^[AB][1-4]$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from_record": 1,
  "observed_at_ms": 1798437081153,
  "source_url": "https://apps.fcc.gov/oetcf/tcb/reports/TCBSearchResult.cfm",
  "tcbs": [
    {
      "address": "11/03/2027",
      "city": "3060 Williams Drive Suite 300 #104",
      "contact_email": null,
      "contact_lines": [
        "22031"
      ],
      "contact_name": "22031",
      "contact_phone": null,
      "country": "Virginia",
      "scope": "A1",
      "state": "Fairfax",
      "tcb_code": "US0101",
      "tcb_name": "ACB, Inc.",
      "zip_code": "United States"
    }
  ],
  "to_record": 25,
  "total_count": 276
}
```

### Response fields

| Field | Meaning |
|---|---|
| `from_record` | The 1-based index of the first record included in the current page. |
| `to_record` | The 1-based index of the last record included in the current page. |
| `total_count` | The total number of TCB and scope records matching the query. |
| `tcbs[]` | List of matching TCB records, with one entry per approved scope. |
| `tcbs[].tcb_code` | The FCC-assigned identifier for the certification body, such as US0101. |
| `tcbs[].tcb_name` | The legal business name of the Telecommunication Certification Body. |
| `tcbs[].scope` | The specific authorization scope code held by the organization, matching values A1 through A4 or B1 through B4. |
| `tcbs[].contact_lines` | Array of contact or postal address lines associated with the organization listing. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved from the FCC portal. |

### Notes

- Results return one entry per approved scope code rather than one entry per physical organization.
- Pagination is managed via `cursor`, which accepts the 1-based record offset for the next page, alongside an optional `page_size` parameter.
- The `tcb_scope` parameter requires a code matching the pattern `^[AB][1-4]$`.
- TCB codes discovered through this endpoint can be passed to [apps-fcc/search-authorizations](search-authorizations.md) to filter equipment grants.
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/list-tcbs.json`](../../../catalog/models/apps-fcc/list-tcbs.json) · Store page: https://www.sandbase.ai/model/apps-fcc/list-tcbs
