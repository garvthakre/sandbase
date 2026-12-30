# India eCourts district court services Get Case by Cnr API: pricing, parameters and code examples

`services-ecourts-gov-in/get-case-by-cnr` · data API · India eCourts district court services · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/india-ecourts-district-court-services.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=services-ecourts-gov-in%2Fget-case-by-cnr#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get district court case stages, parties, advocate details, hearing logs, and judicial orders by providing a 16-character Case Number Record (CNR).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Fget-case-by-cnr#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=services-ecourts-gov-in%2Fget-case-by-cnr#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "services-ecourts-gov-in/get-case-by-cnr", "cnr": "DLND010000012024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('services-ecourts-gov-in/get-case-by-cnr', {'cnr': 'DLND010000012024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("services-ecourts-gov-in/get-case-by-cnr", {
  "cnr": "DLND010000012024"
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
	result, err := c.Run(ctx, "services-ecourts-gov-in/get-case-by-cnr", sandbase.Params{
		"cnr": "DLND010000012024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/services-ecourts-gov-in/get-case-by-cnr` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cnr` | string | yes | 16-character CNR: 2-letter state, 2-letter establishment, 2-digit court, 6-digit serial, 4-digit year (e.g. DLND010000012024). Pattern: ^[A-Za-z]{4}[0-9]{12}$.  |

## Details

This endpoint retrieves the complete public case record for an Indian district court case using its 16-character Case Number Record (CNR). It returns court assignment, case stage, filing and registration dates, party and advocate details, applicable acts, hearing logs, and order listings. A single valid CNR string is required in the request body.

### Use cases

- Track upcoming hearing dates and stage updates for active district court litigation.
- Verify final disposal nature, decision dates, and judicial orders for resolved legal disputes.
- Extract listed petitioners, respondents, and legal counsel for due diligence and conflict checks.
- Catalog applicable acts and sections filed in legal proceedings against an individual or corporate entity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/services-ecourts-gov-in/get-case-by-cnr" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cnr": "DLND010000012024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cnr` | string | Yes | 16-character CNR: 2-letter state, 2-letter establishment, 2-digit court, 6-digit serial, 4-digit year (e.g. DLND010000012024). Pattern: ^[A-Za-z]{4}[0-9]{12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acts": [
    {
      "act": "Recovery of Money",
      "sections": "1908"
    }
  ],
  "case_stage": null,
  "case_status": "Case disposed",
  "case_type": "Misc DJ - MISC. CASES FOR DJ and ADJ",
  "cnr": "DLND010000012024",
  "court_name": "District and Sessions Judge,New Delhi, PHC",
  "court_number_and_judge": "52-District Judge-01",
  "decision_date": "03rd January 2024",
  "disposed": true,
  "efiling_date": null,
  "efiling_number": null,
  "filing_date": "02-01-2024",
  "filing_number": "1/2024",
  "final_orders": [
    {
      "details": "COPY OF JUDICIAL PROCEEDINGS",
      "has_document_link": false,
      "order_date": "03-01-2024",
      "order_number": "2"
    }
  ],
  "first_hearing_date": "02nd January 2024",
  "history": [
    {
      "business_on_date": "03-01-2024",
      "hearing_date": null,
      "judge": "District Judge-01",
      "purpose": "Disposed"
    }
  ],
  "interim_orders": [
    {
      "details": "COPY OF JUDICIAL PROCEEDINGS",
      "has_document_link": false,
      "order_date": "02-01-2024",
      "order_number": "1"
    }
  ],
  "nature_of_disposal": "Uncontested--DISPOSED",
  "next_hearing_date": null,
  "observed_at_ms": 1798473549954,
  "petitioners": [
    {
      "advocates": [
        "ASHOK KUMAR BAHL"
      ],
      "name": "STATE BANK OF INDIA",
      "serial": "1"
    }
  ],
  "registration_date": "02-01-2024",
  "registration_number": "1/2024",
  "respondents": [
    {
      "advocates": [],
      "name": "RAJNI KANTA AND ORS",
      "serial": "1"
    }
  ],
  "source_url": "https://services.ecourts.gov.in/ecourtindia_v6/?p=cnr_status/index",
  "status_fields": [
    {
      "label": "First Hearing Date",
      "value": "02nd January 2024"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cnr` | The unique 16-character alphanumeric identifier for the district court case. |
| `court_name` | The court establishment and complex name handling the matter. |
| `disposed` | Boolean flag indicating whether the case is resolved (true) or pending (false). |
| `filing_date` | Date the case was originally filed, represented in dd-mm-yyyy format. |
| `decision_date` | Date of judgment or disposal as printed on the portal status banner, or null if pending. |
| `petitioners[].name` | Name of a petitioner or plaintiff listed on the court record. |
| `history[].purpose` | The scheduled reason or outcome recorded for a specific hearing date. |
| `final_orders[].order_date` | Date a final order or judgment was entered, formatted as dd-mm-yyyy. |

### Notes

- The cnr parameter must be exactly 16 characters matching the pattern ^[A-Za-z]{4}[0-9]{12}$ (two-letter state, two-letter establishment, two-digit court code, six-digit serial, and four-digit year).
- Dates reflect the portal's original output formatting: table entries use dd-mm-yyyy, whereas status summary blocks use ordinal dates such as '02nd January 2024'.
- Querying an invalid or unassigned CNR returns a not_found error response.
- To look up court codes and jurisdictions associated with court locations, refer to [services-ecourts-gov-in/list-court-complexes](list-court-complexes.md) and [services-ecourts-gov-in/list-establishments](list-establishments.md).
- Data comes from India eCourts district court services and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/services-ecourts-gov-in/get-case-by-cnr.json`](../../../catalog/models/services-ecourts-gov-in/get-case-by-cnr.json) · Store page: https://www.sandbase.ai/model/services-ecourts-gov-in/get-case-by-cnr
