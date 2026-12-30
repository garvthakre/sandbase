# OSHA enforcement data Inspection API: pricing, parameters and code examples

`osha/inspection` · data API · OSHA enforcement data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osha-enforcement-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osha%2Finspection#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A known activity number or IMIS link; then citations for item-level detail and accidents for linked investigations.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osha%2Finspection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osha%2Finspection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osha/inspection", "activity_nr": "347941171"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osha/inspection', {'activity_nr': '347941171'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osha/inspection", {
  "activity_nr": "347941171"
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
	result, err := c.Run(ctx, "osha/inspection", sandbase.Params{
		"activity_nr": "347941171",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osha/inspection` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An IMIS inspection detail URL; only its id is read. Pass this or activity_nr. Pattern: ^https?://(www\.)?osha\.gov/(ords\|pls)/imis/establishment\.inspection_detail\?id=[0-9]{1,12}(\.[0-9]{3})?$.  |
| `activity_nr` | string |  | OSHA activity number as DOL's bulk data stores it (347941171) or the inspection number an IMIS page shows (1794117.015 or 1794117). Pattern: ^[0-9]{1,12}(\.[0-9]{3})?$.  |

## Details

This API retrieves details for a single OSHA inspection using either an OSHA activity number or an OSHA IMIS inspection detail URL. It returns establishment identifiers, inspection dates and status, industry codes, inspection scope, and an aggregate violation and penalty summary.

### Use cases

- Look up the current open or closed status and penalty totals for an ongoing workplace safety inspection.
- Retrieve an establishment's physical and mailing addresses associated with a specific OSHA inspection record.
- Verify NAICS classification and union status recorded during a site inspection.
- Check aggregate counts of serious, willful, or repeat violations before querying item-level details.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osha/inspection" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"activity_nr": "347941171"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity_nr` | string | No | OSHA activity number as DOL's bulk data stores it (347941171) or the inspection number an IMIS page shows (1794117.015 or 1794117). Pattern: ^[0-9]{1,12}(\.[0-9]{3})?$. |
| `url` | string | No | An IMIS inspection detail URL; only its id is read. Pass this or activity_nr. Pattern: ^https?://(www\.)?osha\.gov/(ords/pls)/imis/establishment\.inspection_detail\?id=[0-9]{1,12}(\.[0-9]{3})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of Labor, OSHA",
  "index": {
    "age_hours": 539,
    "built_at": "2026-12-05T20:03:37Z",
    "contract": "osha-index/v1",
    "source_last_modified": "2026-12-04T11:00:58Z",
    "stale": true,
    "vintage": "2026-12-05"
  },
  "inspection": {
    "activity_nr": "347941171",
    "advance_notice": "N",
    "case_close_date": null,
    "case_modified_date": "2026-12-03",
    "case_open_date": "2024-12-17",
    "close_conference_date": "2024-12-17",
    "establishment": {
      "address": {
        "city": "SAN ANTONIO",
        "state": "TX",
        "street": "WONDERLAND PLACE & 211 HWY",
        "zip": "78253"
      },
      "employees": "7",
      "host_establishment_key": "HOST_EST_KEY_VALUE",
      "mailing_address": {
        "city": "SAN ANTONIO",
        "state": "TX",
        "street": "406 NW 39TH STREET",
        "zip": "78237"
      },
      "name": "ZACCA CONSTRUCTION, LLC"
    },
    "imis_inspection_nr": "1794117",
    "imis_url": "https://www.osha.gov/ords/imis/establishment.inspection_detail?id=1794117.015",
    "inspection_type": "H",
    "inspection_type_label": "Planned",
    "naics": "237110",
    "owner_code": null,
    "ownership": "Private",
    "raw": {
      "activity_nr": "347941171",
      "adv_notice": "N",
      "case_mod_date": "2026-12-03",
      "close_case_date": null,
      "close_conf_date": "2024-12-17",
      "estab_name": "ZACCA CONSTRUCTION, LLC",
      "health_const": null,
      "health_manuf": null,
      "health_marit": null,
      "host_est_key": "HOST_EST_KEY_VALUE",
      "insp_scope": "B",
      "insp_type": "H",
      "load_dt": "2026-12-04",
      "mail_city": "SAN ANTONIO",
      "mail_state": "TX",
      "mail_street": "406 NW 39TH STREET",
      "mail_zip": "78237",
      "migrant": null,
      "naics_code": "237110",
      "nr_in_estab": "7",
      "open_date": "2024-12-17",
      "owner_code": null,
      "owner_type": "A",
      "reporting_id": "0625500",
      "safety_const": null,
      "safety_hlth": "S",
      "safety_manuf": null,
      "safety_marit": null,
      "sic_code": null,
      "site_address": "WONDERLAND PLACE & 211 HWY",
      "site_city": "SAN ANTONIO",
      "site_state": "TX",
      "site_zip": "78253",
      "state_flag": null,
      "union_status": "B",
      "why_no_insp": "I"
    },
    "reporting_id": "0625500",
    "safety_health": "Safety",
    "scope": "B",
    "scope_label": "Partial",
    "sic": null,
    "status": "open",
    "union_status": "B",
    "why_no_inspection": "Other"
  },
  "notice": "U.S. Department of Labor public enforcement data (public domain), rebuilt daily from data.dol.gov bulk files; not an official DOL or OSHA service and implies...",
  "observed_at_ms": 1798442900392,
  "related_activity": [],
  "schema_version": "1.0.0",
  "source_urls": [
    "https://data.dol.gov/data-catalog/OSHA/inspection/OSHA_inspection.zip"
  ],
  "upstream_requests": 7,
  "violation_summary": {
    "by_type": {
      "other": 0,
      "repeat": 0,
      "serious": 3,
      "unclassified": 0,
      "willful": 0
    },
    "citation_items": 3,
    "currency": "USD",
    "current_penalty_total": "11500.00",
    "initial_penalty_total": "23172.00"
  },
  "warnings": [
    "the OSHA index was built 2026-12-05T20:03:37Z (vintage 2026-12-05); DOL reissues the source daily, so recent changes may be missing"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `inspection.activity_nr` | The unique internal OSHA activity identifier string for the inspection. |
| `inspection.establishment.name` | The legal or operating name of the inspected business entity. |
| `inspection.case_open_date` | The date OSHA initiated the inspection, formatted as YYYY-MM-DD. |
| `inspection.status` | The current lifecycle state of the inspection case, such as 'open' or 'closed'. |
| `inspection.inspection_type_label` | The human-readable classification of the inspection trigger, such as 'Planned'. |
| `inspection.scope_label` | The extent of the physical inspection conducted, such as 'Partial' or 'Complete'. |
| `violation_summary.citation_items` | The total integer count of violation citation items issued for this inspection. |
| `violation_summary.by_type.serious` | The count of issued violations classified specifically as serious. |
| `violation_summary.current_penalty_total` | The total current assessed penalty amount in USD as a string decimal. |

### Notes

- Pass either activity_nr as an unformatted or dot-delimited integer string, or provide an IMIS URL in url to extract the target ID.
- When citations exist, violation_summary provides aggregated totals; retrieve item-specific standard codes and contest dates using [osha/citations](citations.md).
- Inspections triggered by workplace incidents link to investigation records available via [osha/accidents](accidents.md).
- Data comes from OSHA enforcement data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osha/inspection.json`](../../../catalog/models/osha/inspection.json) · Store page: https://www.sandbase.ai/model/osha/inspection
