# FHFA House Price Index datasets Records List API: pricing, parameters and code examples

`fhfa/records-list` · data API · FHFA House Price Index datasets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fhfa-house-price-index-datasets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fhfa%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To collect every index row of one dataset; iterate `next_cursor` until null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fhfa/records-list", "dataset": "master"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fhfa/records-list', {'dataset': 'master'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fhfa/records-list", {
  "dataset": "master"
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
	result, err := c.Run(ctx, "fhfa/records-list", sandbase.Params{
		"dataset": "master",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fhfa/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Keep rows for this year.  |
| `level` | string |  | master only: keep rows at this level, as the file spells it.  |
| `limit` | number |  | Records per page.  |
| `dataset` | string | yes | Dataset.  |
| `hpi_type` | string |  | master only: keep rows with this hpi_type.  |
| `place_id` | string |  | Keep rows for this geography code: master place_id (`CA`, `USA`, `DV_ENC`, `31084`, `PR`), state FIPS (annual_state), CBSA code (annual_cbsa), county FIPS (annual_county), three-digit ZIP (annual_zip3, quarterly_zip3)…  |
| `frequency` | string |  | master only: keep rows with this frequency.  |
| `hpi_flavor` | string |  | master only: keep rows with this hpi_flavor.  |
| `state_abbr` | string |  | annual_state, annual_county and annual_tract: keep rows for this USPS state code. For annual_tract the page scans one 24 MiB window per call and returns the matching rows in it, so a filtered tract listing still walks…  |
| `continuation` | string |  | Opaque cursor from the previous page's `next_cursor`. Pinned to the publication it was issued for and to the filters; a moved publication fails with issue code `publication_changed`, different filters with…  |

## Details

This endpoint returns paginated panel records for a single FHFA House Price Index dataset, including standardized index series and file-specific metadata. It requires a target dataset identifier and optionally accepts filter parameters such as geography, frequency, and time period. Iterative pagination through the returned cursor allows consumers to collect the full dataset for a single publication snapshot.

### Use cases

- Retrieve the entire master House Price Index dataset across all geographic levels for offline database loading.
- Extract historical monthly or quarterly purchase-only home price indices for specific Census divisions or states.
- Monitor housing price index trends for specific years across local geographies like counties or CBSAs.
- Build a longitudinal panel of non-seasonally adjusted and seasonally adjusted price series for academic or risk analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fhfa/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "master"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from the previous page's `next_cursor`. Pinned to the publication it was issued for and to the filters; a moved publication fails with issue code `publication_changed`, different filters with `filters_changed`. |
| `dataset` | string | Yes | Dataset. |
| `frequency` | string | No | master only: keep rows with this frequency. |
| `hpi_flavor` | string | No | master only: keep rows with this hpi_flavor. |
| `hpi_type` | string | No | master only: keep rows with this hpi_type. |
| `level` | string | No | master only: keep rows at this level, as the file spells it. |
| `limit` | number | No | Records per page. |
| `place_id` | string | No | Keep rows for this geography code: master place_id (`CA`, `USA`, `DV_ENC`, `31084`, `PR`), state FIPS (annual_state), CBSA code (annual_cbsa), county FIPS (annual_county), three-digit ZIP (annual_zip3, quarterly_zip3) or 11-digit tract (annual_tract). |
| `state_abbr` | string | No | annual_state, annual_county and annual_tract: keep rows for this USPS state code. For annual_tract the page scans one 24 MiB window per call and returns the matching rows in it, so a filtered tract listing still walks the whole file. Pattern: ^[A-Za-z]{2}$. |
| `year` | number | No | Keep rows for this year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1000,
  "dataset": "master",
  "developmental": false,
  "next_cursor": "r1|a90f6cd7967d|-|1000",
  "observed_at_ms": 1798473930105,
  "offset": 0,
  "publication_id": "master:2026M09:a90f6cd7967d",
  "records": [
    {
      "annual_change_pct": null,
      "dataset": "master",
      "developmental": false,
      "frequency": "monthly",
      "geo_id": "census_division:DV_ENC",
      "geo_level": "census_division",
      "hpi_1990_base": null,
      "hpi_2000_base": null,
      "hpi_flavor": "purchase-only",
      "hpi_nsa": 100,
      "hpi_sa": 100,
      "hpi_type": "traditional",
      "index_type": "traditional:purchase-only",
      "note": null,
      "period": "1991M01",
      "period_number": 1,
      "place_id": "DV_ENC",
      "place_name": "East North Central Division",
      "publication_id": "master:2026M09:a90f6cd7967d",
      "retrieved_at": "2026-12-28T16:05:29Z",
      "rstderr": null,
      "source_record_id": "traditional|purchase-only|monthly|DV_ENC|1991|1",
      "source_url": "https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv",
      "state_abbr": null,
      "year": 1991
    }
  ],
  "retrieved_at": "2026-12-28T16:05:29Z",
  "segment_key": "row_offset",
  "sha256": "a90f6cd7967de3e93b7005ca6fd2dcb7ac289ee18c329db24d4d1e1ea2d662aa",
  "sha256_scope": "file",
  "size_bytes": 17265646,
  "source_url": "https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv",
  "total": 187213
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of records returned in the current page. |
| `next_cursor` | Opaque continuation cursor string passed to subsequent calls, or null when the last page is reached. |
| `publication_id` | Identifier encoding the dataset name, publication period, and content hash pinned to this cursor. |
| `total` | Total number of records available across all pages in the targeted publication. |
| `records[].geo_id` | Standardized geographic identifier formatted as level prefix and code, such as census_division:DV_ENC. |
| `records[].period` | Time period representation, such as YYYY'M'MM for monthly observations. |
| `records[].hpi_nsa` | Non-seasonally adjusted House Price Index value for the period, indexed relative to base periods. |
| `records[].hpi_sa` | Seasonally adjusted House Price Index value for the period. |
| `records[].source_record_id` | Unique composite identifier constructed from the underlying file's key fields separated by pipes. |
| `records[].developmental` | Boolean flag indicating whether the published index series is designated as developmental. |

### Notes

- Pagination is strictly pinned to the dataset publication hash and applied filters; modifying filters during pagination or calling a cursor after an upstream update returns an error such as `filters_changed` or `publication_changed`.
- The `annual_tract` dataset is streamed in HTTP Range windows of up to 24 MiB per page, so filtering by `state_abbr` still traverses the full file by scanning one window per request.
- The `annual_zip5` dataset cannot be queried through this endpoint and returns an `invalid_input` error with code `hand_off_only`; retrieve its direct file URL and metadata using [fhfa/source-status](source-status.md).
- Data comes from FHFA House Price Index datasets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fhfa/records-list.json`](../../../catalog/models/fhfa/records-list.json) · Store page: https://www.sandbase.ai/model/fhfa/records-list
