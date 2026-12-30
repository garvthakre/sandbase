# OECD Data Explorer SDMX API Dataflows List API: pricing, parameters and code examples

`sdmx-oecd/dataflows-list` · data API · OECD Data Explorer SDMX API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/oecd-data-explorer-sdmx-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sdmx-oecd%2Fdataflows-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a dataflow_ref such as OECD.CTP.TPS:DSD_REV_COMP_OECD@DF_RSOECD(2.0) (Revenue Statistics) or OECD.SDD.STES:DSD_STES@DF_FINMARK(4.0) (Financial market).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Fdataflows-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sdmx-oecd%2Fdataflows-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sdmx-oecd/dataflows-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sdmx-oecd/dataflows-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sdmx-oecd/dataflows-list", {});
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
	result, err := c.Run(ctx, "sdmx-oecd/dataflows-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sdmx-oecd/dataflows-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive substring filter on the dataflow name or id.  |
| `agency` | string |  | SDMX agency id, e.g. OECD.CTP.TPS, OECD.SDD.STES, OECD.SDD.TPS, or `all` (1,550 flows, ~570 KB upstream). Pattern: ^(all\|[A-Za-z0-9_.]{1,64})$.  |
| `cursor` | string |  | `next_cursor` from the previous page.  |
| `page_size` | number |  | Page size.  |

## Details

Lists public OECD SDMX dataflows and their metadata, including identifiers, agencies, versions, and names. It accepts optional filters for agency ID and keyword searches against dataflow names or IDs. Use this endpoint to locate the specific `dataflow_ref` needed for data retrieval queries.

### Use cases

- Find the specific dataflow reference required to query OECD Revenue Statistics.
- Search for trade-related datasets by passing keywords such as 'merchandise trade' or 'balance of payments'.
- Discover datasets maintained by a specific SDMX agency ID like 'OECD.SDD.TPS' or 'OECD.CTP.TPS'.
- Enumerate all available public OECD dataflows across agencies to build a searchable dataset catalog.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sdmx-oecd/dataflows-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | No | SDMX agency id, e.g. OECD.CTP.TPS, OECD.SDD.STES, OECD.SDD.TPS, or `all` (1,550 flows, ~570 KB upstream). Pattern: ^(all/[A-Za-z0-9_.]{1,64})$. |
| `cursor` | string | No | `next_cursor` from the previous page. |
| `page_size` | number | No | Page size. |
| `q` | string | No | Case-insensitive substring filter on the dataflow name or id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency": "all",
  "attribution": "Source: OECD Data Explorer, https://data-explorer.oecd.org/ (SDMX API https://sdmx.oecd.org/public/rest/). OECD terms: https://www.oecd.org/en/about/terms-co...",
  "count": 100,
  "dataflows": [
    {
      "agency_id": "ESTAT",
      "dataflow_ref": "ESTAT:SEEA_AEA_A(1.4)",
      "id": "SEEA_AEA_A",
      "is_final": true,
      "name": "Air Emissions Accounts",
      "structure_url": "https://sdmx.oecd.org/public/rest/dataflow/ESTAT/SEEA_AEA_A/1.4",
      "version": "1.4"
    }
  ],
  "next_cursor": "100",
  "observed_at_ms": 1798473559472,
  "query": null,
  "retrieved_at": "2026-12-28T15:59:19Z",
  "source_url": "https://sdmx.oecd.org/public/rest/dataflow/all/all/latest?detail=allstubs",
  "total": 1576
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agency` | The SDMX agency filter applied to the request, or 'all' if all agencies were queried. |
| `total` | Total number of dataflows matching the search criteria across all pages. |
| `count` | Number of dataflow items returned in the current response page. |
| `next_cursor` | Pagination token to pass as the `cursor` parameter to fetch the next page of results, or null if on the last page. |
| `dataflows[].agency_id` | Identifier of the maintenance agency responsible for the dataflow (for example, 'ESTAT' or 'OECD.SDD.TPS'). |
| `dataflows[].id` | Identifier of the dataflow structure without agency or version components. |
| `dataflows[].dataflow_ref` | Fully qualified dataflow reference including agency, ID, and version, formatted for use in downstream data queries. |
| `dataflows[].name` | Human-readable descriptive title of the dataflow. |
| `dataflows[].version` | Semantic or numeric version string of the dataflow definition. |
| `dataflows[].structure_url` | Direct URL pointing to the upstream SDMX REST definition for this dataflow. |

### Notes

- Filter results by passing a case-insensitive search string in `q` to match against dataflow names or identifiers.
- Paginate through large result sets by passing the returned `next_cursor` string into the `cursor` parameter.
- Use the returned `dataflows[].dataflow_ref` values to request actual time series records using [sdmx-oecd/records-list](records-list.md).
- Data comes from OECD Data Explorer SDMX API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sdmx-oecd/dataflows-list.json`](../../../catalog/models/sdmx-oecd/dataflows-list.json) · Store page: https://www.sandbase.ai/model/sdmx-oecd/dataflows-list
