# Los Angeles County Assessor Portal Get Parcel Change History API: pricing, parameters and code examples

`portal-assessor-lacounty/get-parcel-change-history` · data API · Los Angeles County Assessor Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/los-angeles-county-assessor-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=portal-assessor-lacounty%2Fget-parcel-change-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trace how a parcel was created or deleted and which AIN replaced it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-change-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=portal-assessor-lacounty%2Fget-parcel-change-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "portal-assessor-lacounty/get-parcel-change-history", "ain": "3061012028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('portal-assessor-lacounty/get-parcel-change-history', {'ain': '3061012028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("portal-assessor-lacounty/get-parcel-change-history", {
  "ain": "3061012028"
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
	result, err := c.Run(ctx, "portal-assessor-lacounty/get-parcel-change-history", sandbase.Params{
		"ain": "3061012028",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/portal-assessor-lacounty/get-parcel-change-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ain` | string | yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts…  |

## Details

This endpoint returns the boundary and lineage change history for a single parcel in Los Angeles County, covering events such as lot splits, merges, and deletions. It requires a 10-digit Assessor Identification Number (AIN) or a formatted 4-3-3 Assessor Parcel Number (APN). The resulting records track predecessor and successor AINs alongside change types and effective dates.

### Use cases

- Identify the new successor AIN assigned after an existing parcel was split or retired.
- Trace historical predecessor parcel numbers merged to form a current property.
- Determine the effective date and classification of a historical lot line adjustment.
- Audit chain of title records when resolving gaps in historical property boundaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/portal-assessor-lacounty/get-parcel-change-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ain": "3061012028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ain` | string | Yes | 10-digit Assessor Identification Number (AIN), e.g. `3061012028`, or the same number as a 4-3-3 APN with hyphens or spaces (`3061-012-028`). Hyphens and spaces are stripped before the call; the portal API only accepts the 10-digit form. Pattern: ^[0-9]{4}[- ]?[0-9]{3}[- ]?[0-9]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ain": "3061012028",
  "apn": "3061-012-028",
  "changes": [],
  "count": 0,
  "observed_at_ms": 1798473527843,
  "portal_url": "https://portal.assessor.lacounty.gov/parceldetail/3061012028",
  "source_url": "https://portal.assessor.lacounty.gov/api/parcel_parcelchange?ain=3061012028"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ain` | The 10-digit unformatted Assessor Identification Number identifying the parcel. |
| `apn` | The Assessor Parcel Number formatted as a hyphenated 4-3-3 string. |
| `changes` | A list of parcel change event records, including splits, merges, and successor parcel associations. |
| `count` | The total number of change event records in the changes array. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the parcel change data was retrieved. |
| `portal_url` | The URL to the parcel detail page on the Los Angeles County Assessor portal. |
| `source_url` | The underlying county portal API endpoint URL queried for the parcel change records. |

### Notes

- The ain parameter accepts both a raw 10-digit string and a hyphenated or space-separated 4-3-3 APN, which is normalized prior to lookup.
- Valid parcels that have never experienced a split, merge, or boundary revision return an HTTP 200 with an empty changes array and a count of 0.
- To look up current property characteristics or verify active parcel status, use [portal-assessor-lacounty/get-parcel](get-parcel.md).
- Data comes from Los Angeles County Assessor Portal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/portal-assessor-lacounty/get-parcel-change-history.json`](../../../catalog/models/portal-assessor-lacounty/get-parcel-change-history.json) · Store page: https://www.sandbase.ai/model/portal-assessor-lacounty/get-parcel-change-history
