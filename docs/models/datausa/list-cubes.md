# Data USA Cube Metadata API: pricing, parameters and code examples

`datausa/list-cubes` · data API · Data USA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/data-usa.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=datausa%2Flist-cubes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering cube names, dimension names, and measure names before running query_data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Flist-cubes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=datausa%2Flist-cubes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "datausa/list-cubes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('datausa/list-cubes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("datausa/list-cubes", {});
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
	result, err := c.Run(ctx, "datausa/list-cubes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/datausa/list-cubes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum cubes to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive filter across cube name, source, topic, and measures.  |
| `topic` | string |  | Optional topic or subtopic filter (e.g. Diversity, Economy, Housing).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns a paginated list of available Data USA statistical data cubes along with their source datasets, topic classifications, dimensions, and measures. All request parameters are optional, allowing callers to paginate or filter by keywords and topics.

### Use cases

- Discover valid cube, dimension, and measure names prior to calling the data query endpoint.
- Search for datasets and tables relevant to a specific topic such as Housing or Diversity.
- Inspect the available demographic or geographic dimensions for a target Census survey table.
- Audit data source descriptions and agency attribution across available statistical cubes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/datausa/list-cubes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum cubes to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive filter across cube name, source, topic, and measures. |
| `topic` | string | No | Optional topic or subtopic filter (e.g. Diversity, Economy, Housing). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 25,
  "items": [
    {
      "dataset_name": "ACS 5-year Estimate",
      "dimensions": [
        "Geography"
      ],
      "measures": [
        "Property Value by Bucket"
      ],
      "name": "acs_ygo_housing_value_bucket_5",
      "source_description": "The American Community Survey (ACS) is conducted by the US Census and sent to a portion of the population every year.",
      "source_name": "Census Bureau",
      "subtopic": "Housing",
      "table_id": "B25075",
      "topic": "Housing & Living"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://api.datausa.io/tesseract/cubes",
  "total": 134
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of cube records returned in the current response page. |
| `items[].name` | The unique identifier string of the data cube used in queries. |
| `items[].dataset_name` | The name of the underlying survey or dataset, such as an ACS 1-year or 5-year estimate. |
| `items[].dimensions[]` | List of available dimension names that can be used to slice or group data in this cube. |
| `items[].measures[]` | List of numeric metrics and margins of error calculated in this cube. |
| `items[].source_name` | The organization or government agency responsible for publishing the data. |
| `items[].table_id` | The standard source table identifier, such as a Census Bureau table code. |
| `items[].topic` | The high-level category assigned to the cube, such as Diversity or Housing & Living. |
| `total` | The total count of cubes matching the search and filter criteria. |

### Notes

- Pagination uses zero-based `offset` and `limit`, with `limit` defaulting to 25 and capped at 100.
- The `query` parameter performs a case-insensitive search matching against cube names, sources, topics, and measures.
- Use cube identifiers and dimension names returned here when constructing requests for [datausa/query-data](query-data.md) or inspecting levels with [datausa/list-members](list-members.md).
- Data comes from Data USA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/datausa/list-cubes.json`](../../../catalog/models/datausa/list-cubes.json) · Store page: https://www.sandbase.ai/model/datausa/list-cubes
