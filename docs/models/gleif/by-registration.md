# GLEIF By Registration API: pricing, parameters and code examples

`gleif/by-registration` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fby-registration#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use when you hold a company's local register number instead of its name, for example 17085815 (KvK) or 06159250015 (codice fiscale).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fby-registration#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fby-registration#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/by-registration", "registered_as": "17085815"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/by-registration', {'registered_as': '17085815'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/by-registration", {
  "registered_as": "17085815"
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
	result, err := c.Run(ctx, "gleif/by-registration", sandbase.Params{
		"registered_as": "17085815",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/by-registration` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `country` | string |  | Uppercase ISO 3166-1 alpha-2 legal-address country, for example NL or IT. Pattern: ^[A-Z]{2}$.  |
| `registered_as` | string | yes | The entity's number in its national business register as GLEIF records it (attributes.entity.registeredAs), for example 17085815 (KvK) or 06159250015 (codice fiscale). Keep the letter prefixes and inner spaces the…  |
| `registration_authority` | string |  | GLEIF Registration Authority code (attributes.entity.registeredAt.id), for example RA000463 for the Netherlands Chamber of Commerce (KvK) or RA000407 for the Italian Registro delle Imprese. Pattern: ^RA[0-9]{6}$.  |

## Details

This API retrieves GLEIF Legal Entity Identifier (LEI) records using an entity's local business register number, such as a Dutch KvK number, Italian codice fiscale, or UK Companies House number. It requires the registration number and accepts optional filters for legal address country and registration authority code to resolve numbers shared across different jurisdictions. Responses include the entity's legal name, addresses, entity status, LEI identifier, and corporate relationship links.

### Use cases

- Find an entity's LEI and legal status using its local company register number during customer onboarding.
- Disambiguate identical company register numbers across different jurisdictions by supplying the country or registration authority code.
- Map national registry identifiers to other financial identifiers such as OpenCorporates ID (ocid) or PermID.
- Confirm whether a domestically registered company holds an active LEI for regulatory reporting compliance.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/by-registration" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "NL", "registered_as": "17085815"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Uppercase ISO 3166-1 alpha-2 legal-address country, for example NL or IT. Pattern: ^[A-Z]{2}$. |
| `limit` | number | No | Limit. |
| `page` | number | No | Page. |
| `registered_as` | string | Yes | The entity's number in its national business register as GLEIF records it (attributes.entity.registeredAs), for example 17085815 (KvK) or 06159250015 (codice fiscale). Keep the letter prefixes and inner spaces the register uses; surrounding whitespace is trimmed. Pattern: ^[^,]+$. |
| `registration_authority` | string | No | GLEIF Registration Authority code (attributes.entity.registeredAt.id), for example RA000463 for the Netherlands Chamber of Commerce (KvK) or RA000407 for the Italian Registro delle Imprese. Pattern: ^RA[0-9]{6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "golden_copy_published_at": "2026-12-28T00:00:00Z",
  "next_url": null,
  "observed_at_ms": 1798442889266,
  "pagination": {
    "currentPage": 1,
    "from": 1,
    "lastPage": 1,
    "perPage": 20,
    "to": 1,
    "total": 1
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
  "source_url": "https://api.gleif.org/api/v1/lei-records?filter%5Bentity.registeredAs%5D=17085815&filter%5Bentity.legalAddress.country%5D=NL&page%5Bnumber%5D=1&page%5Bsize%5..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].attributes.lei` | The 20-character alphanumeric Legal Entity Identifier assigned to the company. |
| `records[].attributes.entity.legalName.name` | The official legal name of the entity as recorded in the business registry. |
| `records[].attributes.entity.registeredAs` | The national business registry number recorded by GLEIF for the entity. |
| `records[].attributes.entity.registeredAt.id` | The GLEIF Registration Authority code identifying the specific register, formatted as 'RA' followed by six digits. |
| `records[].attributes.entity.status` | Operational status of the legal entity, such as ACTIVE or INACTIVE. |
| `records[].attributes.entity.legalAddress.country` | The ISO 3166-1 alpha-2 two-letter country code of the entity's legal address. |
| `records[].attributes.registration.status` | Status of the LEI record registration, such as ISSUED, LAPSED, or RETIRED. |
| `records[].attributes.ocid` | The OpenCorporates company identifier prefixed with the jurisdiction code. |
| `pagination.total` | The total count of LEI records matching the search criteria. |

### Notes

- Matches on registered_as are exact and case-insensitive, requiring original prefixes and internal spacing (such as Scottish 'SC' prefixes or German 'HRB' spaces) without extra characters like VAT country codes.
- Only entities with an assigned LEI are searchable; a missing record indicates the entity lacks an LEI, not necessarily that it does not exist in its national registry.
- To look up an entity when you have only a company name, use [gleif/search](search.md), or use [gleif/entity](entity.md) if the LEI is already known.
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/by-registration.json`](../../../catalog/models/gleif/by-registration.json) · Store page: https://www.sandbase.ai/model/gleif/by-registration
