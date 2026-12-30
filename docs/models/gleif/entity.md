# GLEIF Entity API: pricing, parameters and code examples

`gleif/entity` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fentity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve an exact 20-character LEI to source identity, registration, mapped identifiers and relationship links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fentity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fentity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/entity", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/entity', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/entity", {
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
	result, err := c.Run(ctx, "gleif/entity", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gleif/entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |

## Details

This API resolves a single 20-character Legal Entity Identifier (LEI) to its core registry record. It returns legal entity identity details, registration status, mapped external identifiers, and relationship navigation links. Unknown or invalid LEI inputs return an upstream not-found error rather than an empty result set.

### Use cases

- Verify the legal name, status, and jurisdiction of a counterparty using their LEI.
- Retrieve registered and headquarters addresses for corporate compliance and KYC checks.
- Cross-reference an LEI against external business registries and identifier systems such as OpenCorporates or S&P Global.
- Obtain navigation URLs to locate direct and ultimate parents or child entities via [gleif/direct-parent](direct-parent.md) or [gleif/direct-children](direct-children.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lei": "724500Y6DUVHQD6OXN27"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lei` | string | Yes | Pattern: ^[A-Z0-9]{20}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "golden_copy_published_at": "2026-12-28T00:00:00Z",
  "next_url": null,
  "observed_at_ms": 1798441624752,
  "pagination": null,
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
          "creationDate": "1994-10-02T23:00:00Z",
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
            "language": "nl",
            "mailRouting": null,
            "postalCode": "5504DR",
            "region": null
          },
          "jurisdiction": "NL",
          "legalAddress": {
            "addressLines": [
              "De Run 6501"
            ],
            "addressNumber": null,
            "addressNumberWithinBuilding": null,
            "city": "Veldhoven",
            "country": "NL",
            "language": "nl",
            "mailRouting": null,
            "postalCode": "5504DR",
            "region": null
          },
          "legalForm": {
            "id": "B5PM",
            "other": null
          },
          "legalName": {
            "language": "nl",
            "name": "ASML Holding N.V."
          },
          "otherAddresses": [],
          "otherNames": [],
          "registeredAs": "17085815",
          "registeredAt": {
            "id": "RA000463",
            "other": null
          },
          "status": "ACTIVE",
          "subCategory": null,
          "successorEntities": [],
          "successorEntity": {
            "lei": null,
            "name": null
          },
          "transliteratedOtherNames": []
        },
        "gem": null,
        "lei": "724500Y6DUVHQD6OXN27",
        "mic": null,
        "ocid": "nl/17085815",
        "openSupplyHub": null,
        "permid": "4295884869",
        "qcc": "QNL6E84KFX",
        "registration": {
          "corroborationLevel": "FULLY_CORROBORATED",
          "initialRegistrationDate": "2014-02-09T23:00:00Z",
          "lastUpdateDate": "2026-02-10T06:10:40Z",
          "managingLou": "724500A93Z8V1MJK5349",
          "nextRenewalDate": "2027-02-10T11:30:37Z",
          "otherValidationAuthorities": [],
          "status": "ISSUED",
          "validatedAs": "17085815",
          "validatedAt": {
            "id": "RA000463",
            "other": null
          }
        },
        "spglobal": [
          "388904"
        ]
      },
      "id": "724500Y6DUVHQD6OXN27",
      "relationships": {
        "direct-children": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-children",
            "relationship-records": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-child-relationships"
          }
        },
        "direct-parent": {
          "links": {
            "reporting-exception": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-parent-reporting-exception"
          }
        },
        "field-modifications": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/field-modifications"
          }
        },
        "isins": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/isins"
          }
        },
        "lei-issuer": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/lei-issuer"
          }
        },
        "managing-lou": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/managing-lou"
          }
        },
        "ultimate-children": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-children",
            "relationship-records": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-child-relationships"
          }
        },
        "ultimate-parent": {
          "links": {
            "reporting-exception": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-parent-reporting-exception"
          }
        }
      },
      "type": "lei-records"
    }
  ],
  "scope": "Global registered LEIs. Parent/child links describe reported accounting consolidation, not every ownership relationship. Reporting exceptions preserve their ...",
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `golden_copy_published_at` | ISO 8601 timestamp indicating when the underlying LEI golden copy data was published. |
| `records[].id` | The exact 20-character alphanumeric Legal Entity Identifier (LEI). |
| `records[].attributes.entity.legalName.name` | The official legal name of the entity as recorded in the registration authority. |
| `records[].attributes.entity.status` | The operational status of the legal entity, such as ACTIVE. |
| `records[].attributes.entity.legalAddress.country` | The two-letter ISO country code representing the legal address of the entity. |
| `records[].attributes.registration.status` | The status of the LEI registration record itself, such as ISSUED. |
| `records[].attributes.registration.nextRenewalDate` | ISO 8601 timestamp indicating when the LEI registration is due for renewal. |
| `records[].attributes.ocid` | The OpenCorporates identifier mapped to this legal entity, formatted with country code and registration number. |
| `records[].relationships.direct-parent.links.reporting-exception` | URL pointing to the reporting exception details if a direct parent is not reported. |

### Notes

- The `lei` parameter must be an exact 20-character string matching the regex `^[A-Z0-9]{20}$`.
- Unmatched LEIs result in an upstream not-found response instead of an empty record array.
- Parent and child relationship structures reflect accounting consolidation standards and can be traversed using endpoints such as [gleif/direct-parent](direct-parent.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/entity.json`](../../../catalog/models/gleif/entity.json) · Store page: https://www.sandbase.ai/model/gleif/entity
