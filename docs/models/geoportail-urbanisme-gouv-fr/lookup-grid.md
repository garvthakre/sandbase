# Géoportail de l'Urbanisme Grid Partition Lookup API: pricing, parameters and code examples

`geoportail-urbanisme-gouv-fr/lookup-grid` · data API · Géoportail de l'Urbanisme · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-oportail-de-l-urbanisme.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geoportail-urbanisme-gouv-fr%2Flookup-grid#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Resolving a French INSEE code to its official GPU partition title and type before querying planning documents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Flookup-grid#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Flookup-grid#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geoportail-urbanisme-gouv-fr/lookup-grid", "name": "75056"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geoportail-urbanisme-gouv-fr/lookup-grid', {'name': '75056'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geoportail-urbanisme-gouv-fr/lookup-grid", {
  "name": "75056"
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
	result, err := c.Run(ctx, "geoportail-urbanisme-gouv-fr/lookup-grid", sandbase.Params{
		"name": "75056",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geoportail-urbanisme-gouv-fr/lookup-grid` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | French INSEE municipality or department code (e.g. '75056' for Paris).  |

## Details

This API resolves a French INSEE code to its administrative partition information on the Géoportail de l'Urbanisme. It takes a municipality or department INSEE code as input and returns the associated administrative level and official name. This is typically used to verify partition data before querying territorial planning documents.

### Use cases

- Resolving a French municipal INSEE code to its standardized official name.
- Verifying the administrative level (such as municipality) associated with a given INSEE code.
- Standardizing location inputs in GIS applications using official Géoportail de l'Urbanisme identifiers.
- Validating territory parameters before querying urban planning files with the [geoportail-urbanisme-gouv-fr/search-documents](search-documents.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geoportail-urbanisme-gouv-fr/lookup-grid" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "75056"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | French INSEE municipality or department code (e.g. '75056' for Paris). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "grid_type": "municipality",
  "name": "75056",
  "title": "PARIS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `grid_type` | The administrative level of the territory, such as 'municipality'. |
| `name` | The official French INSEE code supplied in the lookup request. |
| `title` | The official name of the administrative territory in uppercase. |

### Notes

- The input INSEE code must be passed as a string in the `name` request parameter (e.g., '75056').
- This endpoint returns a single object representing the matched administrative partition.
- Use the resolved partition data to search for related urban planning documents using [geoportail-urbanisme-gouv-fr/search-documents](search-documents.md).
- Data comes from Géoportail de l'Urbanisme and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geoportail-urbanisme-gouv-fr/lookup-grid.json`](../../../catalog/models/geoportail-urbanisme-gouv-fr/lookup-grid.json) · Store page: https://www.sandbase.ai/model/geoportail-urbanisme-gouv-fr/lookup-grid
