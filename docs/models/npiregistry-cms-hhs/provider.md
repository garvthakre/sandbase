# NPI Registry Provider API: pricing, parameters and code examples

`npiregistry-cms-hhs/provider` · data API · NPI Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npi-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npiregistry-cms-hhs%2Fprovider#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full NPPES record for one 10-digit NPI: entity type, name, credential, status, enumeration and change dates, all taxonomies (specialties) with the primary flagged, mailing and practice addresses, secondary practice…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Fprovider#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Fprovider#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npiregistry-cms-hhs/provider", "npi": "1902858152"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npiregistry-cms-hhs/provider', {'npi': '1902858152'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npiregistry-cms-hhs/provider", {
  "npi": "1902858152"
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
	result, err := c.Run(ctx, "npiregistry-cms-hhs/provider", sandbase.Params{
		"npi": "1902858152",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/npiregistry-cms-hhs/provider` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `npi` | string | yes | 10-digit National Provider Identifier (string or integer). Must pass the NPI Luhn check digit.  |

## Details

This API returns the full National Plan and Provider Enumeration System (NPPES) registry record for a single healthcare provider. It requires a 10-digit National Provider Identifier (NPI) passed as a string or integer. Returned data includes entity classification, legal and DBA names, practice and mailing addresses, authorized officials, and healthcare taxonomy codes.

### Use cases

- Verify provider active status and primary healthcare specialty before credentialing or onboarding.
- Retrieve verified practice and mailing addresses for insurance claims and medical billing systems.
- Match healthcare facility doing-business-as (DBA) names against registered legal organization names.
- Extract authorized official contact information and executive titles for compliance audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npiregistry-cms-hhs/provider" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"npi": "1902858152"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `npi` | string | Yes | 10-digit National Provider Identifier (string or integer). Must pass the NPI Luhn check digit. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "npi": "1902858152",
  "observed_at_ms": 1798476200156,
  "provider": {
    "addresses": [
      {
        "address_1": "6780 MAYFIELD RD",
        "address_2": null,
        "city": "MAYFIELD HTS",
        "country_code": "US",
        "country_name": "United States",
        "fax": null,
        "postal_code": "441242203",
        "purpose": "LOCATION",
        "state": "OH",
        "telephone": "440-312-4500",
        "type": "DOM"
      }
    ],
    "authorized_official": {
      "credential": null,
      "first_name": "DENNIS",
      "last_name": "LARAWAY",
      "middle_name": null,
      "name_prefix": null,
      "name_suffix": null,
      "telephone": "2164451343",
      "title": "Executive VP Chief Finance Officer"
    },
    "certification_date": "2025-07-31",
    "created_at_ms": 1147830892000,
    "credential": null,
    "deactivation_date": null,
    "deactivation_reason_code": null,
    "endpoints": [],
    "entity_type": "organization",
    "enumeration_date": "2006-05-16",
    "enumeration_type": "NPI-2",
    "first_name": null,
    "identifiers": [],
    "last_name": null,
    "last_updated": "2025-07-31",
    "last_updated_at_ms": 1753976614000,
    "middle_name": null,
    "name": "CLEVELAND CLINIC HEALTH SYSTEM - EAST REGION",
    "name_prefix": null,
    "name_suffix": null,
    "npi": "1902858152",
    "organization_name": "CLEVELAND CLINIC HEALTH SYSTEM - EAST REGION",
    "organizational_subpart": false,
    "other_names": [
      {
        "code": "3",
        "credential": null,
        "first_name": null,
        "last_name": null,
        "middle_name": null,
        "organization_name": "HILLCREST HOSPITAL",
        "prefix": null,
        "suffix": null,
        "type": "Doing Business As"
      }
    ],
    "parent_organization_ein": null,
    "parent_organization_legal_business_name": null,
    "practice_locations": [
      {
        "address_1": "8300 NORTON PKWY",
        "address_2": null,
        "city": "MENTOR",
        "country_code": "US",
        "country_name": "United States",
        "fax": null,
        "postal_code": "440606601",
        "purpose": "LOCATION",
        "state": "OH",
        "telephone": "440-312-4500",
        "type": "DOM"
      }
    ],
    "primary_taxonomy": {
      "code": "282N00000X",
      "description": "General Acute Care Hospital",
      "license": "1019",
      "primary": true,
      "state": "OH",
      "taxonomy_group": null
    },
    "reactivation_date": null,
    "sex": null,
    "sole_proprietor": null,
    "source_status": "A",
    "source_url": "https://npiregistry.cms.hhs.gov/provider-view/1902858152",
    "status": "active",
    "taxonomies": [
      {
        "code": "282N00000X",
        "description": "General Acute Care Hospital",
        "license": "1019",
        "primary": true,
        "state": "OH",
        "taxonomy_group": null
      }
    ]
  },
  "source_url": "https://npiregistry.cms.hhs.gov/api/?version=2.1&number=1902858152",
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `provider.npi` | The 10-digit National Provider Identifier assigned to the provider. |
| `provider.entity_type` | The entity classification, such as "organization" for Type 2 NPIs or individual for Type 1 NPIs. |
| `provider.name` | The full legal business name of the organization or personal name of the individual provider. |
| `provider.status` | The current operational status of the NPI record, such as "active". |
| `provider.addresses[].purpose` | The administrative purpose of the address, typically "LOCATION" for physical sites or "MAILING". |
| `provider.practice_locations[].city` | The city name for an additional or secondary practice site. |
| `provider.primary_taxonomy.code` | The 10-character alphanumeric healthcare provider taxonomy code indicating the primary specialty. |
| `provider.authorized_official.title` | The executive position or professional title of the organization's designated official. |
| `provider.other_names[].organization_name` | An alternate or Doing Business As (DBA) name used by the organization. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the registry record was captured. |

### Notes

- The input `npi` must be exactly 10 digits and satisfy the standard NPI Luhn check-digit algorithm; unknown NPIs return a not found error.
- Dates such as `enumeration_date` and `last_updated` follow the `YYYY-MM-DD` format, while `created_at_ms` and `observed_at_ms` are integer millisecond Unix timestamps.
- If you do not have an NPI, use [npiregistry-cms-hhs/search](search.md) to look up providers by name, location, or taxonomy.
- Data comes from NPI Registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npiregistry-cms-hhs/provider.json`](../../../catalog/models/npiregistry-cms-hhs/provider.json) · Store page: https://www.sandbase.ai/model/npiregistry-cms-hhs/provider
