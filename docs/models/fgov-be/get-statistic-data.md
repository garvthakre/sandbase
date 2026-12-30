# Belgium Federal Government Get Statistic Data API: pricing, parameters and code examples

`fgov-be/get-statistic-data` · data API · Belgium Federal Government · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/belgium-federal-government.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fgov-be%2Fget-statistic-data#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving structured statistical table rows for a Belgian federal statistic discovered via search_statistics.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fgov-be%2Fget-statistic-data#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fgov-be%2Fget-statistic-data#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fgov-be/get-statistic-data", "view_id": "1be9b77f-4005-4d58-a885-8281b5bbe617"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fgov-be/get-statistic-data', {'view_id': '1be9b77f-4005-4d58-a885-8281b5bbe617'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fgov-be/get-statistic-data", {
  "view_id": "1be9b77f-4005-4d58-a885-8281b5bbe617"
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
	result, err := c.Run(ctx, "fgov-be/get-statistic-data", sandbase.Params{
		"view_id": "1be9b77f-4005-4d58-a885-8281b5bbe617",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fgov-be/get-statistic-data` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum fact rows to return (default 50, max 200).  |
| `view_id` | string | yes | Statbel BeSTAT view UUID (e.g. 1be9b77f-4005-4d58-a885-8281b5bbe617).  |

## Details

This API retrieves observation rows (facts) from a Belgian federal Statbel BeSTAT statistical dataset using its unique view identifier. Callers provide the target view UUID and an optional row limit to receive structured demographic, economic, or geographic tabular data.

### Use cases

- Extract population density metrics by province and year to populate demographic research dashboards.
- Ingest official Belgian regional statistics into internal data warehouses for longitudinal trend analysis.
- Fetch time-series observations after locating a specific dataset via the search API.
- Compare regional socioeconomic indicators across Flemish, Walloon, and Brussels regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fgov-be/get-statistic-data" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"view_id": "1be9b77f-4005-4d58-a885-8281b5bbe617"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum fact rows to return (default 50, max 200). |
| `view_id` | string | Yes | Statbel BeSTAT view UUID (e.g. 1be9b77f-4005-4d58-a885-8281b5bbe617). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 28,
  "facts": [
    {
      "Année": "2011",
      "Belgique": "Belgique",
      "Densité de population": 613.6000000000022,
      "Province": "Province d’Anvers",
      "Région": "Région flamande"
    }
  ],
  "total_rows": 28,
  "view_id": "1be9b77f-4005-4d58-a885-8281b5bbe617"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `view_id` | The Statbel BeSTAT view UUID identifying the source dataset. |
| `count` | The number of observation rows returned in the current response. |
| `total_rows` | The total number of available observation rows in the complete dataset view. |
| `facts[]` | A list of statistical observation records containing categorical dimensions and metric values. |
| `facts[].Année` | The four-digit calendar year associated with the observation, formatted as a string. |
| `facts[].Belgique` | The national-level geographic identifier, typically set to 'Belgique'. |
| `facts[].Région` | The administrative region of Belgium for the observation, such as 'Région flamande'. |
| `facts[].Province` | The specific Belgian province name where the measurement was taken. |

### Notes

- Locate valid `view_id` UUID values using [fgov-be/search-statistics](search-statistics.md).
- The `limit` parameter accepts integers between 1 and 200, with a default value of 50.
- Dynamic dimension keys inside `facts[]` vary by dataset and are typically labeled in French or Dutch.
- Data comes from Belgium Federal Government and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fgov-be/get-statistic-data.json`](../../../catalog/models/fgov-be/get-statistic-data.json) · Store page: https://www.sandbase.ai/model/fgov-be/get-statistic-data
