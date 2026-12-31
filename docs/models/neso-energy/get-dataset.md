# National Energy System Operator Dataset Metadata API: pricing, parameters and code examples

`neso-energy/get-dataset` · data API · National Energy System Operator · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-energy-system-operator.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=neso-energy%2Fget-dataset#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific NESO dataset's description, tags, license, and resource IDs (needed for query_datastore).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fget-dataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=neso-energy%2Fget-dataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "neso-energy/get-dataset", "id": "8fbc8a09-06af-4c90-886f-d3025d38a349"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('neso-energy/get-dataset', {'id': '8fbc8a09-06af-4c90-886f-d3025d38a349'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("neso-energy/get-dataset", {
  "id": "8fbc8a09-06af-4c90-886f-d3025d38a349"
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
	result, err := c.Run(ctx, "neso-energy/get-dataset", sandbase.Params{
		"id": "8fbc8a09-06af-4c90-886f-d3025d38a349",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/neso-energy/get-dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Dataset slug or UUID (e.g. 1-day-ahead-demand-forecast).  |

## Details

This API retrieves complete metadata and individual resource details for a specific National Energy System Operator (NESO) dataset. It requires a single identifier parameter, accepted as either the dataset's unique UUID or its slug name. The response includes descriptive notes, licensing, organization classification, tags, and a list of associated file and datastore resources.

### Use cases

- Retrieve resource IDs needed to query tabular data via the datastore API.
- Check the publication schedule and license terms for a specific energy demand dataset.
- Obtain direct download URLs for historical demand CSV archives or sample media.
- Inspect dataset modification timestamps to verify whether local data caches are up to date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/neso-energy/get-dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "8fbc8a09-06af-4c90-886f-d3025d38a349"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Dataset slug or UUID (e.g. 1-day-ahead-demand-forecast). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "id": "8fbc8a09-06af-4c90-886f-d3025d38a349",
  "license_title": "NESO Open Data Licence",
  "metadata_created": "2019-11-22T10:37:31.793773",
  "metadata_modified": "2026-12-28T12:05:06.326548",
  "name": "1-day-ahead-demand-forecast",
  "notes": "This dataset contains national electricity demand forecast for day ahead as well as all historic day ahead demand forecasts. The forecast assists the industr...",
  "organization": "Demand",
  "resource_count": 3,
  "resources": [
    {
      "created": "2019-11-22T12:00:40.252175",
      "datastore_active": true,
      "description": "Publication frequency: twice daily.\r\n<br/>\r\nPublication time: between 09:00 & 09:15 and between 12:00 & 12:15 (clock time).\r\n<br/><br/>\r\nThis is our day ahea...",
      "format": "CSV",
      "id": "aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b",
      "last_modified": "2026-12-28T12:00:07.568738",
      "name": "Day Ahead National Demand Forecast",
      "url": "https://api.neso.energy/dataset/8fbc8a09-06af-4c90-886f-d3025d38a349/resource/aec5601a-7f3e-4c4c-bf56-d8e4184d3c5b/download/202612281200_dayahead_forecast.csv"
    }
  ],
  "source_url": "https://api.neso.energy/api/3/action/package_show?id=8fbc8a09-06af-4c90-886f-d3025d38a349",
  "tags": [
    "Day-Ahead"
  ],
  "title": "Day Ahead Demand Forecast",
  "url": "https://www.neso.energy/data-portal/1-day-ahead-demand-forecast"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique UUID identifying the dataset. |
| `name` | URL-friendly slug name of the dataset. |
| `title` | Human-readable display title for the dataset. |
| `license_title` | Name of the license governing the usage of the dataset. |
| `metadata_modified` | ISO 8601 timestamp recording when the dataset metadata was last modified. |
| `resources[].id` | Unique UUID of an individual resource file or datastore table within the dataset. |
| `resources[].name` | Descriptive title of the specific resource. |
| `resources[].format` | File format of the resource, such as CSV or PNG. |
| `resources[].datastore_active` | Boolean flag indicating if the resource can be queried directly via the datastore. |
| `resources[].url` | Direct download URL for the resource file. |

### Notes

- The `id` parameter accepts either the CKAN UUID (e.g., `8fbc8a09-06af-4c90-886f-d3025d38a349`) or the dataset slug (e.g., `1-day-ahead-demand-forecast`).
- Resources with `datastore_active` set to `true` expose their `id` values for structured querying in [neso-energy/query-datastore](query-datastore.md).
- To discover dataset identifiers and slugs to use with this endpoint, use [neso-energy/search-datasets](search-datasets.md).
- Data comes from National Energy System Operator and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/neso-energy/get-dataset.json`](../../../catalog/models/neso-energy/get-dataset.json) · Store page: https://www.sandbase.ai/model/neso-energy/get-dataset
