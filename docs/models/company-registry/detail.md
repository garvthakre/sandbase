# Company Registry Entity Profile by ID API: pricing, parameters and code examples

`company-registry/detail` · data API · Company Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/company-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=company-registry%2Fdetail#inspect)

**Price:** $0.001188 per run in this example (actual price may vary) · **Modes:** sync

Look up an official company profile from an international or national register using its registration number.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001188 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001188)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fdetail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=company-registry%2Fdetail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "company-registry/detail", "company_id": "HWUPKR0MPOU8FGXBT394"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('company-registry/detail', {'company_id': 'HWUPKR0MPOU8FGXBT394'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("company-registry/detail", {
  "company_id": "HWUPKR0MPOU8FGXBT394"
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
	result, err := c.Run(ctx, "company-registry/detail", sandbase.Params{
		"company_id": "HWUPKR0MPOU8FGXBT394",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/company-registry/detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `registry` | string |  | Which official register to use: gleif (worldwide, companies with an LEI), uk (Companies House), fr (France), cz (Czechia, detail only), tw (Taiwan, approved companies only), sg (Singapore), pl or pl_associations…  |
| `company_id` | string | yes | The company's official number in the chosen register: a 20-character LEI for gleif, a company number such as 00445790 or SC001111 for uk, a 9-digit SIREN for fr, an IČO of up to 8 digits for cz, an 8-digit unified…  |

## Details

This endpoint returns official registration details for a single company from registers such as GLEIF, the UK, France, Czechia, Taiwan, Singapore, or Poland. Requests require a valid company identifier, such as an LEI, SIREN, or local registration code, along with an optional registry code. The returned fields vary by jurisdiction, reflecting the data fields maintained by each official registry.

### Use cases

- Verify corporate legal status and legal names for onboarding business clients.
- Collect headquarters and registered office addresses for corporate records.
- Inspect LEI renewal dates and associated BIC codes for financial institutions.
- Check historical and alternate company names during compliance reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/company-registry/detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_id": "HWUPKR0MPOU8FGXBT394"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_id` | string | Yes | The company's official number in the chosen register: a 20-character LEI for gleif, a company number such as 00445790 or SC001111 for uk, a 9-digit SIREN for fr, an IČO of up to 8 digits for cz, an 8-digit unified number for tw, a UEN such as 197201770G for sg, or a KRS number of up to 10 digits for pl and pl_associations. The register's own page link works too. charges and filings take a UK number; commercial_register and trade_licenses take a Czech one. Other forms are rejected before any charge. |
| `registry` | string | No | Which official register to use: gleif (worldwide, companies with an LEI), uk (Companies House), fr (France), cz (Czechia, detail only), tw (Taiwan, approved companies only), sg (Singapore), pl or pl_associations (Poland, companies or associations and foundations, detail only), or a US state in search: us_ny, us_pa, us_tx, us_co, us_or, us_ct. The default is gleif; officers takes uk (the default) or fr. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "detail",
  "platform": "company_registry",
  "results": {
    "bic_codes": [
      "APLEUS66XXX"
    ],
    "category": "GENERAL",
    "city": "Cupertino",
    "collected_at": "2026-12-27T14:48:05+00:00",
    "company_id": "HWUPKR0MPOU8FGXBT394",
    "country": "US",
    "founded_on": "1977-01-03T00:00:00+00:00",
    "headquarters_address": "One Apple Park Way, Cupertino, US-CA, 95014, US",
    "jurisdiction": "US-CA",
    "legal_form": "H1UM",
    "lei": "HWUPKR0MPOU8FGXBT394",
    "license": "CC0 1.0",
    "managing_lou": "5493001KJTIIGC8Y1R12",
    "name": "Apple Inc.",
    "next_renewal_at": "2027-03-08T17:27:20+00:00",
    "other_names": [
      "Apple Computer, Inc."
    ],
    "platform": "company_registry",
    "postal_code": "95014",
    "registered_address": "C/O C T Corporation System, 330 N. Brand Blvd, Suite 700, Glendale, US-CA, 91203, US",
    "registration_authority": "RA000598",
    "registration_id": "806592",
    "registration_status": "ISSUED",
    "registry": "gleif",
    "source_registry": "GLEIF Global LEI Index",
    "status": "active",
    "updated_at": "2026-03-03T16:34:33+00:00",
    "url": "https://search.gleif.org/#/record/HWUPKR0MPOU8FGXBT394"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.company_id` | The official identifier assigned to the company by the chosen register. |
| `results.name` | The primary registered legal name of the entity. |
| `results.status` | The current corporate standing, such as active. |
| `results.headquarters_address` | The primary operational street address for the organization. |
| `results.registered_address` | The formal address filed with the incorporation authority. |
| `results.founded_on` | The timestamp indicating when the entity was incorporated or formed. |
| `results.bic_codes[]` | A Bank Identifier Code connected to the legal entity. |
| `results.source_registry` | The specific official authority or index providing the entry. |

### Notes

- Input numbers must match local rules, such as 20 characters for an LEI, 9 digits for a French SIREN, or an 8-digit IČO for Czechia.
- Nonexistent identifiers and struck-off Polish companies return an empty results object.
- Fields not captured by a particular jurisdiction's registry are excluded from the output.

### Pricing

$0.001188 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/company-registry/detail.json`](../../../catalog/models/company-registry/detail.json) · Store page: https://www.sandbase.ai/model/company-registry/detail
