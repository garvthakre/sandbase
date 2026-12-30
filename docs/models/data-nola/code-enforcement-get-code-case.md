# City of New Orleans Code Enforcement Get Code Case API: pricing, parameters and code examples

`data-nola/code-enforcement-get-code-case` · data API · City of New Orleans · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/city-of-new-orleans.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-nola%2Fcode-enforcement-get-code-case#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_code_cases, or with a case number from a notice: what the violations are, whether the owner was found guilty or the property declared blighted, and when the next hearing is.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fcode-enforcement-get-code-case#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-nola%2Fcode-enforcement-get-code-case#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-nola/code-enforcement-get-code-case", "case_number": "26-13709-MPM"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-nola/code-enforcement-get-code-case', {'case_number': '26-13709-MPM'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-nola/code-enforcement-get-code-case", {
  "case_number": "26-13709-MPM"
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
	result, err := c.Run(ctx, "data-nola/code-enforcement-get-code-case", sandbase.Params{
		"case_number": "26-13709-MPM",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-nola/code-enforcement-get-code-case` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `case_id` | number |  | Case id from a search record, e.g. 204130.  |
| `case_number` | string |  | Case number, e.g. 15-07921-MPM; case-insensitive.  |

## Details

This API retrieves a single City of New Orleans code enforcement case by either its unique numeric case ID or alphanumeric case number. The response includes complete case metadata, lists of cited code violations, hearing schedules and outcomes, and inspection histories.

### Use cases

- Look up specific municipal violations cited on a property after receiving an enforcement notice.
- Verify the date, time, and judgments for upcoming or past administrative hearings.
- Confirm whether a property has unresolved inspections or has been declared blighted.
- Review historical permit numbers associated with an open code enforcement case.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-nola/code-enforcement-get-code-case" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "26-13709-MPM"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_id` | number | No | Case id from a search record, e.g. 204130. |
| `case_number` | string | No | Case number, e.g. 15-07921-MPM; case-insensitive. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "5530 New England Dr",
  "case_id": 339938,
  "case_number": "26-13709-MPM",
  "city": "New Orleans",
  "filed_date": "2026-12-23",
  "geo_address": "5530 New England Dr",
  "geopin": "41118048",
  "hearings": [],
  "initial_inspection_date": null,
  "initial_inspection_result": null,
  "inspections": [],
  "last_hearing_date": null,
  "last_hearing_result": null,
  "last_permit_filed_date": "2015-08-05",
  "last_permit_number": "15-23373-HVAC",
  "last_permit_status": "Certificate of Completion",
  "last_permit_type": "Mechanical HVAC",
  "license": {
    "attribution": "City of New Orleans, Code Enforcement",
    "name": "Creative Commons 1.0 Universal (Public Domain Dedication)",
    "url": "http://creativecommons.org/publicdomain/zero/1.0/legalcode"
  },
  "next_hearing_date": null,
  "observed_at_ms": 1798477111839,
  "raw": {
    "casefiled": "2026-12-23T13:30:56.000",
    "caseid": "339938",
    "caseno": "26-13709-MPM",
    "city": "New Orleans",
    "geoaddress": "5530 New England Dr",
    "geopin": "41118048",
    "keystatus": "The case was filed on 12/23/2026 and the property is awaiting inspection to proceed further.",
    "lastpermit": "15-23373-HVAC",
    "location": "5530 New England Dr",
    "o_c": "Open",
    "permitfiling": "2015-08-05T09:05:19.000",
    "permitstatus": "Certificate of Completion",
    "permittype": "Mechanical HVAC",
    "stage": "1 - Inspection",
    "statdate": "2026-12-23T13:30:56.000",
    "state": "LA",
    "xpos": "3723624.1",
    "ypos": "563755.85",
    "zipcode": "70129"
  },
  "recordation_date": null,
  "source_url": "https://data.nola.gov/resource/u6yx-v2tw.json?caseid=339938",
  "stage": "1 - Inspection",
  "state": "LA",
  "status": "Open",
  "status_date": "2026-12-23",
  "status_detail": "The case was filed on 12/23/2026 and the property is awaiting inspection to proceed further.",
  "title_research_date": null,
  "truncated": {
    "hearings": false,
    "inspections": false,
    "violations": false
  },
  "violations": [],
  "zip": "70129"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_id` | The unique numeric identifier for the code enforcement case. |
| `case_number` | The alphanumeric case reference string, such as 26-13709-MPM. |
| `stage` | The current processing stage of the enforcement case (for example, '1 - Inspection'). |
| `status` | The high-level status of the case, typically 'Open' or 'Closed'. |
| `status_detail` | A text narrative detailing the current case status and next procedural steps. |
| `geopin` | The municipal geographic parcel identification number for the property. |
| `last_permit_number` | The permit number of the most recent permit on file for this address, if any. |
| `truncated.violations` | A boolean indicating whether the violations array was capped at the 100 most recent entries. |
| `raw` | An object containing the original unmapped case record attributes exactly as published by the city. |

### Notes

- Provide either `case_id` or `case_number` (case-insensitive); if a `case_number` maps to multiple records, the API returns an `invalid_input` error listing the matching IDs.
- The `violations`, `hearings`, and `inspections` arrays return up to 100 of the newest entries; consult the `truncated` object to see if additional records exist.
- If you do not have a case number, query [data-nola/code-enforcement-search-code-cases](code-enforcement-search-code-cases.md) first to find cases by address or status.
- Data comes from City of New Orleans and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-nola/code-enforcement-get-code-case.json`](../../../catalog/models/data-nola/code-enforcement-get-code-case.json) · Store page: https://www.sandbase.ai/model/data-nola/code-enforcement-get-code-case
