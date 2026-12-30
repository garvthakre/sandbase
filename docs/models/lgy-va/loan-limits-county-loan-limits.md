# VA Loan Guaranty Hub Loan Limits County Loan Limits API: pricing, parameters and code examples

`lgy-va/loan-limits-county-loan-limits` · data API · VA Loan Guaranty Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/va-loan-guaranty-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lgy-va%2Floan-limits-county-loan-limits#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Check VA home loan guaranty limits for a US state or county.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Floan-limits-county-loan-limits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Floan-limits-county-loan-limits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lgy-va/loan-limits-county-loan-limits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lgy-va/loan-limits-county-loan-limits', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lgy-va/loan-limits-county-loan-limits", {});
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
	result, err := c.Run(ctx, "lgy-va/loan-limits-county-loan-limits", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lgy-va/loan-limits-county-loan-limits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `state` | string |  | Full US state or territory name (e.g. Alaska, California).  |
| `county` | string |  | Case-insensitive county name substring filter.  |
| `offset` | number |  | Offset.  |

## Details

This API retrieves VA loan guaranty limits across US counties alongside the national baseline default loan limit. It accepts optional filters for the full state or territory name and county name substrings, with support for offset-based pagination.

### Use cases

- Determine the maximum VA loan guaranty limit for a specific county when underwriting a mortgage.
- Check whether a target purchase location qualifies for high-cost county loan limits above the national baseline.
- Display baseline and county-specific loan ceilings in borrower-facing mortgage affordability calculators.
- Export a complete reference table of VA county loan limits for automated loan origination platforms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lgy-va/loan-limits-county-loan-limits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `county` | string | No | Case-insensitive county name substring filter. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `state` | string | No | Full US state or territory name (e.g. Alaska, California). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "has_more": true,
    "next_offset": 50
  },
  "default_loan_limit": 832750,
  "limits": [
    {
      "county": "Aleutians East",
      "loan_limit": 1249125,
      "state": "Alaska"
    }
  ],
  "returned_count": 50,
  "total_count": 267
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.has_more` | A boolean indicating whether additional records exist beyond the current page. |
| `continuation.next_offset` | The numeric offset value to submit in the next request to fetch the subsequent page of results. |
| `default_loan_limit` | The national baseline VA loan guaranty limit expressed in USD. |
| `limits[].county` | The name of the county for the specific loan limit record. |
| `limits[].loan_limit` | The maximum VA loan guaranty limit for the specified county in USD. |
| `limits[].state` | The full name of the US state or territory where the county is located. |
| `returned_count` | The number of county loan limit records returned in the current response. |
| `total_count` | The total number of county records matching the query parameters. |

### Notes

- The `state` parameter requires full state or territory names (such as 'Alaska' or 'California') rather than two-letter postal abbreviations.
- Pagination is controlled using the `limit` and `offset` parameters, with `continuation.next_offset` providing the next index when `continuation.has_more` is true.
- The `county` parameter performs a case-insensitive substring search across county names.
- To verify eligible properties in the same market, you can check condominium approval status using [lgy-va/condos-search-condos](condos-search-condos.md).
- Data comes from VA Loan Guaranty Hub and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lgy-va/loan-limits-county-loan-limits.json`](../../../catalog/models/lgy-va/loan-limits-county-loan-limits.json) · Store page: https://www.sandbase.ai/model/lgy-va/loan-limits-county-loan-limits
