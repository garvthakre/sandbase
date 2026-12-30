# GLEIF Records Get API: pricing, parameters and code examples

`gleif/records-get` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

One LEI from api.gleif.org mapped onto Golden Copy CDF field names (LEI, Entity.LegalName, Entity.LegalJurisdiction, Entity.LegalForm.EntityLegalFormCode, Entity.EntityStatus, Registration.RegistrationStatus,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/records-get", "lei": "724500Y6DUVHQD6OXN27"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/records-get', {'lei': '724500Y6DUVHQD6OXN27'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/records-get", {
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
	result, err := c.Run(ctx, "gleif/records-get", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gleif/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string | yes | Pattern: ^[A-Z0-9]{20}$.  |

## Details

Returns a single Legal Entity Identifier (LEI) record mapped to Golden Copy Common Data Format (CDF) field names, alongside Level 2 parent relationship records or reporting exceptions. The request requires a single 20-character LEI string.

### Use cases

- Verify the legal name, status, and jurisdiction of an entity during counterparty onboarding.
- Check whether an entity reports a direct or ultimate parent or claims an accounting reporting exception.
- Retrieve standardized registered legal and headquarters addresses for compliance records.
- Inspect LEI renewal dates and registration statuses to ensure entity records remain active and valid.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/records-get" \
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
  "observed_at_ms": 1798441627559,
  "publication_id": "20261228-0000",
  "published_at": "2026-12-28T00:00:00Z",
  "record": {
    "ConformityFlag": "CONFORMING",
    "Entity.AssociatedEntity.AssociatedLEI": null,
    "Entity.EntityCategory": "GENERAL",
    "Entity.EntityCreationDate": "1994-10-02T23:00:00Z",
    "Entity.EntityExpirationDate": null,
    "Entity.EntityExpirationReason": null,
    "Entity.EntityStatus": "ACTIVE",
    "Entity.EntitySubCategory": null,
    "Entity.HeadquartersAddress": {
      "address_lines": [
        "De Run 6501"
      ],
      "address_number": null,
      "address_number_within_building": null,
      "city": "Veldhoven",
      "country": "NL",
      "language": "nl",
      "mail_routing": null,
      "postal_code": "5504DR",
      "region": null
    },
    "Entity.LegalAddress": {
      "address_lines": [
        "De Run 6501"
      ],
      "address_number": null,
      "address_number_within_building": null,
      "city": "Veldhoven",
      "country": "NL",
      "language": "nl",
      "mail_routing": null,
      "postal_code": "5504DR",
      "region": null
    },
    "Entity.LegalEntityEvents": [],
    "Entity.LegalForm.EntityLegalFormCode": "B5PM",
    "Entity.LegalForm.OtherLegalForm": null,
    "Entity.LegalJurisdiction": "NL",
    "Entity.LegalName": "ASML Holding N.V.",
    "Entity.LegalName.xmllang": "nl",
    "Entity.OtherEntityNames": [],
    "Entity.RegistrationAuthority.OtherRegistrationAuthorityID": null,
    "Entity.RegistrationAuthority.RegistrationAuthorityEntityID": "17085815",
    "Entity.RegistrationAuthority.RegistrationAuthorityID": "RA000463",
    "Entity.SuccessorEntities": [],
    "Entity.SuccessorEntity.1.SuccessorLEI": null,
    "Entity.TransliteratedOtherEntityNames": [],
    "LEI": "724500Y6DUVHQD6OXN27",
    "Registration.InitialRegistrationDate": "2014-02-09T23:00:00Z",
    "Registration.LastUpdateDate": "2026-02-10T06:10:40Z",
    "Registration.ManagingLOU": "724500A93Z8V1MJK5349",
    "Registration.NextRenewalDate": "2027-02-10T11:30:37Z",
    "Registration.RegistrationStatus": "ISSUED",
    "Registration.ValidationAuthority.ValidationAuthorityEntityID": "17085815",
    "Registration.ValidationAuthority.ValidationAuthorityID": "RA000463",
    "Registration.ValidationSources": "FULLY_CORROBORATED",
    "bic": null,
    "deleted_at": null,
    "level": 1,
    "mic": null,
    "publication_id": "20261228-0000",
    "published_at": "2026-12-28T00:00:00Z",
    "retrieved_at": "2026-12-28T07:07:06Z",
    "source_record_id": "724500Y6DUVHQD6OXN27"
  },
  "relationships": {
    "direct_parent": {
      "exception": {
        "ExceptionCategory": "DIRECT_ACCOUNTING_CONSOLIDATION_PARENT",
        "ExceptionReason": "NO_KNOWN_PERSON",
        "ExceptionReference": null,
        "LEI": "724500Y6DUVHQD6OXN27",
        "publication_id": "20261228-0000",
        "retrieved_at": "2026-12-28T07:07:06Z",
        "source_record_id": "724500Y6DUVHQD6OXN27|DIRECT_ACCOUNTING_CONSOLIDATION_PARENT",
        "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/direct-parent-reporting-exception"
      },
      "kind": "reporting_exception",
      "record": null
    },
    "ultimate_parent": {
      "exception": {
        "ExceptionCategory": "ULTIMATE_ACCOUNTING_CONSOLIDATION_PARENT",
        "ExceptionReason": "NO_KNOWN_PERSON",
        "ExceptionReference": null,
        "LEI": "724500Y6DUVHQD6OXN27",
        "publication_id": "20261228-0000",
        "retrieved_at": "2026-12-28T07:07:06Z",
        "source_record_id": "724500Y6DUVHQD6OXN27|ULTIMATE_ACCOUNTING_CONSOLIDATION_PARENT",
        "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27/ultimate-parent-reporting-exception"
      },
      "kind": "reporting_exception",
      "record": null
    }
  },
  "retrieved_at": "2026-12-28T07:07:06Z",
  "source_url": "https://api.gleif.org/api/v1/lei-records/724500Y6DUVHQD6OXN27"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The publication identifier and date code for the Golden Copy dataset release. |
| `record.LEI` | The 20-character ISO 17442 Legal Entity Identifier string. |
| `relationships.direct_parent.kind` | Classification of the parent relationship data, either record or reporting_exception. |
| `relationships.direct_parent.exception.ExceptionReason` | The legal or structural justification given when no parent entity is reported, such as NO_KNOWN_PERSON. |

### Notes

- The `lei` input must be exactly 20 uppercase alphanumeric characters matching `^[A-Z0-9]{20}$`.
- Requests for unknown or unassigned LEIs return a `not_found` error.
- If an entity does not report a direct or ultimate parent, the `relationships` objects populate `exception` fields and set `record` to null.
- For targeted traversal of parent entities, refer to [gleif/direct-parent](direct-parent.md) and [gleif/ultimate-parent](ultimate-parent.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/records-get.json`](../../../catalog/models/gleif/records-get.json) · Store page: https://www.sandbase.ai/model/gleif/records-get
