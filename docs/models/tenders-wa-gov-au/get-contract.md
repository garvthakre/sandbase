# Tenders WA (tenders.wa.gov.au) Get Contract API: pricing, parameters and code examples

`tenders-wa-gov-au/get-contract` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Fget-contract#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_contracts, search_contracts or get_tender (awarded), to read who won, for how much and for how long.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fget-contract#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fget-contract#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/get-contract", "contract_id": "142413"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/get-contract', {'contract_id': '142413'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/get-contract", {
  "contract_id": "142413"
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/get-contract", sandbase.Params{
		"contract_id": "142413",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/get-contract` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `contract_id` | string | yes | Numeric contract id (e.g. 142413) or a pasted contract/view.action URL carrying id=.  |

## Details

This API retrieves the complete public record for an awarded contract published on Tenders WA. It accepts a single numeric contract identifier or a standard contract view URL. The response includes award dates, contract terms, values, winning contractor details, and links to any associated tender.

### Use cases

- Look up the winning contractor and contract value following a search in the contract index.
- Check the contract start and final expiry dates to forecast contract renewals.
- Extract the awarded contract record linked to an awarded tender record.
- Track the total number of submissions and procurement methods used by specific Western Australian public authorities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/get-contract" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contract_id": "142413"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `contract_id` | string | Yes | Numeric contract id (e.g. 142413) or a pasted contract/view.action URL carrying id=. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Robertson Drive, Bunbury, WA, Australia, 6230",
  "associated_tender": {
    "tender_id": "69911",
    "title": "Supply and Delivery of One (1) x New or Second-Hand Excavator for South Regional TAFE, Albany Campus (mobile classroom) (SRT2026023)",
    "url": "https://www.tenders.wa.gov.au/watenders/tender/display/tender-details.action?id=69911&action=display-tender-details"
  },
  "award_date": "2026-09-14",
  "closing_date": "2026-08-10",
  "commencement_date": "2026-09-15",
  "contract_id": "142413",
  "contract_term": "One Off",
  "contractors": [
    {
      "address": "107 Allen Road Forrestdale WA Australia 6112",
      "name": "Hitachi Construction Machinery"
    }
  ],
  "description": "The Customer is seeking offers for the provision of supply and delivery of One (1) new 6 tonne excavator as described in this Request. The provision is for o...",
  "extra_fields": [],
  "final_expiry_date": "2026-12-13",
  "initial_expiry_date": "2026-12-13",
  "number_of_submissions": 8,
  "observed_at_ms": 1798441916117,
  "original_contract_value": {
    "amount_aud": 133067,
    "basis": "Fixed Price",
    "text": "$133,067 (Fixed Price)"
  },
  "panel_contract": false,
  "procurement_method": "Open Advertisement",
  "public_authority": "South Regional TAFE",
  "reference_number": "SRT2026023",
  "regions": [
    "Great Southern"
  ],
  "title": "Supply and Delivery of One (1) x New or Second-Hand Excavator for South Regional TAFE, Albany Campus (mobile classroom)",
  "type_of_work": "Goods and Services",
  "unspsc": [
    {
      "name": "Track excavators",
      "percent": 100
    }
  ],
  "url": "https://www.tenders.wa.gov.au/watenders/contract/view.action?id=142413"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contract_id` | The unique numeric identifier of the contract on Tenders WA. |
| `public_authority` | The Western Australian government department, agency, or authority that issued the contract. |
| `associated_tender.tender_id` | The numeric identifier of the tender that resulted in this contract. |
| `contractors[].name` | The business name of the awarded supplier or contractor. |
| `original_contract_value.amount_aud` | The awarded contract value parsed as an integer in Australian dollars (AUD). |
| `original_contract_value.basis` | The pricing basis for the contract value, such as Fixed Price. |
| `number_of_submissions` | The total count of bids or offers submitted by vendors for this procurement. |
| `award_date` | The date when the contract was formally awarded, formatted as YYYY-MM-DD. |
| `final_expiry_date` | The final conclusion date of the contract term, formatted as YYYY-MM-DD. |
| `unspsc[].name` | The descriptive category name from the United Nations Standard Products and Services Code classification. |

### Notes

- The contract_id parameter accepts either the numeric ID as a string or the full URL from the Tenders WA website.
- Contract manager and developer contact details (names, phone numbers, and email addresses) are intentionally omitted from responses.
- If the requested contract ID does not exist, the API returns an HTTP 200 response with a message indicating the contract does not exist.
- Contract IDs can be discovered using [tenders-wa-gov-au/search-contracts](search-contracts.md) or extracted from the awarded_contract_id field in [tenders-wa-gov-au/get-tender](get-tender.md).
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/get-contract.json`](../../../catalog/models/tenders-wa-gov-au/get-contract.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/get-contract
