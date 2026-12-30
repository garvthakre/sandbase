# EPA Envirofacts Toxic Releases Tri Releases API: pricing, parameters and code examples

`data-epa/toxic-releases-tri-releases` · data API · EPA Envirofacts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/epa-envirofacts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-epa%2Ftoxic-releases-tri-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For what a known TRI facility released, chemical by chemical and year by year: "toluene emissions at Honda's Marysville plant 2020 to 2023", "everything Kraton's Belpre plant reported for 2023".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ftoxic-releases-tri-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-epa%2Ftoxic-releases-tri-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-epa/toxic-releases-tri-releases", "tri_facility_id": "4540WMNCRX18LEN"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-epa/toxic-releases-tri-releases', {'tri_facility_id': '4540WMNCRX18LEN'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-epa/toxic-releases-tri-releases", {
  "tri_facility_id": "4540WMNCRX18LEN"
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
	result, err := c.Run(ctx, "data-epa/toxic-releases-tri-releases", sandbase.Params{
		"tri_facility_id": "4540WMNCRX18LEN",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-epa/toxic-releases-tri-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page, 1 to 200.  |
| `offset` | number |  | Results to skip; pass the previous page's `next_offset`.  |
| `year_to` | number |  | Last reporting year.  |
| `chemical` | string |  | CAS number (7439-92-1), TRI category code (N420 for lead compounds) or words of the chemical name ("toluene"; "lead" matches Lead and Lead compounds).  |
| `year_from` | number |  | First reporting year.  |
| `tri_facility_id` | string | yes | TRI facility id, such as 43040HNDFM2400A. Pattern: ^[A-Za-z0-9]{15}$.  |

## Details

This endpoint returns historical Toxics Release Inventory (TRI) reporting forms for a specific facility, ordered from newest to oldest reporting year. It details chemical quantities released on-site, transfers made off-site, and production-related waste alongside facility metadata. A 15-character TRI facility ID is required, with optional filters for reporting year ranges and specific chemicals.

### Use cases

- Review annual toxic chemical releases and waste generation for a manufacturing plant across multiple years.
- Track fugitive and stack air emissions of specific volatile organic compounds like toluene for a single facility.
- Determine whether a site transfers toxic waste off-site for recycling, public sewage treatment, or energy recovery.
- Verify whether a facility reports releases of regulated metals, carcinogens, PBTs, or PFAS substances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-epa/toxic-releases-tri-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tri_facility_id": "4540WMNCRX18LEN"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chemical` | string | No | CAS number (7439-92-1), TRI category code (N420 for lead compounds) or words of the chemical name ("toluene"; "lead" matches Lead and Lead compounds). |
| `limit` | number | No | Results per page, 1 to 200. |
| `offset` | number | No | Results to skip; pass the previous page's `next_offset`. |
| `tri_facility_id` | string | Yes | TRI facility id, such as 43040HNDFM2400A. Pattern: ^[A-Za-z0-9]{15}$. |
| `year_from` | number | No | First reporting year. |
| `year_to` | number | No | Last reporting year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facility": {
    "city": "DAYTON",
    "closed": false,
    "county": "MONTGOMERY",
    "county_fips": "39113",
    "epa_region": 5,
    "foreign_parent_company": null,
    "frs_registry_id": "110070244801",
    "latitude": null,
    "longitude": null,
    "name": "MANCOR",
    "parent_company": null,
    "primary_naics": "336120",
    "standardized_foreign_parent_company": null,
    "standardized_parent_company": null,
    "state": "OH",
    "street_address": "1008 LEONHARD ST",
    "tri_facility_id": "4540WMNCRX18LEN",
    "zip": "45404"
  },
  "forms": [
    {
      "chemical": {
        "carcinogen": false,
        "cas_number": "7429-90-5",
        "metal": false,
        "name": "Aluminum (fume or dust)",
        "pbt": false,
        "pfas": false,
        "tri_chem_id": "0007429905",
        "unit": "Pounds"
      },
      "document_control_number": "1323221996972",
      "form_type": "R",
      "off_site": {
        "energy_recovery_transfers": 0,
        "potw_transfers": 0,
        "recycling_transfers": 0,
        "releases": 0,
        "total_transfers": 822,
        "treatment_transfers": 822
      },
      "on_site": {
        "air": 1089,
        "fugitive_air": 1089,
        "land": 0,
        "stack_air": 0,
        "total": 1089,
        "underground_injection": 0,
        "water": 0
      },
      "production_related_waste": 1911,
      "reporting_year": 2023,
      "total_releases": 1089
    }
  ],
  "next_offset": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility.tri_facility_id` | The unique 15-character identifier assigned to the facility by the EPA TRI program. |
| `facility.frs_registry_id` | The EPA Facility Registry Service (FRS) identifier linking this site across different regulatory programs. |
| `forms[].reporting_year` | The calendar year for which the toxic release and waste data were reported. |
| `forms[].form_type` | The submitted TRI form type, such as 'R' for detailed chemical quantity reporting or 'A' for certification. |
| `forms[].chemical.name` | The reported chemical substance or category name. |
| `forms[].chemical.cas_number` | The Chemical Abstracts Service (CAS) registry number for the substance. |
| `forms[].chemical.unit` | The unit of measurement for reported quantities, such as 'Pounds'. |
| `forms[].on_site.air` | Total on-site air emissions in the chemical's reporting unit, combining fugitive and stack releases. |
| `forms[].off_site.total_transfers` | Total quantity of the chemical transferred off-site for treatment, POTW discharge, recycling, or recovery. |
| `forms[].total_releases` | Sum of all on-site releases and off-site disposal transfers for the chemical during the reporting year. |

### Notes

- You can obtain the required 15-character TRI facility ID using [data-epa/toxic-releases-search-tri-facilities](toxic-releases-search-tri-facilities.md) or [data-epa/facility-registry-frs-facility](facility-registry-frs-facility.md).
- Filter by chemical using a CAS number (e.g., '7439-92-1'), a TRI category code (e.g., 'N420'), or text keywords matching the chemical name.
- Pagination is controlled using `limit` (between 1 and 200) and `offset`; supply the returned `next_offset` value to fetch subsequent pages.
- Supplying an unknown facility ID results in a `not_found` error, while a valid facility with no matching records returns an empty `forms` array with a warning.
- Data comes from EPA Envirofacts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-epa/toxic-releases-tri-releases.json`](../../../catalog/models/data-epa/toxic-releases-tri-releases.json) · Store page: https://www.sandbase.ai/model/data-epa/toxic-releases-tri-releases
