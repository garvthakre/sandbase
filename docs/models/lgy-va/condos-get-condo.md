# VA Loan Guaranty Hub Condos Get Condo API: pricing, parameters and code examples

`lgy-va/condos-get-condo` · data API · VA Loan Guaranty Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/va-loan-guaranty-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lgy-va%2Fcondos-get-condo#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Retrieve the full status, address, and review dates for a specific VA condo record when you already have its numeric ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fcondos-get-condo#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fcondos-get-condo#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lgy-va/condos-get-condo", "id": 643383}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lgy-va/condos-get-condo', {'id': 643383})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lgy-va/condos-get-condo", {
  "id": 643383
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
	result, err := c.Run(ctx, "lgy-va/condos-get-condo", sandbase.Params{
		"id": 643383,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lgy-va/condos-get-condo` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number | yes | Internal numeric VA LGY condominium ID (e.g. 643383).  |

## Details

The VA Loan Guaranty Hub Condos Get Condo API retrieves a single condominium approval record using its internal numeric LGY identifier. It returns the condo's physical address, approval status, internal codes, and review dates. This endpoint requires the numeric internal ID of the property record.

### Use cases

- Verify the approval disposition and review timeline for a specific VA loan condominium application.
- Retrieve the full street address and county location for a known VA condo record.
- Check whether a condominium development has been approved, rejected, or remains pending review.
- Look up a condominium's external condo identifier using its internal LGY ID.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lgy-va/condos-get-condo" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 643383}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | Yes | Internal numeric VA LGY condominium ID (e.g. 643383). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "191 SE 20TH AVE",
  "approval_request_received_date": "2026-02-12",
  "city": "DEERFIELD BEACH",
  "condo_id": "003903",
  "county": "BROWARD",
  "development_code": "C",
  "disposition_code": "Rejected",
  "id": 643383,
  "name": "1 OCEAN BOULEVARD CONDOMINIUM",
  "review_completed_date": "2026-03-05",
  "state": "FL",
  "zip_code": "33441",
  "zip_plus_four": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique internal numeric identifier for the condominium record within the VA LGY system. |
| `condo_id` | The assigned VA condominium identification number as a zero-padded string. |
| `name` | The legal or registered name of the condominium development. |
| `disposition_code` | The decision status of the condominium review, such as 'Rejected' or approved. |
| `approval_request_received_date` | The date the condo approval request was submitted, formatted as YYYY-MM-DD. |
| `review_completed_date` | The date the review process was concluded, formatted as YYYY-MM-DD. |
| `address` | The street address of the condominium property. |
| `development_code` | A single-letter code classifying the property development type. |
| `zip_plus_four` | The 4-digit ZIP code extension, which can be null if unrecorded. |

### Notes

- The input requires an integer `id` representing the internal VA LGY record ID, not the string-based `condo_id`.
- If you do not have the internal record ID, search by location or project name using [lgy-va/condos-search-condos](condos-search-condos.md).
- Dates are returned in ISO 8601 extended calendar format (`YYYY-MM-DD`), and optional address elements like `zip_plus_four` may return `null`.
- Data comes from VA Loan Guaranty Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lgy-va/condos-get-condo.json`](../../../catalog/models/lgy-va/condos-get-condo.json) · Store page: https://www.sandbase.ai/model/lgy-va/condos-get-condo
