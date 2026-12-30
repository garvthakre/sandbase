# Poland Tax Portal Verify Vat Bank Account API: pricing, parameters and code examples

`podatki-gov-pl/verify-vat-bank-account` · data API · Poland Tax Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/poland-tax-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=podatki-gov-pl%2Fverify-vat-bank-account#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Compliance verification before paying a Polish VAT invoice (split-payment / White List check).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Fverify-vat-bank-account#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=podatki-gov-pl%2Fverify-vat-bank-account#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "podatki-gov-pl/verify-vat-bank-account", "bank_account": "58103015080000000503131332", "nip": "5260250995"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('podatki-gov-pl/verify-vat-bank-account', {'bank_account': '58103015080000000503131332', 'nip': '5260250995'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("podatki-gov-pl/verify-vat-bank-account", {
  "bank_account": "58103015080000000503131332",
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
	result, err := c.Run(ctx, "podatki-gov-pl/verify-vat-bank-account", sandbase.Params{
		"bank_account": "58103015080000000503131332",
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

Same call via the path form: `POST /v1/api/podatki-gov-pl/verify-vat-bank-account` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nip` | string | yes | 10-digit Polish NIP.  |
| `date` | string |  | Verification date in YYYY-MM-DD format (defaults to today, UTC; future dates are rejected).  |
| `bank_account` | string | yes | 26-digit Polish NRB bank account number (spaces/PL prefix stripped).  |

## Details

This API verifies whether a 26-digit Polish bank account number is registered to a given tax identification number (NIP) on the Ministry of Finance VAT Whitelist. It requires a 10-digit NIP and a 26-digit account number, with an optional verification date. The response returns a boolean confirmation, the raw registry status, and verification metadata for audit purposes.

### Use cases

- Verify vendor bank account numbers prior to executing B2B invoice payments under Polish VAT rules.
- Automate split-payment compliance checks within accounts payable and ERP systems.
- Validate supplier banking details during procurement onboarding workflows.
- Store verification request IDs and timestamps to satisfy tax audit and due diligence requirements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/podatki-gov-pl/verify-vat-bank-account" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"bank_account": "58103015080000000503131332", "nip": "5260250995"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bank_account` | string | Yes | 26-digit Polish NRB bank account number (spaces/PL prefix stripped). |
| `date` | string | No | Verification date in YYYY-MM-DD format (defaults to today, UTC; future dates are rejected). |
| `nip` | string | Yes | 10-digit Polish NIP. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "account_assigned": true,
  "bank_account": "58103015080000000503131332",
  "nip": "5260250995",
  "raw_status": "TAK",
  "request_date_time": "28-12-2026 08:11:27",
  "request_id": "fnSFB-99kfemf"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `account_assigned` | True if the bank account is registered to the specified NIP on the queried date, false otherwise. |
| `bank_account` | The 26-digit Polish bank account number (NRB) submitted for verification. |
| `nip` | The 10-digit Polish tax identification number submitted for verification. |
| `raw_status` | The raw status code returned by the Ministry of Finance registry, such as 'TAK'. |
| `request_date_time` | The timestamp when the verification was performed, formatted as DD-MM-YYYY HH:mm:ss. |
| `request_id` | A unique identifier assigned to the verification check for audit logging. |

### Notes

- The `bank_account` parameter must be a 26-digit string with any spaces or the 'PL' prefix removed.
- The `date` parameter must be provided in YYYY-MM-DD format; it defaults to the current UTC date and rejects future dates.
- To retrieve full company profiles and complete lists of registered accounts, use [podatki-gov-pl/lookup-vat-taxpayer](lookup-vat-taxpayer.md).
- Data comes from Poland Tax Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/podatki-gov-pl/verify-vat-bank-account.json`](../../../catalog/models/podatki-gov-pl/verify-vat-bank-account.json) · Store page: https://www.sandbase.ai/model/podatki-gov-pl/verify-vat-bank-account
