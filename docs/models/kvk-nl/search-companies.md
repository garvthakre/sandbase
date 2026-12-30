# KVK (Netherlands Business Register) Search Companies API: pricing, parameters and code examples

`kvk-nl/search-companies` · data API · KVK (Netherlands Business Register) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kvk-netherlands-business-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kvk-nl%2Fsearch-companies#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when finding Dutch businesses, verifying KVK registration numbers, legal forms (BV/NV/EMZ), addresses, trade names, or active/deregistered status in the Netherlands.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kvk-nl%2Fsearch-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kvk-nl%2Fsearch-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kvk-nl/search-companies", "query": "ASML Holding"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kvk-nl/search-companies', {'query': 'ASML Holding'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kvk-nl/search-companies", {
  "query": "ASML Holding"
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
	result, err := c.Run(ctx, "kvk-nl/search-companies", sandbase.Params{
		"query": "ASML Holding",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kvk-nl/search-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of results per page (1-100).  |
| `query` | string | yes | Company name, trade name, 8-digit KVK number, address, or keyword.  |
| `offset` | number |  | Zero-based result offset for pagination.  |
| `status` | string |  | Filter by registration status: all, active (ingeschreven), or deregistered (uitgeschreven).  |
| `branch_type` | string |  | Filter by establishment type: all, main (hoofdvestiging), branch (nevenvestiging), or legal_entity (geenVestiging).  |
| `include_expired_names` | boolean |  | Include matches on expired trade names (vervallenHandelsnamen).  |

## Details

This API searches the Dutch trade register (KVK Handelsregister) and returns matching business records, including headquarters, branches, and legal entities. It requires a text query such as a company name, trade name, 8-digit KVK number, address, or keyword. It also accepts optional filters for registration status, establishment type, expired trade names, and pagination.

### Use cases

- Verify 8-digit KVK registration numbers and legal forms during Dutch customer or vendor onboarding.
- Look up registered physical and postal addresses for businesses located in the Netherlands.
- Identify all headquarters and branch establishments associated with a parent corporate entity.
- Check whether a Dutch business is actively registered or has been deregistered.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kvk-nl/search-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ASML Holding"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `branch_type` | string | No | Filter by establishment type: all, main (hoofdvestiging), branch (nevenvestiging), or legal_entity (geenVestiging). |
| `include_expired_names` | boolean | No | Include matches on expired trade names (vervallenHandelsnamen). |
| `limit` | number | No | Maximum number of results per page (1-100). |
| `offset` | number | No | Zero-based result offset for pagination. |
| `query` | string | Yes | Company name, trade name, 8-digit KVK number, address, or keyword. |
| `status` | string | No | Filter by registration status: all, active (ingeschreven), or deregistered (uitgeschreven). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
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
  "has_more": false,
  "limit": 10,
  "next_offset": null,
  "offset": 0,
  "query": "ASML Holding",
  "source_url": "https://www.kvk.nl/zoeken/?source=handelsregister&q=ASML+Holding&start=0&site=handelsregister",
  "total_hits": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].kvk_number` | The official 8-digit Chamber of Commerce registration number of the enterprise. |
| `companies[].branch_number` | The 12-digit establishment identifier (vestigingsnummer), or null if the record represents a pure legal entity rather than a physical location. |
| `companies[].active` | Boolean flag indicating whether the registration is currently active. |
| `companies[].legal_form_code` | Standard abbreviation of the Dutch legal entity form, such as NV or BV. |
| `companies[].registration_type` | Classification of the entry in the register, such as Hoofdvestiging (headquarters), Nevenvestiging (branch), or Rechtspersoon (legal entity). |
| `companies[].visiting_address.postal_code` | Postal code of the physical location, formatted as four digits followed by two uppercase letters. |
| `companies[].former_names[]` | Historical trade names previously registered to the company. |
| `total_hits` | The total number of records matching the search query across the register. |

### Notes

- Paginate through results using the zero-based `offset` parameter combined with `limit` (accepts values from 1 to 100).
- Filter results by establishment category with `branch_type` (`all`, `main`, `branch`, or `legal_entity`) and active state with `status` (`all`, `active`, or `deregistered`).
- To retrieve full profile details for a specific entity after locating its identifier, use [kvk-nl/get-company](get-company.md).
- Data comes from KVK (Netherlands Business Register) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kvk-nl/search-companies.json`](../../../catalog/models/kvk-nl/search-companies.json) · Store page: https://www.sandbase.ai/model/kvk-nl/search-companies
