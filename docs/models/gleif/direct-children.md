# GLEIF Direct Children API: pricing, parameters and code examples

`gleif/direct-children` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fdirect-children#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Page through reported direct accounting-consolidated children for an LEI.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fdirect-children#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fdirect-children#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/direct-children", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/direct-children', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/direct-children", {
  "lei": "724500Y6DUVHQD6OXN27"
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
	result, err := c.Run(ctx, "gleif/direct-children", sandbase.Params{
		"lei": "724500Y6DUVHQD6OXN27",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/direct-children` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |

## Details

This API returns a paginated list of reported direct accounting-consolidated child entities associated with a specific Legal Entity Identifier (LEI). It requires a 20-character alphanumeric LEI and accepts optional page and limit parameters. The data reflects only formally reported direct relationships and excludes unreported ownership structures.

### Use cases

- Identify immediate subsidiary entities consolidated directly under a parent corporation.
- Perform Know-Your-Customer (KYC) onboarding across an organization's first-tier legal subsidiaries.
- Map corporate exposure and credit risk across directly controlled operational entities.
- Audit legal entity hierarchies by comparing reported accounting subsidiaries against internal registry records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/direct-children" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lei": "724500Y6DUVHQD6OXN27"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lei` | string | Yes | Pattern: ^[A-Z0-9]{20}$. |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "golden_copy_published_at": "2026-12-28T00:00:00Z",
  "next_url": null,
  "observed_at_ms": 1798441623250,
  "pagination": {
    "currentPage": 1,
    "from": 1,
    "lastPage": 1,
    "perPage": 20,
    "to": 11,
    "total": 11
  },
  "records": [
    {
      "attributes": {
        "bic": null,
        "conformityFlag": "CONFORMING",
        "entity": {
          "associatedEntity": {
            "lei": null,
            "name": null
          },
          "category": "GENERAL",
          "creationDate": "2002-01-08T00:00:00Z",
          "eventGroups": [],
          "expiration": {
            "date": null,
            "reason": null
          },
          "headquartersAddress": {
            "addressLines": [
              "De Run 6501"
            ],
            "addressNumber": null,
            "addressNumberWithinBuilding": null,
            "city": "Veldhoven",
            "country": "NL",
            "language": "en",
            "mailRouting": null,
            "postalCode": "5504 DR",
            "region": "NL-NB"
          },
          "jurisdiction": "TW",
          "legalAddress": {
            "addressLines": [
              "No.1, 11F."
            ],
            "addressNumber": null,
            "addressNumberWithinBuilding": null,
            "city": "Hsinchu City",
            "country": "TW",
            "language": "en",
            "mailRouting": null,
            "postalCode": "300044",
            "region": "TW-HSQ"
          },
          "legalForm": {
            "id": "Y45C",
            "other": null
          },
          "legalName": {
            "language": "zh",
            "name": "台灣艾司摩爾股份有限公司"
          },
          "otherAddresses": [],
          "otherNames": [],
          "registeredAs": "13006301",
          "registeredAt": {
            "id": "RA000551",
            "other": null
          },
          "status": "ACTIVE",
          "subCategory": null,
          "successorEntities": [],
          "successorEntity": {
            "lei": null,
            "name": null
          },
          "transliteratedOtherNames": [
            {
              "language": "zh",
              "name": "ASML Taiwan Ltd.",
              "type": "PREFERRED_ASCII_TRANSLITERATED_LEGAL_NAME"
            }
          ]
        },
        "gem": null,
        "lei": "254900IX7T301XE78O22",
        "mic": null,
        "ocid": null,
        "openSupplyHub": null,
        "permid": "5000636502",
        "qcc": "QTWBN5H42T",
        "registration": {
          "corroborationLevel": "FULLY_CORROBORATED",
          "initialRegistrationDate": "2025-11-11T16:01:27Z",
          "lastUpdateDate": "2026-10-23T18:17:20Z",
          "managingLou": "5493001KJTIIGC8Y1R12",
          "nextRenewalDate": "2027-11-11T16:01:27Z",
          "otherValidationAuthorities": [],
          "status": "ISSUED",
          "validatedAs": "13006301",
          "validatedAt": {
            "id": "RA000551",
            "other": null
          }
        },
        "spglobal": [
          "1848619744"
        ]
      },
      "id": "254900IX7T301XE78O22",
      "relationships": {
        "direct-children": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/direct-children",
            "relationship-records": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/direct-child-relationships"
          }
        },
        "direct-parent": {
          "links": {
            "lei-record": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/direct-parent",
            "relationship-record": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/direct-parent-relationship"
          }
        },
        "field-modifications": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/field-modifications"
          }
        },
        "lei-issuer": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/lei-issuer"
          }
        },
        "managing-lou": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/managing-lou"
          }
        },
        "ultimate-parent": {
          "links": {
            "lei-record": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/ultimate-parent",
            "relationship-record": "https://api.gleif.org/api/v1/lei-records/254900IX7T301XE78O22/ultimate-parent-relationship"
          }
        }
      },
      "type": "lei-records"
    }
  ],
  "scope": "Global registered LEIs. Parent/child links describe reported accounting consolidation, not every ownership relationship. Reporting exceptions preserve their ...",
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-children?page%5Bnumber%5D=1&page%5Bsize%5D=20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].id` | The 20-character Legal Entity Identifier (LEI) of the direct child entity. |
| `records[].attributes.entity.legalName.name` | The official registered legal name of the child entity. |
| `records[].attributes.entity.jurisdiction` | The two-character country or regional jurisdiction code where the child entity is legally incorporated. |
| `records[].attributes.entity.legalAddress.country` | The two-letter ISO country code of the child entity's official registered legal address. |
| `records[].attributes.entity.status` | The operational status of the child entity, such as ACTIVE. |
| `records[].attributes.registration.status` | The status of the child entity's LEI record registration, such as ISSUED. |
| `pagination.total` | The total number of direct child entities found for the queried LEI. |
| `pagination.currentPage` | The current page number returned in the response. |
| `golden_copy_published_at` | An ISO 8601 timestamp showing when the GLEIF golden copy dataset was generated. |

### Notes

- The `lei` parameter must be a 20-character string matching the regex pattern `^[A-Z0-9]{20}$`.
- Responses are paginated using `page` and `limit`, with summary navigation details provided in the `pagination` object.
- This endpoint only provides first-tier direct relationships; use [gleif/ultimate-children](ultimate-children.md) for end-of-chain subsidiaries or [gleif/direct-parent](direct-parent.md) to trace upward ownership.
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/direct-children.json`](../../../catalog/models/gleif/direct-children.json) · Store page: https://www.sandbase.ai/model/gleif/direct-children
