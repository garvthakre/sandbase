# AusTender Contract Detail API: pricing, parameters and code examples

`tenders-gov-au/contract-detail` · data API · AusTender · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/austender.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-gov-au%2Fcontract-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a `cn_id` such as `CN4279555` (amendments like `CN4111658-A1` are their own ids).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fcontract-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fcontract-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-gov-au/contract-detail", "cn_id": "CN4279555"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-gov-au/contract-detail', {'cn_id': 'CN4279555'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-gov-au/contract-detail", {
  "cn_id": "CN4279555"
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
	result, err := c.Run(ctx, "tenders-gov-au/contract-detail", sandbase.Params{
		"cn_id": "CN4279555",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-gov-au/contract-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cn_id` | string | yes | Contract notice id, `CN` + digits, optionally with an amendment suffix (`-A1`). Case-insensitive; normalised to upper case. Pattern: ^\s*[Cc][Nn][0-9]{1,12}(-[A-Za-z][0-9]{1,4})?\s*$.  |

## Details

The AusTender Contract Detail API returns a single Australian Commonwealth contract notice record matching a specified contract notice identifier (cn_id). The response includes contract details such as title, total value, active dates, UNSPSC classification codes, and procurement methods, alongside buyer and supplier party information including Australian Business Numbers (ABNs) and contact details.

### Use cases

- Verify government contract expenditure, active dates, and award values for specific procurement notices.
- Retrieve verified supplier details, including legal trading names and ABNs, for vendor verification.
- Investigate procurement methods and limited-tender exemption statuses for public procurement audits.
- Track individual contract notice versions and amendments using distinct amendment identifiers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-gov-au/contract-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cn_id": "CN4279555"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cn_id` | string | Yes | Contract notice id, `CN` + digits, optionally with an amendment suffix (`-A1`). Case-insensitive; normalised to upper case. Pattern: ^\s*[Cc][Nn][0-9]{1,12}(-[A-Za-z][0-9]{1,4})?\s*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cn_id": "CN4279555",
  "contract": {
    "award_date": "2026-09-28T23:59:45Z",
    "award_id": "CN4279555-d73f62070cf04f75bcef9291fe3109a5",
    "buyer": {
      "abn": "21075951918",
      "contact_email": "tenders@finance.gov.au",
      "contact_name": null,
      "contact_phone": null,
      "country": null,
      "id": "0eca92f1b09e85a3539c6f52e45918f3",
      "locality": null,
      "name": "Cancer Australia",
      "postal_code": null,
      "region": null,
      "street_address": null
    },
    "cn_id": "CN4279555",
    "contract_end": "2027-06-29T14:00:00Z",
    "contract_start": "2026-09-30T14:00:00Z",
    "currency": "AUD",
    "date_signed": "2026-09-28T23:59:45Z",
    "description": "Procurement of services of Comprehensive Cancer Centre (CCCs) to establish and manage a supported continuous six-week placement for a rural, regional or remo...",
    "exemption": null,
    "exemption_code": null,
    "limited_tender_exempt": "1",
    "limited_tender_reason": null,
    "limited_tender_reason_code": null,
    "ocid": "prod-9d0377744b6446f9a2e9e74202efa541",
    "procurement_method": "limited",
    "procurement_method_details": "Limited tender",
    "published_at": "2026-09-28T23:59:45Z",
    "release_id": "prod-9d0377744b6446f9a2e9e74202efa541-416cd7e59f8e36fd923c583caba8e07a",
    "source_url": "https://api.tenders.gov.au/ocds/findById/CN4279555",
    "status": "active",
    "supplier": {
      "abn": "70388962804",
      "contact_email": "kelsey.moss@canceraustralia.gov.au",
      "contact_name": "Kelsey Moss",
      "contact_phone": "0293579429",
      "country": "AUSTRALIA",
      "id": "4ca1cf5e71b846e099823fc9d6b8fdb8",
      "locality": "Camperdown",
      "name": "Lifehouse Australia as Trustee for the Lifehouse Australia Trust, trading as Chris O'Brien Lifehouse",
      "postal_code": "2050",
      "region": "NSW",
      "street_address": "119-143 Missenden Road, Camperdown NSW 2050"
    },
    "title": "PO1565",
    "unspsc_codes": [
      "85100000"
    ],
    "value": 27500
  },
  "observed_at_ms": 1798473309886,
  "package_published_at": "2026-09-28T23:59:45Z",
  "parties": [
    {
      "party": {
        "abn": "70388962804",
        "contact_email": "kelsey.moss@canceraustralia.gov.au",
        "contact_name": "Kelsey Moss",
        "contact_phone": "0293579429",
        "country": "AUSTRALIA",
        "id": "4ca1cf5e71b846e099823fc9d6b8fdb8",
        "locality": "Camperdown",
        "name": "Lifehouse Australia as Trustee for the Lifehouse Australia Trust, trading as Chris O'Brien Lifehouse",
        "postal_code": "2050",
        "region": "NSW",
        "street_address": "119-143 Missenden Road, Camperdown NSW 2050"
      },
      "roles": [
        "supplier"
      ]
    }
  ],
  "source_url": "https://api.tenders.gov.au/ocds/findById/CN4279555",
  "tags": [
    "contract"
  ],
  "tender_id": "prod-9d0377744b6446f9a2e9e74202efa541"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `contract.cn_id` | The contract notice identifier, including any amendment suffix. |
| `contract.value` | The total financial value of the contract notice in Australian Dollars (AUD). |
| `contract.contract_start` | The start date and time of the contract in ISO 8601 UTC format. |
| `contract.contract_end` | The concluding date and time of the contract in ISO 8601 UTC format. |
| `contract.procurement_method` | The procurement approach used, such as 'limited' or 'open'. |
| `contract.unspsc_codes[]` | UNSPSC classification code indicating the category of goods or services procured. |
| `contract.buyer.abn` | The 11-digit Australian Business Number (ABN) of the procuring government agency. |
| `contract.supplier.abn` | The 11-digit Australian Business Number (ABN) of the awarded vendor entity. |
| `parties[].roles[]` | The procurement roles assigned to the party in OCDS notation, such as 'supplier' or 'procuringEntity'. |

### Notes

- The cn_id parameter is case-insensitive, accepts base notices (such as CN4279555) as well as amendment identifiers (such as CN4111658-A1), and strips leading or trailing whitespace.
- If a contract identifier is not found, the API returns an HTTP 400 status with error code 100.
- To discover contract identifiers published within a specific timeframe, use [tenders-gov-au/contracts-by-date](contracts-by-date.md).
- Data comes from AusTender and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-gov-au/contract-detail.json`](../../../catalog/models/tenders-gov-au/contract-detail.json) · Store page: https://www.sandbase.ai/model/tenders-gov-au/contract-detail
