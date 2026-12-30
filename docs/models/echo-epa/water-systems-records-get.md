# US EPA ECHO Water Systems Records Get API: pricing, parameters and code examples

`echo-epa/water-systems-records-get` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Fwater-systems-records-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up public water system or geographic records with decoded SDWA values and operational details by supplying a PWSID or GEO_ID and target table name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-records-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-records-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/water-systems-records-get", "id": "MT0000153"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/water-systems-records-get', {'id': 'MT0000153'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/water-systems-records-get", {
  "id": "MT0000153"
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
	result, err := c.Run(ctx, "echo-epa/water-systems-records-get", sandbase.Params{
		"id": "MT0000153",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/water-systems-records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | PWSID (e.g. MT0000153; case-insensitive) or, for geographic_areas, the numeric GEO_ID.  |
| `table` | string |  | Table.  |

## Details

This API retrieves a single public water system or geographic area record using its unique identifier. It requires an identifier—such as a case-insensitive Public Water System ID (PWSID) or a numeric GEO_ID—and the target table name. The response returns raw table fields, metadata, and human-readable decoded values for standard Safe Drinking Water Act (SDWA) codes.

### Use cases

- Look up operational details and population served for a specific public water system using its PWSID.
- Check whether a water utility's primary water source is surface water or groundwater.
- Retrieve decoded administrative metadata such as EPA region, primacy agency, and owner type for a municipal utility.
- Fetch an individual geographic area definition record without downloading or scanning an entire state dataset.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/water-systems-records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "MT0000153", "table": "pws"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | PWSID (e.g. MT0000153; case-insensitive) or, for geographic_areas, the numeric GEO_ID. |
| `table` | string | No | Table. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "crc32:f5b6a7a7",
  "etag": "2142908f-65dc2aace8981",
  "file": "SDWA_latest_downloads.zip",
  "file_url": "https://echo.epa.gov/files/echodownloads/SDWA_latest_downloads.zip",
  "id": "MT0000153",
  "last_modified": "Wed, 14 Oct 2026 01:15:30 GMT",
  "member": "SDWA_PUB_WATER_SYSTEMS.csv",
  "observed_at_ms": 1798442295879,
  "publication_id": "SDWA_latest_downloads.zip:2142908f-65dc2aace8981",
  "published_at": "2026-10-14T01:15:30Z",
  "record": {
    "city_name": "BILLINGS",
    "decoded": {
      "epa_region": "Region 8",
      "gw_sw": "Surface water",
      "owner_type": "Local government",
      "primary_source": "Surface water",
      "pws_activity": "Active",
      "pws_type": "Community water system",
      "submission_status": "Reported and accepted"
    },
    "epa_region": "08",
    "fields": {
      "CDS_ID": null,
      "COUNTRY_CODE": "US",
      "DBPR_SCHEDULE_CAT_CODE": "2",
      "IS_GRANT_ELIGIBLE_IND": "Y",
      "IS_SCHOOL_OR_DAYCARE_IND": "N",
      "LT2_SCHEDULE_CAT_CODE": "1",
      "OUTSTANDING_PERFORMER": null,
      "OUTSTANDING_PERFORM_BEGIN_DATE": null,
      "POP_CAT_11_CODE": "8",
      "POP_CAT_2_CODE": "2",
      "POP_CAT_3_CODE": "3",
      "POP_CAT_4_CODE": "4",
      "POP_CAT_5_CODE": "5",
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
    "owner_type_code": "L",
    "population_served_count": 114000,
    "primary_source_code": "SW",
    "publication_id": "SDWA_latest_downloads.zip:2142908f-65dc2aace8981",
    "pws_activity_code": "A",
    "pws_name": "BILLINGS  CITY OF",
    "pws_type_code": "CWS",
    "pwsid": "MT0000153",
    "retrieved_at": "2026-12-28T07:18:15Z",
    "service_connections_count": 33575,
    "source_record_id": "MT0000153",
    "source_url": "https://echo.epa.gov/files/echodownloads/SDWA_latest_downloads.zip#SDWA_PUB_WATER_SYSTEMS.csv",
    "state": "MT",
    "state_code": "MT",
    "submission_year_quarter": "2026Q3",
    "table": "pws",
    "zip_code": "59101"
  },
  "retrieved_at": "2026-12-28T07:18:15Z",
  "size_bytes": 558010511,
  "table": "pws"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique record identifier submitted in the request, such as a PWSID or numeric GEO_ID. |
| `table` | The specific SDWA source table queried, such as 'pws', 'system_search', or 'geographic_areas'. |
| `member` | The specific CSV filename inside the source archive that contains the record. |
| `record.pws_name` | The legal or operating name of the public water system. |
| `record.pwsid` | The official Public Water System Identification (PWSID) string. |
| `record.population_served_count` | The total estimated population served by the water system as an integer. |
| `record.service_connections_count` | The number of active service connections maintained by the water system. |
| `record.decoded.primary_source` | The human-readable description of the primary water source, such as 'Surface water' or 'Groundwater'. |
| `record.fields.PRIMACY_AGENCY_CODE` | Two-letter code indicating the state or oversight agency holding primary enforcement responsibility. |
| `record.submission_year_quarter` | The reporting period of the data submission formatted as a four-digit year and quarter (e.g., '2026Q3'). |

### Notes

- Supported tables include 'pws', 'system_search', and 'geographic_areas'; 'service_areas' is not supported as it lacks a unique identifier.
- Querying an unknown or non-existent ID returns a 'not_found' status.
- To retrieve multiple records across a state rather than a single ID lookup, use [echo-epa/water-systems-records-list](water-systems-records-list.md).
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/water-systems-records-get.json`](../../../catalog/models/echo-epa/water-systems-records-get.json) · Store page: https://www.sandbase.ai/model/echo-epa/water-systems-records-get
