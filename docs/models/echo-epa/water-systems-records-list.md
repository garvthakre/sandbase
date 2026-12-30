# US EPA ECHO Water Systems Records List API: pricing, parameters and code examples

`echo-epa/water-systems-records-list` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Fwater-systems-records-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To collect every public water system (or its geographic/service areas or system-search summary) of one state from one publication; follow `next_cursor` until null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-records-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-records-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/water-systems-records-list", "table": "pws"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/water-systems-records-list', {'table': 'pws'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/water-systems-records-list", {
  "table": "pws"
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
	result, err := c.Run(ctx, "echo-epa/water-systems-records-list", sandbase.Params{
		"table": "pws",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/water-systems-records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page. Every page costs one full member read, so prefer large pages.  |
| `state` | string |  | Two-character PWSID prefix (USPS state code such as MT, or an EPA region / tribal primacy code). Required unless `cursor` is given.  |
| `table` | string | yes | pws = SDWA_PUB_WATER_SYSTEMS.csv; geographic_areas = SDWA_GEOGRAPHIC_AREAS.csv; service_areas = SDWA_SERVICE_AREAS.csv (all in SDWA_latest_downloads.zip); system_search = SDWA_SYSTEM_SEARCH.csv in…  |
| `cursor` | string |  | `next_cursor` of the previous page.  |

## Details

This API lists Safe Drinking Water Act (SDWA) records for public water systems, geographic areas, service areas, or system search summaries filtered by state or jurisdiction prefix. Requests require a target table name and a two-character PWSID prefix, returning paginated rows with standardized codes expanded into readable labels.

### Use cases

- Enumerate all active and inactive public water systems registered within a specific state.
- Map the geographic regions and counties served by public drinking water utilities across a primacy agency.
- Track population sizes and service connection counts for community and non-community water systems.
- Download water system search summary tables for offline state-level compliance and reporting audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/water-systems-records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "MT", "table": "pws"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` of the previous page. |
| `limit` | number | No | Rows per page. Every page costs one full member read, so prefer large pages. |
| `state` | string | No | Two-character PWSID prefix (USPS state code such as MT, or an EPA region / tribal primacy code). Required unless `cursor` is given. |
| `table` | string | Yes | pws = SDWA_PUB_WATER_SYSTEMS.csv; geographic_areas = SDWA_GEOGRAPHIC_AREAS.csv; service_areas = SDWA_SERVICE_AREAS.csv (all in SDWA_latest_downloads.zip); system_search = SDWA_SYSTEM_SEARCH.csv in SDWA_system_search_download.zip. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "crc32:f5b6a7a7",
  "count": 500,
  "etag": "2142908f-65dc2aace8981",
  "file": "SDWA_latest_downloads.zip",
  "file_url": "https://echo.epa.gov/files/echodownloads/SDWA_latest_downloads.zip",
  "last_modified": "Wed, 14 Oct 2026 01:15:30 GMT",
  "matching_count": 4834,
  "member": "SDWA_PUB_WATER_SYSTEMS.csv",
  "next_cursor": "eyJ2IjoxLCJ0YWJsZSI6InB3cyIsInN0YXRlIjoiTVQiLCJmaWxlIjoiU0RXQV9sYXRlc3RfZG93bmxvYWRzLnppcCIsImV0YWciOiIyMTQyOTA4Zi02NWRjMmFhY2U4OTgxIiwic2l6ZSI6NTU4MDEwNTExL...",
  "observed_at_ms": 1798442296876,
  "offset": 0,
  "publication_id": "SDWA_latest_downloads.zip:2142908f-65dc2aace8981",
  "published_at": "2026-10-14T01:15:30Z",
  "record_count": 434757,
  "records": [
    {
      "city_name": "YELLOWTAIL",
      "decoded": {
        "epa_region": "Region 8",
        "gw_sw": "Surface water",
        "owner_type": "Federal government",
        "primary_source": "Surface water",
        "pws_activity": "Active",
        "pws_type": "Transient non-community system",
        "submission_status": "Reported and accepted"
      },
      "epa_region": "08",
      "fields": {
        "CDS_ID": null,
        "COUNTRY_CODE": "US",
        "DBPR_SCHEDULE_CAT_CODE": null,
        "IS_GRANT_ELIGIBLE_IND": "Y",
        "IS_SCHOOL_OR_DAYCARE_IND": "N",
        "LT2_SCHEDULE_CAT_CODE": "4",
        "OUTSTANDING_PERFORMER": null,
        "OUTSTANDING_PERFORM_BEGIN_DATE": null,
        "POP_CAT_11_CODE": "1",
        "POP_CAT_2_CODE": "1",
        "POP_CAT_3_CODE": "1",
        "POP_CAT_4_CODE": "1",
        "POP_CAT_5_CODE": "1",
        "PRIMACY_AGENCY_CODE": "MT",
        "PRIMACY_TYPE": "State",
        "PWS_DEACTIVATION_DATE": null,
        "REDUCED_MONITORING_BEGIN_DATE": null,
        "REDUCED_MONITORING_END_DATE": null,
        "REDUCED_RTCR_MONITORING": null,
        "SEASONAL_STARTUP_SYSTEM": null,
        "SOURCE_PROTECTION_BEGIN_DATE": null,
        "SOURCE_WATER_PROTECTION_CODE": "N",
        "SUBMISSION_STATUS_CODE": "Y"
      },
      "first_reported_date": "1979-02-13",
      "gw_sw_code": "SW",
      "is_wholesaler_ind": "N",
      "last_reported_date": "2026-09-24",
      "owner_type_code": "F",
      "population_served_count": 48,
      "primary_source_code": "SW",
      "publication_id": "SDWA_latest_downloads.zip:2142908f-65dc2aace8981",
      "pws_activity_code": "A",
      "pws_name": "YELLOWTAIL DAM POWERPLANT AND VISITOR CE",
      "pws_type_code": "TNCWS",
      "pwsid": "MT0000103",
      "retrieved_at": "2026-12-28T07:18:16Z",
      "service_connections_count": 3,
      "source_record_id": "MT0000103",
      "source_url": "https://echo.epa.gov/files/echodownloads/SDWA_latest_downloads.zip#SDWA_PUB_WATER_SYSTEMS.csv",
      "state": "MT",
      "state_code": "MT",
      "submission_year_quarter": "2026Q3",
      "table": "pws",
      "zip_code": "59035"
    }
  ],
  "retrieved_at": "2026-12-28T07:18:16Z",
  "size_bytes": 558010511,
  "state": "MT",
  "table": "pws"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matching_count` | Total number of rows in the selected table that match the requested state prefix. |
| `record_count` | Total national row count in the underlying publication file prior to state filtering. |
| `next_cursor` | Opaque cursor string required to fetch the subsequent page of records, or null if on the last page. |
| `records[].pwsid` | Public Water System Identification number, starting with the two-character jurisdiction prefix. |
| `records[].pws_name` | Legal or operational name of the public water system. |
| `records[].population_served_count` | Estimated count of residents and visitors served by the public water system. |
| `records[].service_connections_count` | Number of individual service connections linked to the drinking water distribution network. |
| `records[].decoded` | Map of human-readable definitions decoded from internal EPA code values for fields like owner type and water source. |
| `records[].fields` | Key-value map containing auxiliary SDWA reporting flags, category codes, and rule schedules. |

### Notes

- The `state` parameter accepts two-character postal abbreviations (such as `MT`), EPA region codes (such as `08`), or tribal primacy codes.
- Cursors are pinned to the publication's ETag and size; if the underlying data updates mid-pagination, requests fail with issue code `publication_changed` and pagination must be restarted from the beginning.
- Each page incurs a full file decompression pass, so select large values for `limit` to minimize total requests.
- To inspect specific system records by their full identifier instead of listing by state, use the [echo-epa/water-systems-records-get](water-systems-records-get.md) endpoint.
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/water-systems-records-list.json`](../../../catalog/models/echo-epa/water-systems-records-list.json) · Store page: https://www.sandbase.ai/model/echo-epa/water-systems-records-list
