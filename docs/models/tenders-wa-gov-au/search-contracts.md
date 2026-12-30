# Tenders WA (tenders.wa.gov.au) Search Contracts API: pricing, parameters and code examples

`tenders-wa-gov-au/search-contracts` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Fsearch-contracts#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search awarded WA government contracts by keywords, values, dates, or agency IDs. Get summaries with award dates, total values, and contracting agencies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fsearch-contracts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fsearch-contracts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/search-contracts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/search-contracts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/search-contracts", {});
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/search-contracts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/search-contracts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dcsp` | string |  | Dcsp.  |
| `title` | string |  | Contract title filter.  |
| `vet_act` | string |  | Vocational Education and Training Act filter (form field vetAct).  |
| `keywords` | string |  | Keywords.  |
| `min_value` | number |  | Minimum contract value in AUD (form field value).  |
| `reference` | string |  | Contract reference number filter.  |
| `region_id` | number |  | From lookups(regions); -1 or omitted = any.  |
| `work_type` | string |  | Work type.  |
| `unspsc_codes` | array |  | Unspsc codes.  |
| `award_date_to` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `award_date_from` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `closing_date_to` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `starting_date_to` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `closing_date_from` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `starting_date_from` | string |  | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `issuing_business_id` | number |  | From lookups(issuing_agencies); -1 or omitted = any.  |
| `public_authority_id` | number |  | From lookups(public_authorities); -1 or omitted = any.  |
| `aboriginal_participation` | string |  | Aboriginal participation.  |

## Details

This endpoint searches awarded Western Australian government contracts using filters such as keywords, reference numbers, dates, values, and organization identifiers. Results return a list of contract summaries including contracting agencies, award dates, total values, and expiry dates. All search criteria are optional, but identifiers like agencies and regions must match the IDs provided by the lookup service.

### Use cases

- Find awarded contracts matching specific industry keywords or UNSPSC classifications.
- Monitor high-value contract awards issued by a specific public authority.
- Track government procurement spending across designated regions over a specific date range.
- Retrieve contract reference IDs to query full details with the contract retrieval endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/search-contracts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `aboriginal_participation` | string | No | Aboriginal participation. |
| `award_date_from` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `award_date_to` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `closing_date_from` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `closing_date_to` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `dcsp` | string | No | Dcsp. |
| `issuing_business_id` | number | No | From lookups(issuing_agencies); -1 or omitted = any. |
| `keywords` | string | No | Keywords. |
| `min_value` | number | No | Minimum contract value in AUD (form field value). |
| `public_authority_id` | number | No | From lookups(public_authorities); -1 or omitted = any. |
| `reference` | string | No | Contract reference number filter. |
| `region_id` | number | No | From lookups(regions); -1 or omitted = any. |
| `starting_date_from` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `starting_date_to` | string | No | Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `title` | string | No | Contract title filter. |
| `unspsc_codes` | array<string> | No | Unspsc codes. |
| `vet_act` | string | No | Vocational Education and Training Act filter (form field vetAct). |
| `work_type` | string | No | Work type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "contracts": [
    {
      "agency": "Department of Creative Industries, Tourism and Sport",
      "award_date": "2026-12-11",
      "contract_id": "143933",
      "final_expiry_date": "2027-06-30",
      "internal_agency": "Department of Creative Industries, Tourism and Sport",
      "reference": "CITS2680",
      "title": "Temp Personnel - Procurement Support Officer",
      "url": "https://www.tenders.wa.gov.au/watenders/contract/view.action?id=143933",
      "value_aud": 72945,
      "value_text": "$72,945"
    }
  ],
  "count": 50,
  "observed_at_ms": 1798441920710,
  "query": {
    "app": "2",
    "dcsp": "2",
    "issuingBusinessId": "-1",
    "publicAuthorityId": "-1",
    "regionId": "-1",
    "vetAct": "2",
    "workType": "any"
  },
  "truncated": true,
  "url": "https://www.tenders.wa.gov.au/watenders/contract/list.action?noreset=yes&action=contract-search-submit"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contracts[].contract_id` | The unique internal identifier for the awarded contract record. |
| `contracts[].reference` | The official tender or contract reference code assigned by the issuing agency. |
| `contracts[].title` | The descriptive title of the awarded contract. |
| `contracts[].agency` | The primary government agency or department responsible for awarding the contract. |
| `contracts[].award_date` | The date the contract was awarded, formatted as YYYY-MM-DD. |
| `contracts[].final_expiry_date` | The scheduled conclusion or expiration date of the contract, formatted as YYYY-MM-DD. |
| `contracts[].value_aud` | The total awarded contract value represented as a numeric integer in Australian Dollars (AUD). |
| `contracts[].url` | The direct web link to view the contract details on the Tenders WA website. |
| `count` | The total number of contract items returned in the current response. |
| `truncated` | A boolean indicating if the search results exceeded the server limit of 50 records. |

### Notes

- Date filter parameters (`award_date_from`, `closing_date_to`, etc.) require strings formatted strictly as `dd/MM/yyyy`.
- Filter IDs for `public_authority_id`, `issuing_business_id`, and `region_id` can be retrieved using [tenders-wa-gov-au/lookups](lookups.md).
- Results are capped at a maximum of 50 records per search with no pagination; when `truncated` is true, refine the search filters to access omitted records.
- Full individual award specifications can be accessed by passing `contracts[].contract_id` to [tenders-wa-gov-au/get-contract](get-contract.md).
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/search-contracts.json`](../../../catalog/models/tenders-wa-gov-au/search-contracts.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/search-contracts
