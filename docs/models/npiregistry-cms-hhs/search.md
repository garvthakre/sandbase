# NPI Registry Provider Search API: pricing, parameters and code examples

`npiregistry-cms-hhs/search` · data API · NPI Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/npi-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=npiregistry-cms-hhs%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the CMS NPPES NPI Registry for healthcare providers (individuals or organizations) by name, organization, taxonomy/specialty, city, state, postal code or country.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=npiregistry-cms-hhs%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "npiregistry-cms-hhs/search", "city": "New York", "limit": 10, "state": "NY", "taxonomy_description": "Dermatology"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('npiregistry-cms-hhs/search', {'city': 'New York', 'limit': 10, 'state': 'NY', 'taxonomy_description': 'Dermatology'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("npiregistry-cms-hhs/search", {
  "city": "New York",
  "limit": 10,
  "state": "NY",
  "taxonomy_description": "Dermatology"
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
	result, err := c.Run(ctx, "npiregistry-cms-hhs/search", sandbase.Params{
		"city": "New York",
		"limit": 10,
		"state": "NY",
		"taxonomy_description": "Dermatology",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/npiregistry-cms-hhs/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | City of the mailing or practice address. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters.  |
| `skip` | number |  | Records to skip; pass next_skip from the previous page. NPPES allows at most 1200.  |
| `limit` | number |  | Records per page.  |
| `state` | string |  | Two-letter US state/territory code. Needs another criterion. Pattern: ^[A-Za-z]{2}$.  |
| `last_name` | string |  | Individual provider last name (NPI-1 only). Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters.  |
| `first_name` | string |  | Individual provider first name (NPI-1 only). Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters.  |
| `postal_code` | string |  | 5- or 9-digit ZIP, or a prefix followed by `*` (e.g. 941*).  |
| `country_code` | string |  | Two-letter country code; US is the default in NPPES. Pattern: ^[A-Za-z]{2}$.  |
| `address_purpose` | string |  | Which address the city/state/postal_code filters apply to. Default: any.  |
| `enumeration_type` | string |  | individual (NPI-1) or organization (NPI-2). Omit for both.  |
| `organization_name` | string |  | Organization legal name or other name (NPI-2 only); also matches Doing Business As names. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*`…  |
| `taxonomy_description` | string |  | Specialty / taxonomy description such as Cardiology, Dermatology, Family Medicine, Hospice Care, Community Based, or a taxonomy code like 208800000X. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien,…  |
| `use_first_name_alias` | boolean |  | Also match common first-name aliases (Bob for Robert). Requires first_name. NPPES default is true.  |

## Details

This API queries the CMS NPPES NPI Registry for individual healthcare providers and healthcare organizations. It returns paginated provider profiles containing NPIs, primary and secondary taxonomies, practice and mailing addresses, and authorized official information. Requests require at least one core search field: first name, last name, organization name, taxonomy description, or postal code.

### Use cases

- Verify active NPI numbers and state license details for medical credentialing workflows.
- Find medical practices and individual specialists operating within a specific city or ZIP code.
- Look up healthcare organization records by legal business name or doing-business-as (DBA) name.
- Locate contact details and physical practice locations for physician outreach directories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/npiregistry-cms-hhs/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "New York", "limit": 10, "state": "NY", "taxonomy_description": "Dermatology"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_purpose` | string | No | Which address the city/state/postal_code filters apply to. Default: any. |
| `city` | string | No | City of the mailing or practice address. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters. |
| `country_code` | string | No | Two-letter country code; US is the default in NPPES. Pattern: ^[A-Za-z]{2}$. |
| `enumeration_type` | string | No | individual (NPI-1) or organization (NPI-2). Omit for both. |
| `first_name` | string | No | Individual provider first name (NPI-1 only). Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters. |
| `last_name` | string | No | Individual provider last name (NPI-1 only). Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters. |
| `limit` | number | No | Records per page. |
| `organization_name` | string | No | Organization legal name or other name (NPI-2 only); also matches Doing Business As names. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters. |
| `postal_code` | string | No | 5- or 9-digit ZIP, or a prefix followed by `*` (e.g. 941*). |
| `skip` | number | No | Records to skip; pass next_skip from the previous page. NPPES allows at most 1200. |
| `state` | string | No | Two-letter US state/territory code. Needs another criterion. Pattern: ^[A-Za-z]{2}$. |
| `taxonomy_description` | string | No | Specialty / taxonomy description such as Cardiology, Dermatology, Family Medicine, Hospice Care, Community Based, or a taxonomy code like 208800000X. Up to 100 ASCII characters (NPPES rejects accented letters; O'Brien, Smith-Jones and St. John are fine); one trailing `*` wildcard is allowed after at least two characters. |
| `use_first_name_alias` | boolean | No | Also match common first-name aliases (Bob for Robert). Requires first_name. NPPES default is true. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "has_more": true,
  "limit": 10,
  "next_skip": 10,
  "observed_at_ms": 1798478760796,
  "query": {
    "city": "New York",
    "limit": 10,
    "skip": 0,
    "state": "NY",
    "taxonomy_description": "Dermatology"
  },
  "results": [
    {
      "addresses": [
        {
          "address_1": "203 E 72ND ST APT 8B",
          "address_2": null,
          "city": "NEW YORK",
          "country_code": "US",
          "country_name": "United States",
          "fax": "938-201-7899",
          "postal_code": "100214562",
          "purpose": "MAILING",
          "state": "NY",
          "telephone": "212-644-4440",
          "type": "DOM"
        }
      ],
      "authorized_official": {
        "credential": "MD",
        "first_name": "ROBIN",
        "last_name": "RUBELL",
        "middle_name": "MICHELLE",
        "name_prefix": "Dr.",
        "name_suffix": null,
        "telephone": "9172090108",
        "title": "Owner"
      },
      "certification_date": "2026-12-16",
      "created_at_ms": 1233328174000,
      "credential": null,
      "deactivation_date": null,
      "deactivation_reason_code": null,
      "endpoints": [],
      "entity_type": "organization",
      "enumeration_date": "2009-01-30",
      "enumeration_type": "NPI-2",
      "first_name": null,
      "identifiers": [],
      "last_name": null,
      "last_updated": "2026-12-16",
      "last_updated_at_ms": 1797473661000,
      "middle_name": null,
      "name": "21ST CENTURY DERMATOLOGY, P.L.L.C.",
      "name_prefix": null,
      "name_suffix": null,
      "npi": "1558509448",
      "organization_name": "21ST CENTURY DERMATOLOGY, P.L.L.C.",
      "organizational_subpart": false,
      "other_names": [],
      "parent_organization_ein": null,
      "parent_organization_legal_business_name": null,
      "practice_locations": [],
      "primary_taxonomy": {
        "code": "207N00000X",
        "description": "Dermatology",
        "license": "231240",
        "primary": true,
        "state": "NY",
        "taxonomy_group": "193400000X - Single Specialty Group"
      },
      "reactivation_date": null,
      "sex": null,
      "sole_proprietor": null,
      "source_status": "A",
      "source_url": "https://npiregistry.cms.hhs.gov/provider-view/1558509448",
      "status": "active",
      "taxonomies": [
        {
          "code": "207N00000X",
          "description": "Dermatology",
          "license": "231240",
          "primary": true,
          "state": "NY",
          "taxonomy_group": "193400000X - Single Specialty Group"
        }
      ]
    }
  ],
  "skip": 0,
  "source_url": "https://npiregistry.cms.hhs.gov/api/?version=2.1&taxonomy_description=Dermatology&city=New+York&state=NY&limit=10&skip=0",
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of provider records returned in the current response page. |
| `has_more` | Boolean indicating whether additional records match the query beyond the current page. |
| `next_skip` | The offset integer to pass into the skip parameter to retrieve the next page of results. |
| `results[].npi` | The standard 10-digit National Provider Identifier assigned to the provider or organization. |
| `results[].enumeration_type` | The entity classification, returning NPI-1 for individual providers or NPI-2 for organizations. |
| `results[].status` | The active status of the NPI record, such as active. |
| `results[].addresses[].purpose` | The role of the address record, designated as MAILING or LOCATION. |
| `results[].authorized_official.title` | The corporate or professional title of the designated authorized official for organizational NPIs. |
| `results[].primary_taxonomy.code` | The 10-character Healthcare Provider Taxonomy code designating the provider's primary specialty. |
| `results[].primary_taxonomy.license` | The state medical license number associated with the provider's primary taxonomy. |

### Notes

- Text search filters (such as names, cities, and taxonomies) support a single trailing wildcard (`*`) after at least two characters, but accented characters are rejected.
- Pagination is controlled using `limit` (up to 200) and `skip`, with a maximum allowed `skip` offset of 1200 records.
- If you already have a specific provider's 10-digit identifier, look up their complete profile directly using [npiregistry-cms-hhs/provider](provider.md).
- Data comes from NPI Registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/npiregistry-cms-hhs/search.json`](../../../catalog/models/npiregistry-cms-hhs/search.json) · Store page: https://www.sandbase.ai/model/npiregistry-cms-hhs/search
