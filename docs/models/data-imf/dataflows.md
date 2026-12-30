# IMF Data Dataflows API: pricing, parameters and code examples

`data-imf/dataflows` · data API · IMF Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imf-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-imf%2Fdataflows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List IMF Data portal dataflows (WEO, BOP, ER, IMTS, CPI, GFS_*, FM and 200+ more, including frozen vintages) filtered by a free-text query over id, agency and name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fdataflows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-imf%2Fdataflows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-imf/dataflows"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-imf/dataflows', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-imf/dataflows", {});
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
	result, err := c.Run(ctx, "data-imf/dataflows", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-imf/dataflows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Case-insensitive words that must all appear in the dataflow id, agency, name or description. Empty lists everything.  |
| `cursor` | string |  | next_cursor from the previous page.  |
| `page_size` | number |  | Page size.  |

## Details

This API lists available dataset flows across the International Monetary Fund (IMF) Data portal, including active series and historical frozen vintages. It accepts an optional search query string to filter by identifier, agency, or name, along with pagination parameters. It returns dataflow records containing stable identifier strings required to fetch specific dataset structures and data series.

### Use cases

- Find stable dataset identifiers for specific macroeconomic topics such as WEO, CPI, or balance of payments.
- Discover frozen historical vintages of recurring IMF economic reports.
- Locate dataflows published by specific regional departments or IMF agencies.
- Search dataflow names and descriptions to identify available indicator series before querying structures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-imf/dataflows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Case-insensitive words that must all appear in the dataflow id, agency, name or description. Empty lists everything. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: International Monetary Fund (IMF) Data, https://data.imf.org. IMF terms of use: https://www.imf.org/external/terms.htm",
  "complete": true,
  "next_cursor": "100",
  "observed_at_ms": 1798474758296,
  "operation": "dataflows",
  "query": "",
  "record_count": 100,
  "records": [
    {
      "agency": "IMF.AFR",
      "dataflow_id": "IMF.AFR:AFRREO",
      "description": null,
      "dimensions": null,
      "id": "AFRREO",
      "is_final": true,
      "last_updated": null,
      "name": "Sub-Saharan Africa Regional Economic Outlook (AFRREO)",
      "source_url": "https://data.imf.org/en/datasets/IMF.AFR:AFRREO",
      "version": "7.0.0"
    }
  ],
  "retrieved_at": "2026-12-28T16:19:18Z",
  "schema_version": "1.0.0",
  "source_updated_at": null,
  "source_url": "https://api.imf.org/external/sdmx/2.1/dataflow/all/all/latest?detail=allstubs",
  "total_records": 235,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].dataflow_id` | The full unique identifier formatted as AGENCY:ID, used to request data and structure. |
| `records[].id` | The local identifier string for the dataflow without the agency prefix. |
| `records[].agency` | The code of the IMF department or agency that maintains the dataflow, such as IMF.AFR. |
| `records[].name` | The full human-readable title of the dataset or report vintage. |
| `records[].version` | The semantic version string of the dataflow specification. |
| `records[].is_final` | A boolean indicating whether this dataflow definition is finalized. |
| `next_cursor` | A pagination token string to pass into the cursor parameter of the next request. |
| `total_records` | The total integer count of available dataflows matching the search criteria. |

### Notes

- The query parameter accepts space-separated words that must all match across the dataflow ID, agency, name, or description; leaving it empty returns all records.
- Pagination uses cursor and page_size, with next_cursor returned in the response when additional results exist.
- Use the returned records[].dataflow_id values to inspect dataset definitions via [data-imf/structure](structure.md) or retrieve series values via [data-imf/data](data.md).
- Data comes from IMF Data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-imf/dataflows.json`](../../../catalog/models/data-imf/dataflows.json) · Store page: https://www.sandbase.ai/model/data-imf/dataflows
