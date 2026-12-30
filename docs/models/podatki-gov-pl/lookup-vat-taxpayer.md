# Poland Tax Portal Lookup VAT Taxpayer API: pricing, parameters and code examples

`podatki-gov-pl/lookup-vat-taxpayer` · data API · Poland Tax Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-tax-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=podatki-gov-pl%2Flookup-vat-taxpayer#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Verifying a Polish company's active VAT status, KRS/REGON numbers, registered address, and whitelisted bank accounts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Flookup-vat-taxpayer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Flookup-vat-taxpayer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "podatki-gov-pl/lookup-vat-taxpayer", "nip": "5260250995"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('podatki-gov-pl/lookup-vat-taxpayer', {'nip': '5260250995'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("podatki-gov-pl/lookup-vat-taxpayer", {
  "nip": "5260250995"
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
	result, err := c.Run(ctx, "podatki-gov-pl/lookup-vat-taxpayer", sandbase.Params{
		"nip": "5260250995",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/podatki-gov-pl/lookup-vat-taxpayer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nip` | string | yes | 10-digit Polish NIP tax identification number (hyphens/spaces stripped).  |
| `date` | string |  | Lookup date in YYYY-MM-DD format (defaults to today, UTC; future dates are rejected).  |

## Details

This API retrieves official VAT taxpayer records from the Polish Ministry of Finance VAT Whitelist (Wykaz podatników VAT). It returns the company's legal name, active VAT status, registered address, identifiers, and registered bank accounts. Queries require a 10-digit Polish tax identification number (NIP) and accept an optional historical lookup date.

### Use cases

- Confirming that a Polish supplier holds active ('Czynny') VAT status before processing taxable invoices.
- Cross-referencing vendor bank account numbers against the whitelist to comply with Polish split-payment regulations.
- Populating vendor master data in ERP systems with official legal names, KRS numbers, and registered addresses.
- Auditing the historical VAT registration status of a counterparty as of a specific invoice date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/podatki-gov-pl/lookup-vat-taxpayer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nip": "5260250995"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Lookup date in YYYY-MM-DD format (defaults to today, UTC; future dates are rejected). |
| `nip` | string | Yes | 10-digit Polish NIP tax identification number (hyphens/spaces stripped). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "account_count": 158,
  "account_numbers": [
    "58103015080000000503131332"
  ],
  "krs": "0000010681",
  "name": "ORANGE POLSKA SPÓŁKA AKCYJNA",
  "nip": "5260250995",
  "registration_legal_date": "1996-01-01",
  "regon": "012100784",
  "request_id": "6z8df-99kfemf",
  "residence_address": "ALEJE JEROZOLIMSKIE 160, 02-326 WARSZAWA",
  "status_vat": "Czynny",
  "working_address": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status_vat` | Current VAT registration status of the entity (for example, 'Czynny' indicates active status). |
| `name` | Full legal registered business name of the taxpayer. |
| `nip` | The 10-digit Polish tax identification number (Numer Identyfikacji Podatkowej). |
| `regon` | The 9-digit or 14-digit statistical business identifier (REGON). |
| `krs` | National Court Register (KRS) number formatted as a 10-digit string, or null if not applicable. |
| `residence_address` | Official registered legal address of the taxpayer. |
| `registration_legal_date` | Date the entity was legally registered for VAT in YYYY-MM-DD format. |
| `account_count` | Total count of whitelisted bank accounts associated with the taxpayer. |
| `account_numbers[]` | List of 26-digit Polish bank account numbers (NRB format without country code) registered to this taxpayer. |
| `request_id` | Unique audit identifier generated by the Ministry of Finance for the lookup request. |

### Notes

- The `nip` parameter must be a 10-digit string; any hyphens or spaces are stripped prior to the lookup.
- The `date` parameter must follow the YYYY-MM-DD format, defaults to today in UTC, and rejects dates in the future.
- To verify a single bank account directly against a taxpayer rather than retrieving all accounts, use [podatki-gov-pl/verify-vat-bank-account](verify-vat-bank-account.md).
- Data comes from Poland Tax Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/podatki-gov-pl/lookup-vat-taxpayer.json`](../../../catalog/models/podatki-gov-pl/lookup-vat-taxpayer.json) · Store page: https://www.sandbase.ai/model/podatki-gov-pl/lookup-vat-taxpayer
