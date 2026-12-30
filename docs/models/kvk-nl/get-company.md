# KVK (Netherlands Business Register) Get Company API: pricing, parameters and code examples

`kvk-nl/get-company` · data API · KVK (Netherlands Business Register) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kvk-netherlands-business-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kvk-nl%2Fget-company#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when you already have an 8-digit Dutch KVK registration number and want its structured official registration record, legal form, address, trade names, and branches.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kvk-nl%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kvk-nl%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kvk-nl/get-company", "kvk_number": "17085815"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kvk-nl/get-company', {'kvk_number': '17085815'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kvk-nl/get-company", {
  "kvk_number": "17085815"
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
	result, err := c.Run(ctx, "kvk-nl/get-company", sandbase.Params{
		"kvk_number": "17085815",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kvk-nl/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kvk_number` | string | yes | Exact 8-digit KVK registration number (e.g., 17085815 for ASML Holding N.V.). Pattern: ^[0-9]{8}$.  |

## Details

This API retrieves Dutch Handelsregister registration details for a business using its exact 8-digit KVK number. It returns the primary establishment profile—including legal form, trade names, status, and physical address—alongside all associated legal entity and branch records.

### Use cases

- Verifying the legal status and registration details of Dutch companies during vendor onboarding or KYC workflows.
- Retrieving statutory names and registered visiting addresses to populate legal contracts and invoices.
- Tracking corporate name changes by reviewing historical trade and former legal names.
- Inspecting corporate branch structures to distinguish between a company's legal entity and its individual establishments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kvk-nl/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kvk_number": "17085815"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kvk_number` | string | Yes | Exact 8-digit KVK registration number (e.g., 17085815 for ASML Holding N.V.). Pattern: ^[0-9]{8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company": {
    "active": true,
    "activity_description": "Het oprichten van, deelnemen in en het beheren\nen financieren van vennootschappen/\nondernemingen werkzaam op het gebied van\nontwikkeling, fabricage en verhan...",
    "branch_number": "000014503441",
    "former_names": [
      "ASM Lithography Holding N.V."
    ],
    "is_branch": true,
    "kvk_number": "17085815",
    "legal_form": "Naamloze Vennootschap",
    "legal_form_code": "NV",
    "name": "ASML Holding",
    "postal_address": null,
    "registration_date": "1994-10-03",
    "registration_type": "Hoofdvestiging",
    "source_status": "Actueel",
    "statutory_name": "ASML Holding N.V.",
    "trade_names": [
      "ASML Holding"
    ],
    "visiting_address": {
      "city": "Veldhoven",
      "country": null,
      "house_number": "6501",
      "house_number_addition": null,
      "postal_code": "5504DR",
      "street": "De Run"
    }
  },
  "kvk_number": "17085815",
  "records": [
    {
      "active": true,
      "activity_description": "Het oprichten van, deelnemen in en het beheren\nen financieren van vennootschappen/\nondernemingen werkzaam op het gebied van\nontwikkeling, fabricage en verhan...",
      "branch_number": "000014503441",
      "former_names": [
        "ASM Lithography Holding N.V."
      ],
      "is_branch": true,
      "kvk_number": "17085815",
      "legal_form": "Naamloze Vennootschap",
      "legal_form_code": "NV",
      "name": "ASML Holding",
      "postal_address": null,
      "registration_date": "1994-10-03",
      "registration_type": "Hoofdvestiging",
      "source_status": "Actueel",
      "statutory_name": "ASML Holding N.V.",
      "trade_names": [
        "ASML Holding"
      ],
      "visiting_address": {
        "city": "Veldhoven",
        "country": null,
        "house_number": "6501",
        "house_number_addition": null,
        "postal_code": "5504DR",
        "street": "De Run"
      }
    }
  ],
  "source_url": "https://www.kvk.nl/zoeken/?source=handelsregister&q=17085815&start=0&site=handelsregister",
  "total_records": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company.kvk_number` | The exact 8-digit Chamber of Commerce registration number for the company. |
| `company.statutory_name` | The official registered legal name of the organization. |
| `company.legal_form` | The formal Dutch corporate legal structure, such as 'Naamloze Vennootschap' or 'Besloten Vennootschap'. |
| `company.registration_date` | The date the establishment or company was registered, formatted as YYYY-MM-DD. |
| `company.is_branch` | Boolean flag indicating whether the record represents an establishment branch (true) or a legal entity (false). |
| `company.former_names[]` | Prior legal or trade names previously registered by the entity. |
| `company.visiting_address.postal_code` | The postal code of the company's registered physical location. |
| `records[].registration_type` | The category of the record, such as 'Hoofdvestiging' (head office), 'Nevenvestiging' (branch office), or 'Rechtspersoon' (legal entity). |
| `total_records` | The total number of entity and branch records associated with this KVK number. |

### Notes

- The `kvk_number` parameter must be an 8-digit numeric string matching the pattern `^[0-9]{8}$`.
- If you do not have an exact KVK number, look it up by name or location using [kvk-nl/search-companies](search-companies.md).
- Address fields like `postal_address` or subfields within `visiting_address` may be `null` depending on what the entity has registered.
- Data comes from KVK (Netherlands Business Register) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kvk-nl/get-company.json`](../../../catalog/models/kvk-nl/get-company.json) · Store page: https://www.sandbase.ai/model/kvk-nl/get-company
