# VA Loan Guaranty Hub Condos Search Condos API: pricing, parameters and code examples

`lgy-va/condos-search-condos` · data API · VA Loan Guaranty Hub · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/va-loan-guaranty-hub.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=lgy-va%2Fcondos-search-condos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find VA-approved or reviewed condominium developments in a US state or territory by name, city, county, or 6-character VA condo ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fcondos-search-condos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=lgy-va%2Fcondos-search-condos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "lgy-va/condos-search-condos", "state_code": "FL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('lgy-va/condos-search-condos', {'state_code': 'FL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("lgy-va/condos-search-condos", {
  "state_code": "FL"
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
	result, err := c.Run(ctx, "lgy-va/condos-search-condos", sandbase.Params{
		"state_code": "FL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/lgy-va/condos-search-condos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City name filter.  |
| `limit` | number |  | Maximum number of condo records to return in this page.  |
| `county` | string |  | County name filter.  |
| `offset` | number |  | Zero-based offset into the matching condo list.  |
| `station` | string |  | VA Regional Loan Center station number (e.g. 317).  |
| `condo_id` | string |  | VA condominium development business ID (typically 6 characters, e.g. 003903).  |
| `condo_name` | string |  | Partial or full condominium development name.  |
| `state_code` | string | yes | Two-letter US state or territory code (e.g. FL, CA, TX, DC, PR). Pattern: ^[A-Za-z]{2}$.  |
| `approved_only` | boolean |  | When true, return only VA-approved condominiums.  |

## Details

This endpoint returns VA condominium approval and review reports filtered by US state or territory and optional parameters such as city, county, development name, or VA condo ID. It provides review histories, location details, and approval statuses for developments assessed for VA-guaranteed home loans.

### Use cases

- Verify if a specific condominium development is approved for VA home loan financing.
- Retrieve all reviewed condominium developments within a target city or county.
- Look up a condominium record using its 6-character VA condo ID.
- Monitor recent VA condo review dispositions and received dates across a state.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/lgy-va/condos-search-condos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state_code": "FL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `approved_only` | boolean | No | When true, return only VA-approved condominiums. |
| `city` | string | No | City name filter. |
| `condo_id` | string | No | VA condominium development business ID (typically 6 characters, e.g. 003903). |
| `condo_name` | string | No | Partial or full condominium development name. |
| `county` | string | No | County name filter. |
| `limit` | number | No | Maximum number of condo records to return in this page. |
| `offset` | number | No | Zero-based offset into the matching condo list. |
| `state_code` | string | Yes | Two-letter US state or territory code (e.g. FL, CA, TX, DC, PR). Pattern: ^[A-Za-z]{2}$. |
| `station` | string | No | VA Regional Loan Center station number (e.g. 317). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "condos": [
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
  ],
  "continuation": {
    "has_more": true,
    "next_offset": 50
  },
  "returned_count": 50,
  "state_code": "FL",
  "total_count": 6394
}
```

### Response fields

| Field | Meaning |
|---|---|
| `condos[].id` | Internal numeric identifier for the specific condominium review record. |
| `condos[].condo_id` | Six-character alphanumeric VA condominium development identifier. |
| `condos[].name` | Full legal or registered name of the condominium development. |
| `condos[].disposition_code` | Status of the VA review outcome, such as 'Accepted Without Conditions' or 'Rejected'. |
| `condos[].approval_request_received_date` | Date the VA received the condominium approval request, formatted as YYYY-MM-DD. |
| `condos[].review_completed_date` | Date the VA completed its condominium review, formatted as YYYY-MM-DD. |
| `condos[].city` | City where the condominium development is located. |
| `condos[].county` | County where the condominium development is located. |
| `continuation.has_more` | Boolean flag indicating whether more matching records exist beyond the current page. |
| `total_count` | Total number of condominium records matching the search criteria. |

### Notes

- The `state_code` parameter requires a two-letter US state or territory abbreviation (e.g., 'FL', 'CA', 'PR').
- Pagination uses `limit` to control page size and `offset` to skip records, with `continuation.next_offset` indicating the offset for the next page.
- Set `approved_only` to `true` to filter out records with rejected or pending dispositions.
- To retrieve full details for a specific complex after searching, query [lgy-va/condos-get-condo](condos-get-condo.md) using the development's ID.
- Data comes from VA Loan Guaranty Hub and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/lgy-va/condos-search-condos.json`](../../../catalog/models/lgy-va/condos-search-condos.json) · Store page: https://www.sandbase.ai/model/lgy-va/condos-search-condos
