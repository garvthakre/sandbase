# BIS Data Portal bulk statistics Records List API: pricing, parameters and code examples

`data-bis/records-list` · data API · BIS Data Portal bulk statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bis-data-portal-bulk-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-bis%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full collection of a dataflow (WS_SPP, WS_DPP, WS_CPP, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-bis/records-list", "dataflow": "WS_SPP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-bis/records-list', {'dataflow': 'WS_SPP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-bis/records-list", {
  "dataflow": "WS_SPP"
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
	result, err := c.Run(ctx, "data-bis/records-list", sandbase.Params{
		"dataflow": "WS_SPP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-bis/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page.  |
| `cursor` | string |  | next_cursor from the previous page. Pins the publication; filters must be repeated unchanged.  |
| `dataflow` | string | yes | Dataflow id, e.g. WS_SPP. Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$\|^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$.  |
| `ref_area` | string |  | Keep only observations whose REF_AREA code equals this (ISO2 country or aggregate code, e.g. US, 4T). The segment key for dataflows too large to inflate when series_key is not a full key; that segment comes from the…  |
| `series_key` | string |  | Keep only observations of this series key (dot-joined dimension codes, e.g. Q.US.R.628). For dataflows too large to inflate (e.g. WS_CBPOL, WS_CBTA, WS_XRU), a full key is served from the portal observations API…  |

## Details

This API returns paginated statistical observation records from a specified Bank for International Settlements (BIS) dataflow. Each record includes dimension codes with human-readable labels, observation values, timestamps, and series attributes. Requests require a dataflow identifier and accept optional filters for reference area and series key.

### Use cases

- Downloading complete historical data for an entire BIS dataflow, such as residential property prices.
- Extracting observations for a specific country or economic area across a dataflow using the ref_area filter.
- Retrieving the full historical timeline for a single time series using its dot-separated series key.
- Maintaining an synchronized local copy of BIS statistical datasets with version-change detection.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-bis/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow": "WS_SPP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. Pins the publication; filters must be repeated unchanged. |
| `dataflow` | string | Yes | Dataflow id, e.g. WS_SPP. Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$/^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$. |
| `limit` | number | No | Records per page. |
| `ref_area` | string | No | Keep only observations whose REF_AREA code equals this (ISO2 country or aggregate code, e.g. US, 4T). The segment key for dataflows too large to inflate when series_key is not a full key; that segment comes from the BIS SDMX API. Pattern: ^[A-Za-z0-9_]{1,10}$. |
| `series_key` | string | No | Keep only observations of this series key (dot-joined dimension codes, e.g. Q.US.R.628). For dataflows too large to inflate (e.g. WS_CBPOL, WS_CBTA, WS_XRU), a full key is served from the portal observations API without ref_area. Pattern: ^[A-Za-z0-9_]+(\.[A-Za-z0-9_]*)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataflow": "WS_SPP",
  "file_url": "https://data.bis.org/static/bulk/WS_SPP_csv_flat.zip",
  "next_cursor": "bulk:15d19a26b7f5b6b10ed557aa955e1879e0ab151a12c9598dea246574119147b1:500",
  "observed_at_ms": 1798474772546,
  "offset": 0,
  "publication_id": "sha256:15d19a26b7f5b6b10ed557aa955e1879e0ab151a12c9598dea246574119147b1",
  "records": [
    {
      "attributes": [
        {
          "code": "0",
          "id": "UNIT_MULT",
          "label": "Units"
        }
      ],
      "dataflow": "WS_SPP",
      "dimensions": [
        {
          "code": "Q",
          "id": "FREQ",
          "label": "Quarterly"
        }
      ],
      "obs_conf": {
        "code": "F",
        "id": "OBS_CONF",
        "label": "Free"
      },
      "obs_pre_break": null,
      "obs_status": {
        "code": "A",
        "id": "OBS_STATUS",
        "label": "Normal value"
      },
      "obs_value": 6.2259,
      "publication_id": "sha256:15d19a26b7f5b6b10ed557aa955e1879e0ab151a12c9598dea246574119147b1",
      "retrieved_at": "2026-12-28T16:19:31Z",
      "series_key": "Q.4T.N.771",
      "source_record_id": "bis:WS_SPP:Q.4T.N.771:2008-Q4",
      "source_url": "https://stats.bis.org/api/v2/data/dataflow/BIS/WS_SPP/1.0/Q.4T.N.771",
      "time_period": "2008-Q4"
    }
  ],
  "retrieved_at": "2026-12-28T16:19:31Z",
  "segment": {
    "ref_area": null,
    "route": "bulk_csv_flat",
    "series_key": null
  },
  "total_records": 36012
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataflow` | The dataflow identifier requested, such as WS_SPP. |
| `next_cursor` | Pagination token to provide in the cursor field of the next request to fetch the next page. |
| `publication_id` | SHA-256 hash identifying the specific file version of the dataflow release. |
| `records[].series_key` | Dot-separated dimension codes uniquely identifying the time series, such as Q.4T.N.771. |
| `records[].time_period` | The reporting date or interval for the observation, such as 2008-Q4. |
| `records[].obs_value` | The numeric value recorded for the observation. |
| `records[].dimensions[]` | List of structural dimensions defining the series, containing the dimension id, code, and text label. |
| `records[].attributes[]` | List of metadata attributes attached to the observation or series, including id, code, and text label. |
| `total_records` | The total number of observation records available in the file or selected segment. |

### Notes

- To paginate, pass next_cursor into the cursor parameter of the next request while keeping all filter parameters identical.
- If the upstream dataset updates mid-crawl, subsequent cursor requests return a publication_changed error, indicating that you must restart the extraction from the beginning.
- Dataflows whose uncompressed CSV exceeds 48 MiB cannot be processed in bulk; they require either ref_area or a complete series_key and return codes without labels.
- To look up valid dataflow identifiers, query [data-bis/dataflows-list](dataflows-list.md).
- Data comes from BIS Data Portal bulk statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-bis/records-list.json`](../../../catalog/models/data-bis/records-list.json) · Store page: https://www.sandbase.ai/model/data-bis/records-list
