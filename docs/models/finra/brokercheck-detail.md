# FINRA bond, equity short Brokercheck Detail API: pricing, parameters and code examples

`finra/brokercheck-detail` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbrokercheck-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One known CRD number or a brokercheck.finra.org summary URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbrokercheck-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbrokercheck-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/brokercheck-detail", "crd": "7784", "kind": "firm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/brokercheck-detail', {'crd': '7784', 'kind': 'firm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/brokercheck-detail", {
  "crd": "7784",
  "kind": "firm"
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
	result, err := c.Run(ctx, "finra/brokercheck-detail", sandbase.Params{
		"crd": "7784",
		"kind": "firm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/brokercheck-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `crd` | string |  | CRD number. Pattern: ^[0-9]+$.  |
| `url` | string |  | A brokercheck.finra.org firm or individual summary URL.  |
| `kind` | string |  | Kind.  |

## Details

This endpoint returns the complete FINRA BrokerCheck profile for a specific firm or individual. It provides registration scopes, regulatory disclosure totals, office addresses, direct ownership structures, and jurisdictional approvals. Requests require either a numeric CRD identifier with an entity kind, or a direct BrokerCheck summary URL.

### Use cases

- Auditing an investment firm's regulatory history and arbitration case counts during due diligence.
- Verifying executive titles and direct ownership records for a registered broker-dealer.
- Confirming whether a brokerage holds active registrations across specific US states.
- Validating primary office locations and SEC registration numbers for counterparty compliance checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/brokercheck-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"crd": "7784", "kind": "firm"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `crd` | string | No | CRD number. Pattern: ^[0-9]+$. |
| `kind` | string | No | Kind. |
| `url` | string | No | A brokercheck.finra.org firm or individual summary URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "SMITHFIELD",
    "country": "UNITED STATES",
    "postal_code": "02917",
    "state": "RI",
    "street1": "900 SALEM STREET",
    "street2": null
  },
  "bc_scope": "ACTIVE",
  "crd": "7784",
  "disclosures": [
    {
      "count": 24,
      "type": "Regulatory Event"
    }
  ],
  "has_bc_disclosures": true,
  "has_ia_disclosures": true,
  "ia_scope": null,
  "kind": "firm",
  "name": "FIDELITY BROKERAGE SERVICES LLC",
  "observed_at_ms": 1798477690650,
  "other_names": [
    "FIDELITY BROKERAGE SERVICES LLC"
  ],
  "profile": {
    "affiliateDisclosures": {
      "nonRegisteredAffiliateDisclosureCount": 12
    },
    "basicInformation": {
      "bcScope": "ACTIVE",
      "bdSECNumber": "23292",
      "crs": {
        "crsType": "BD",
        "fileId": "64d676a2-caf1-4409-8d57-4b2003090708"
      },
      "districtName": "Boston",
      "finraLastApprovalDate": "01/15/1979",
      "finraRegistered": "Y",
      "firmId": 7784,
      "firmName": "FIDELITY BROKERAGE SERVICES LLC",
      "firmSize": "Large",
      "firmStatus": "Approved",
      "firmStatusDate": "01/05/1979",
      "firmType": "Limited Liability Company",
      "fiscalMonthEndCode": "December",
      "formedDate": "06/08/2000",
      "formedState": "Delaware",
      "isLegacy": "N",
      "legacyReportStatus": "Not Requested",
      "otherNames": [
        "FIDELITY BROKERAGE SERVICES LLC"
      ],
      "regulator": "SEC"
    },
    "bdDisclosureFlag": "Y",
    "directOwners": [
      {
        "bcScope": "NotInScope",
        "crdNumber": "",
        "legalName": "FIDELITY GLOBAL BROKERAGE GROUP, INC.",
        "position": "MEMBER"
      }
    ],
    "disclosures": [
      {
        "disclosureCount": 24,
        "disclosureType": "Regulatory Event"
      }
    ],
    "firmAddressDetails": {
      "businessPhoneNumber": "617-563-7000",
      "finraLastApprovalDate": "1979-01-15T00:00:00",
      "mailingAddress": {
        "city": "WESTLAKE",
        "country": "UNITED STATES",
        "postalCode": "76262",
        "state": "TX",
        "street1": "TWO DESTINY WAY",
        "street2": "MAIL ZONE: WG3D"
      },
      "officeAddress": {
        "city": "SMITHFIELD",
        "country": "UNITED STATES",
        "postalCode": "02917",
        "state": "RI",
        "street1": "900 SALEM STREET"
      }
    },
    "iaDisclosureFlag": "Y",
    "registrations": {
      "approvedFinraRegistrationCount": 1,
      "approvedSECRegistrationCount": 1,
      "approvedSRORegistrationCount": 2,
      "approvedStateRegistrationCount": 53,
      "businessTypeCount": 16,
      "hasAffliation": "Y",
      "referOtherBd": "N",
      "stateList": [
        {
          "state": "Alabama"
        }
      ]
    }
  },
  "source": "api.brokercheck.finra.org/search/firm/{crd}",
  "url": "https://brokercheck.finra.org/firm/summary/7784"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `crd` | The Central Registration Depository (CRD) identifier assigned to the entity. |
| `bc_scope` | Current BrokerCheck operational status, such as 'ACTIVE'. |
| `disclosures[].count` | The total number of reported records for the specified disclosure category. |
| `disclosures[].type` | The disclosure category name, such as 'Regulatory Event' or 'Arbitration'. |
| `profile.basicInformation.bdSECNumber` | The SEC broker-dealer registration number assigned to the firm. |
| `profile.directOwners[].legalName` | The full legal name of a direct corporate owner or executive officer. |
| `profile.directOwners[].position` | The specific corporate role or title held by the owner or officer. |
| `profile.registrations.approvedStateRegistrationCount` | The total number of approved state-level registrations maintained by the firm. |
| `profile.firmAddressDetails.officeAddress.postalCode` | Postal ZIP code of the primary operating office. |

### Notes

- Requests accept either a numeric `crd` string with a `kind` parameter ('firm' or individual), or a direct `url` from brokercheck.finra.org.
- To look up an unknown CRD number by firm or broker name, query [finra/brokercheck-search](brokercheck-search.md).
- The `crd` parameter must match the regex pattern ^[0-9]+$.
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/brokercheck-detail.json`](../../../catalog/models/finra/brokercheck-detail.json) · Store page: https://www.sandbase.ai/model/finra/brokercheck-detail
