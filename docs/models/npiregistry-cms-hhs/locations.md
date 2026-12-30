# NPI Registry Locations API: pricing, parameters and code examples

`npiregistry-cms-hhs/locations` · data API · NPI Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npi-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npiregistry-cms-hhs%2Flocations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Practice locations for one 10-digit NPI: the primary practice location plus every secondary practice location NPPES lists, with phone/fax, and the mailing address separately.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Flocations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Flocations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npiregistry-cms-hhs/locations", "npi": "1902858152"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npiregistry-cms-hhs/locations', {'npi': '1902858152'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npiregistry-cms-hhs/locations", {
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
	result, err := c.Run(ctx, "npiregistry-cms-hhs/locations", sandbase.Params{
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

Same call via the path form: `POST /v1/api/npiregistry-cms-hhs/locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `npi` | string | yes | 10-digit National Provider Identifier (string or integer). Must pass the NPI Luhn check digit.  |

## Details

This API retrieves all practice locations and mailing details associated with a specific 10-digit National Provider Identifier (NPI). It returns the primary practice location, all listed secondary practice sites, associated phone or fax numbers, and primary taxonomy data. Requests require a single 10-digit NPI that passes the Luhn check algorithm.

### Use cases

- Mapping all physical clinic and hospital branch locations operated by a healthcare organization.
- Verifying a provider's primary office address and direct telephone contact against registry records.
- Separating a medical practice's physical operating sites from its administrative billing or mailing address.
- Cross-referencing secondary practice facilities where a licensed practitioner may provide care.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npiregistry-cms-hhs/locations" \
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
  "count": 2,
  "entity_type": "organization",
  "locations": [
    {
      "address_1": "6780 MAYFIELD RD",
      "address_2": null,
      "city": "MAYFIELD HTS",
      "country_code": "US",
      "country_name": "United States",
      "fax": null,
      "kind": "primary_practice",
      "postal_code": "441242203",
      "purpose": "LOCATION",
      "state": "OH",
      "telephone": "440-312-4500",
      "type": "DOM"
    }
  ],
  "mailing_address": {
    "address_1": "6801 BRECKSVILLE RD",
    "address_2": "STE 20 ATTN: DPC RK2-7",
    "city": "INDEPENDENCE",
    "country_code": "US",
    "country_name": "United States",
    "fax": null,
    "postal_code": "441315032",
    "purpose": "MAILING",
    "state": "OH",
    "telephone": null,
    "type": "DOM"
  },
  "name": "CLEVELAND CLINIC HEALTH SYSTEM - EAST REGION",
  "npi": "1902858152",
  "observed_at_ms": 1798476200010,
  "primary_taxonomy": {
    "code": "282N00000X",
    "description": "General Acute Care Hospital",
    "license": "1019",
    "primary": true,
    "state": "OH",
    "taxonomy_group": null
  },
  "source_url": "https://npiregistry.cms.hhs.gov/api/?version=2.1&number=1902858152",
  "status": "active",
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `npi` | The 10-digit National Provider Identifier matching the request. |
| `name` | The registered legal name of the individual provider or healthcare organization. |
| `entity_type` | The entity classification of the NPI record, such as organization or individual. |
| `count` | The total number of practice locations listed in the locations array. |
| `locations[].kind` | The role of the practice site, designated as primary_practice or secondary_practice. |
| `locations[].telephone` | The office contact telephone number for the specific practice location. |
| `locations[].postal_code` | The standard ZIP code or extended 9-digit ZIP code of the practice site. |
| `mailing_address.purpose` | The designated address use tag, set to MAILING for official correspondence. |
| `primary_taxonomy.code` | The 10-character healthcare provider taxonomy code identifying the primary specialty. |
| `status` | The registration status of the provider record, such as active. |

### Notes

- The required npi parameter must be a 10-digit string or integer that passes the standard NPI Luhn check digit validation.
- The mailing_address object is reported independently from physical care sites listed in the locations array.
- For general provider profile details or wider search lookups, see [npiregistry-cms-hhs/provider](provider.md) and [npiregistry-cms-hhs/search](search.md).
- Data comes from NPI Registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npiregistry-cms-hhs/locations.json`](../../../catalog/models/npiregistry-cms-hhs/locations.json) · Store page: https://www.sandbase.ai/model/npiregistry-cms-hhs/locations
