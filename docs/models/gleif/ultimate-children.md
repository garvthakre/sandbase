# GLEIF Ultimate Children API: pricing, parameters and code examples

`gleif/ultimate-children` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fultimate-children#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Page through reported ultimate accounting-consolidated children for an LEI.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fultimate-children#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fultimate-children#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/ultimate-children", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/ultimate-children', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/ultimate-children", {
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
	result, err := c.Run(ctx, "gleif/ultimate-children", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gleif/ultimate-children` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |

## Details

This API retrieves reported accounting-consolidated ultimate child entities for a specified Legal Entity Identifier (LEI). It accepts a 20-character alphanumeric LEI along with optional pagination parameters. The response contains full entity records, including registered legal names, addresses, and registration statuses for each child.

### Use cases

- Mapping the full subsidiary hierarchy consolidated under a global ultimate parent entity.
- Screening an entire corporate family tree for anti-money laundering and sanctions compliance.
- Aggregating credit exposure across all reporting subsidiaries under a parent group.
- Verifying legal structures and jurisdiction distributions across consolidated corporate children.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/ultimate-children" \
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
  "observed_at_ms": 1798441632542,
  "pagination": {
    "currentPage": 1,
    "from": 1,
    "lastPage": 1,
    "perPage": 20,
    "to": 14,
    "total": 14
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
          "creationDate": "2021-09-08T00:00:00Z",
          "eventGroups": [],
          "expiration": {
            "date": null,
            "reason": null
          },
          "headquartersAddress": {
            "addressLines": [
              "No.1, 11F"
            ],
            "addressNumber": null,
            "addressNumberWithinBuilding": null,
            "city": "Hsinchu City",
            "country": "TW",
            "language": "en",
            "mailRouting": null,
            "postalCode": "300",
            "region": "TW-HSQ"
          },
          "jurisdiction": "TW",
          "legalAddress": {
            "addressLines": [
              "No.9, Dali 1st Rd."
            ],
            "addressNumber": null,
            "addressNumberWithinBuilding": null,
            "city": "Tainan City",
            "country": "TW",
            "language": "en",
            "mailRouting": null,
            "postalCode": "741",
            "region": "TW-TNN"
          },
          "legalForm": {
            "id": "Y45C",
            "other": null
          },
          "legalName": {
            "language": "zh",
            "name": "台灣艾司摩爾股份有限公司台南分公司"
          },
          "otherAddresses": [],
          "otherNames": [],
          "registeredAs": "82969793",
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
              "name": "ASML Taiwan Ltd., Tainan Branch",
              "type": "PREFERRED_ASCII_TRANSLITERATED_LEGAL_NAME"
            }
          ]
        },
        "gem": null,
        "lei": "254900R6LO6R1KUQG734",
        "mic": null,
        "ocid": null,
        "openSupplyHub": null,
        "permid": "5097029983",
        "qcc": "QTW0C29U81",
        "registration": {
          "corroborationLevel": "FULLY_CORROBORATED",
          "initialRegistrationDate": "2025-11-18T15:36:33Z",
          "lastUpdateDate": "2026-10-23T18:17:18Z",
          "managingLou": "5493001KJTIIGC8Y1R12",
          "nextRenewalDate": "2027-11-18T15:36:33Z",
          "otherValidationAuthorities": [],
          "status": "ISSUED",
          "validatedAs": "82969793",
          "validatedAt": {
            "id": "RA000551",
            "other": null
          }
        },
        "spglobal": [
          "1970964550"
        ]
      },
      "id": "254900R6LO6R1KUQG734",
      "relationships": {
        "direct-parent": {
          "links": {
            "lei-record": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/direct-parent",
            "relationship-record": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/direct-parent-relationship"
          }
        },
        "field-modifications": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/field-modifications"
          }
        },
        "lei-issuer": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/lei-issuer"
          }
        },
        "managing-lou": {
          "links": {
            "related": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/managing-lou"
          }
        },
        "ultimate-parent": {
          "links": {
            "lei-record": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/ultimate-parent",
            "relationship-record": "https://api.gleif.org/api/v1/lei-records/254900R6LO6R1KUQG734/ultimate-parent-relationship"
          }
        }
      },
      "type": "lei-records"
    }
  ],
  "scope": "Global registered LEIs. Parent/child links describe reported accounting consolidation, not every ownership relationship. Reporting exceptions preserve their ...",
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-children?page%5Bnumber%5D=1&page%5Bsize%5D=20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `golden_copy_published_at` | ISO 8601 timestamp indicating when the underlying LEI data snapshot was published. |
| `pagination.total` | Total count of ultimate child records matching the query. |
| `pagination.currentPage` | The current page number returned in the response. |
| `records[].id` | The 20-character LEI string uniquely identifying the child entity. |
| `records[].attributes.entity.legalName.name` | The official legal name of the child entity. |
| `records[].attributes.entity.jurisdiction` | The two-letter ISO country or regional jurisdiction code of the entity. |
| `records[].attributes.entity.status` | Operational lifecycle status of the entity, such as ACTIVE. |
| `records[].attributes.registration.status` | The validation and lifecycle status of the LEI registration, such as ISSUED. |

### Notes

- The lei parameter must be an exact 20-character uppercase alphanumeric string.
- Pagination is controlled using the limit and page parameters, with progress tracked via pagination.currentPage and pagination.lastPage.
- Only explicit accounting-consolidated relationships are included; to view immediate subsidiaries instead, use [gleif/direct-children](direct-children.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/ultimate-children.json`](../../../catalog/models/gleif/ultimate-children.json) · Store page: https://www.sandbase.ai/model/gleif/ultimate-children
