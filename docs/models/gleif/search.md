# GLEIF Entity Search API: pricing, parameters and code examples

`gleif/search` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search global registered entities by name: current legal name, previous legal and other names, and ASCII-transliterated names, with optional legal-address country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/search", "name": "ASML Holding N.V."}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/search', {'name': 'ASML Holding N.V.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/search", {
  "name": "ASML Holding N.V."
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
	result, err := c.Run(ctx, "gleif/search", sandbase.Params{
		"name": "ASML Holding N.V.",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Name.  |
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `country` | string |  | Pattern: ^[A-Z]{2}$.  |

## Details

This API searches global legal entities across current, previous, other, and ASCII-transliterated names. It requires an entity name string and optionally accepts a two-letter country code and pagination controls. Responses include candidate Legal Entity Identifier (LEI) records with detailed address, registration, and relationship metadata.

### Use cases

- Resolving company names to standardized LEIs during customer onboarding.
- Locating candidate legal entities registered within a specific two-letter country code.
- Checking historical or alternative entity names against official global registries.
- Discovering associated relationship endpoints such as direct and ultimate parents for a matched firm.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "ASML Holding N.V."}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Pattern: ^[A-Z]{2}$. |
| `limit` | number | No | Limit. |
| `name` | string | Yes | Name. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "golden_copy_published_at": "2026-12-28T00:00:00Z",
  "next_url": null,
  "observed_at_ms": 1798441629359,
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
  "source_url": "https://api.gleif.org/api/v1/lei-records?filter%5Bentity.names%5D=ASML+Holding+N.V.&page%5Bnumber%5D=1&page%5Bsize%5D=20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pagination.total` | Total count of matching LEI records found across all pages. |
| `records[].id` | The 20-character alphanumeric Legal Entity Identifier (LEI) string. |
| `records[].attributes.entity.legalName.name` | The official registered legal name of the entity. |
| `records[].attributes.entity.status` | Operational lifecycle status of the entity, such as ACTIVE. |
| `records[].attributes.entity.legalAddress.country` | Two-letter ISO country code for the entity's registered legal address. |
| `records[].attributes.entity.legalAddress.city` | City name where the entity's legal address is registered. |
| `records[].attributes.registration.status` | Status of the LEI registration itself, such as ISSUED. |
| `records[].attributes.registration.initialRegistrationDate` | ISO 8601 timestamp representing when the LEI was first registered. |
| `records[].relationships.direct-parent.links.reporting-exception` | URL pointing to the reporting exception details for the entity's direct accounting parent. |

### Notes

- Commas in the name query parameter are folded into spaces because the underlying index treats commas as logical OR operators.
- Name matches return candidate entities rather than verified identity equivalence.
- The country filter requires a two-letter uppercase ISO country code matching ^[A-Z]{2}$.
- Once an LEI is identified, query [gleif/entity](entity.md) or [gleif/direct-parent](direct-parent.md) to inspect individual profiles or consolidation structures.
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/search.json`](../../../catalog/models/gleif/search.json) · Store page: https://www.sandbase.ai/model/gleif/search
