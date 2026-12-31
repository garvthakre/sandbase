# GovTribe Vendor Details API: pricing, parameters and code examples

`govtribe/get-vendor` · data API · GovTribe · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govtribe.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govtribe%2Fget-vendor#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a govtribe.com/vendors/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-vendor#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govtribe%2Fget-vendor#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govtribe/get-vendor", "url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govtribe/get-vendor', {'url': 'https://govtribe.com/vendors/canadian-commercial-corporation-98247'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govtribe/get-vendor", {
  "url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247"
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
	result, err := c.Run(ctx, "govtribe/get-vendor", sandbase.Params{
		"url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govtribe/get-vendor` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | govtribe.com/vendors/<slug> URL, or a vendor slug.  |

## Details

The GovTribe Get Vendor API retrieves a detailed federal contractor profile from GovTribe, including identification codes, SAM.gov registration details, financial obligations, and award history. It accepts a GovTribe vendor URL or slug as its input. Use this endpoint to look up entity details when given vendor links from other GovTribe contract or opportunity endpoints.

### Use cases

- Verify a contractor's active SAM.gov registration status and expiration date before teaming.
- Retrieve entity identifiers like CAGE code, UEI, and primary NAICS for compliance checks.
- Analyze a vendor's annual federal contract obligations and top contracting agencies.
- Inspect recent federal prime contract awards tied to an awardee discovered through search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govtribe/get-vendor" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | govtribe.com/vendors/<slug> URL, or a vendor slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cage": "98247",
  "facts": [
    {
      "code": null,
      "date": null,
      "details": [],
      "label": "UEI",
      "links": [],
      "share": null,
      "value": "FA38CTVQM319"
    }
  ],
  "location": "Ottawa, ON",
  "name": "Canadian Commercial Corporation",
  "obligations_by_year": [
    {
      "fiscal_year": "FY2027",
      "note": "To date",
      "obligated": "$0",
      "obligated_usd": 0
    }
  ],
  "parent": {
    "name": "Government Of Canada",
    "url": "https://govtribe.com/vendors/government-of-canada"
  },
  "primary_naics": {
    "code": "921190",
    "name": "Other General Government Support",
    "url": "https://govtribe.com/category/naics/921190-other-general-government-support"
  },
  "quick_answers": [
    {
      "answer": "Yes. Canadian Commercial Corporation's SAM.gov registration is active through December 22, 2027.",
      "question": "Is Canadian Commercial Corporation registered in SAM.gov?"
    }
  ],
  "recent_awards": [
    {
      "agency": "Land and Maritime (DLA)",
      "awarded": "2026-09-29",
      "contract_number": "SPE7LX26F17AM",
      "obligated": "$2,515",
      "obligated_usd": 2515,
      "title": "Tube assembly, metal",
      "url": "https://govtribe.com/award/federal-contract-award/delivery-order-spe7lx26d0069-spe7lx26f17am"
    }
  ],
  "sam_registration": {
    "expires": "2027-12-22",
    "status": "Active"
  },
  "summary": "Canadian Commercial Corporation, a Crown corporation of the Government of Canada, operates as a foreign government entity prime contractor facilitating gover...",
  "top_agencies": [
    {
      "agency": "Department of the Army",
      "obligated": "$1,233,612,176",
      "obligated_usd": 1233612176,
      "rank": 1,
      "share": "79%",
      "url": "https://govtribe.com/agency/federal-agency/department-of-the-army"
    }
  ],
  "uei": "FA38CTVQM319",
  "url": "https://govtribe.com/vendors/canadian-commercial-corporation-98247",
  "website": "https://ccc.ca"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The legal business name of the federal contractor. |
| `uei` | The Unique Entity ID assigned to the vendor in SAM.gov. |
| `cage` | The Commercial and Government Entity (CAGE) code for the vendor. |
| `sam_registration.status` | The current status of the vendor's registration in SAM.gov, such as Active. |
| `sam_registration.expires` | The expiration date of the vendor's SAM.gov registration in YYYY-MM-DD format. |
| `primary_naics.code` | The 6-digit primary North American Industry Classification System (NAICS) code for the vendor. |
| `obligations_by_year[].obligated_usd` | Total contract funding obligated to the vendor in the specified fiscal year, expressed as an integer in USD. |
| `top_agencies[].agency` | The federal department or agency funding the vendor's contracts. |
| `top_agencies[].share` | The percentage share of total obligations coming from the agency, represented as a string with a percent sign. |
| `recent_awards[].contract_number` | The procurement instrument identifier or delivery order number for the awarded contract. |

### Notes

- The `url` parameter accepts either a full GovTribe vendor profile URL (e.g., `https://govtribe.com/vendors/canadian-commercial-corporation-98247`) or just the vendor slug (e.g., `canadian-commercial-corporation-98247`).
- Vendor slugs can be discovered via awardee links returned by [govtribe/get-award](get-award.md) or [govtribe/list-opportunities](list-opportunities.md).
- Financial figures are provided in dual formats: human-readable strings with currency symbols and numeric integers in USD (`obligated_usd`).
- Data comes from GovTribe and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govtribe/get-vendor.json`](../../../catalog/models/govtribe/get-vendor.json) · Store page: https://www.sandbase.ai/model/govtribe/get-vendor
