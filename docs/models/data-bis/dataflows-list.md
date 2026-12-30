# BIS Data Portal bulk statistics Dataflows List API: pricing, parameters and code examples

`data-bis/dataflows-list` · data API · BIS Data Portal bulk statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bis-data-portal-bulk-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-bis%2Fdataflows-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to discover dataflow ids and bulk file URLs; every other function takes a dataflow id from this list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fdataflows-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fdataflows-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-bis/dataflows-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-bis/dataflows-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-bis/dataflows-list", {});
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
	result, err := c.Run(ctx, "data-bis/dataflows-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-bis/dataflows-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `topic` | string |  | Optional topic (category) id to keep only its dataflows, e.g. RPP, CPP, XRU, CBPOL. Pattern: ^[A-Za-z0-9_]{1,32}$.  |

## Details

This API lists all available Bank for International Settlements (BIS) bulk dataflows and their downloadable archive files. It returns metadata for each dataflow, including direct zip file URLs across multiple formats, topic classifications, and release calendar dates. Requests accept an optional topic identifier to filter the resulting list.

### Use cases

- Discover dataflow identifiers needed for queries in [data-bis/records-list](records-list.md) and other BIS endpoints.
- Retrieve direct download URLs for recurring batch ingestion of compressed CSV or SDMX datasets.
- Filter bulk data catalogue entries by specific subject areas such as debt securities or locational banking.
- Check release schedules and posted publication dates to determine when to refresh cached bulk statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-bis/dataflows-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `topic` | string | No | Optional topic (category) id to keep only its dataflows, e.g. RPP, CPP, XRU, CBPOL. Pattern: ^[A-Za-z0-9_]{1,32}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 27,
  "dataflows": [
    {
      "dataflow_id": "WS_LBS_D_PUB",
      "dataflow_name": "Locational banking",
      "files": [
        {
          "format": "csv_col",
          "name": "Locational banking statistics (CSV)",
          "url": "https://data.bis.org/static/bulk/WS_LBS_D_PUB_csv_col.zip"
        }
      ],
      "next_release_date": "2027-01-29",
      "portal_dataflow_id": "BIS,WS_LBS_D_PUB,1.0",
      "posted_date": "2026-12-07",
      "source_url": "https://data.bis.org/bulkdownload",
      "topic_id": "LBS",
      "topic_name": "Locational banking statistics"
    }
  ],
  "observed_at_ms": 1798474772499,
  "retrieved_at": "2026-12-28T16:19:31Z",
  "source_url": "https://data.bis.org/bulkdownload"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of dataflows returned in the response array. |
| `dataflows[].dataflow_id` | The unique identifier string for the dataflow, also serving as the filename prefix for its bulk files. |
| `dataflows[].dataflow_name` | The human-readable title of the dataflow. |
| `dataflows[].topic_id` | The short category code associated with the dataflow, such as LBS or CBS. |
| `dataflows[].posted_date` | The date when the current dataset was published, formatted as YYYY-MM-DD. |
| `dataflows[].next_release_date` | The scheduled date for the next data release, formatted as YYYY-MM-DD. |
| `dataflows[].files[].format` | The file serialization format, such as csv_col, csv_flat, or sdmx-compact-2.1. |
| `dataflows[].files[].url` | The absolute HTTPS URL to download the bulk zip archive. |
| `retrieved_at` | The ISO 8601 UTC timestamp indicating when the catalog data was fetched from the source. |

### Notes

- You can pass an optional 'topic' string matching '^[A-Za-z0-9_]{1,32}$' to restrict results to a single topic code like RPP or CBPOL.
- Each entry in 'dataflows' typically provides between four and six bulk zip file links covering different structures such as flattened CSV and compact SDMX.
- Use the returned 'dataflow_id' values to request specific dataset items through [data-bis/records-get](records-get.md) or [data-bis/records-list](records-list.md).
- Data comes from BIS Data Portal bulk statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-bis/dataflows-list.json`](../../../catalog/models/data-bis/dataflows-list.json) · Store page: https://www.sandbase.ai/model/data-bis/dataflows-list
