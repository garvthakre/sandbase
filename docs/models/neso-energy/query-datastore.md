# National Energy System Operator Datastore Records API: pricing, parameters and code examples

`neso-energy/query-datastore` · data API · National Energy System Operator · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-energy-system-operator.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neso-energy%2Fquery-datastore#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching actual time-series rows (such as half-hourly demand forecasts or balancing metrics) from a resource whose datastore_active is true.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fquery-datastore#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fquery-datastore#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neso-energy/query-datastore", "resource_id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neso-energy/query-datastore', {'resource_id': 'aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neso-energy/query-datastore", {
  "resource_id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b"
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
	result, err := c.Run(ctx, "neso-energy/query-datastore", sandbase.Params{
		"resource_id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neso-energy/query-datastore` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return (default 25, max 500).  |
| `query` | string |  | Optional full-text filter across record fields.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `resource_id` | string | yes | CKAN resource UUID from get_dataset (e.g. aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b).  |

## Details

The National Energy System Operator Query Datastore API returns tabular records from CKAN resources marked as datastore-active. It requires a target resource UUID and accepts optional parameters for row limits, pagination offset, and full-text keyword filtering. The response delivers schema field metadata along with row-level energy and grid metrics.

### Use cases

- Extract time-series rows for day-ahead electricity demand forecasts.
- Retrieve historical system balancing metrics for energy market analysis.
- Page through large datasets of grid operational data using pagination parameters.
- Filter records using full-text queries to find specific operational events.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neso-energy/query-datastore" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"resource_id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return (default 25, max 500). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional full-text filter across record fields. |
| `resource_id` | string | Yes | CKAN resource UUID from get_dataset (e.g. aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "fields": [
    {
      "field_type": "int",
      "id": "_id"
    }
  ],
  "limit": 25,
  "offset": 0,
  "record_count": 11,
  "records": [
    {
      "CARDINALPOINT": "4C",
      "CP_END_TIME": 0,
      "CP_ST_TIME": 0,
      "CP_TYPE": "F",
      "DAYSAHEAD": 1,
      "FORECASTDEMAND": 24513,
      "F_Point": null,
      "TARGETDATE": 20261229,
      "_id": 1
    }
  ],
  "resource_id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b",
  "source_url": "https://api.neso.energy/api/3/action/datastore_search?resource_id=aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b&limit=25&offset=0",
  "total": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fields[].id` | Column identifier or field name in the datastore resource schema. |
| `fields[].field_type` | Data type assigned to the column, such as 'int' or 'int4'. |
| `limit` | Maximum number of records requested to return per response. |
| `offset` | Zero-based pagination index representing the starting row position. |
| `record_count` | Actual number of records returned in this response batch. |
| `total` | Total number of available records matching the query in the datastore. |
| `records[]._id` | Unique integer identifier for the row within the datastore table. |
| `records[].TARGETDATE` | Target date for the energy observation or forecast, formatted as YYYYMMDD. |
| `records[].FORECASTDEMAND` | Forecasted electrical demand value. |
| `source_url` | Direct URL to the underlying CKAN datastore search endpoint for the request. |

### Notes

- Obtain a valid `resource_id` by inspecting the resources of a dataset retrieved via [neso-energy/get-dataset](get-dataset.md).
- Pagination is controlled using `limit` (default 25, maximum 500) and zero-based `offset`.
- Full-text search can be performed by passing a string to the `query` parameter to filter matching records.
- Data comes from National Energy System Operator and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neso-energy/query-datastore.json`](../../../catalog/models/neso-energy/query-datastore.json) · Store page: https://www.sandbase.ai/model/neso-energy/query-datastore
