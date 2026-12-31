# Fly.io Deployment Regions API: pricing, parameters and code examples

`fly/list-regions` · data API · Fly.io · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fly-io.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fly%2Flist-regions#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Selecting Fly.io deployment regions or checking Gateway and Managed Postgres availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fly%2Flist-regions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fly%2Flist-regions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fly/list-regions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fly/list-regions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fly/list-regions", {});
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
	result, err := c.Run(ctx, "fly/list-regions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fly/list-regions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive region code or city/country filter.  |

## Details

This API returns a list of Fly.io global edge deployment regions, including their location names and feature availability flags. It accepts an optional query parameter to filter regions by code, city, or country. An empty request returns all active regions.

### Use cases

- Identifying which regions support Fly.io Managed Postgres before provisioning databases.
- Looking up valid 3-letter IATA region codes for application deployment configuration files.
- Searching for deployment regions within a specific country or metropolitan area.
- Verifying whether edge gateway routing is supported in a target location.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fly/list-regions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive region code or city/country filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "code": "fra",
      "gateway": true,
      "location": "Frankfurt, Germany",
      "mpg": true
    }
  ],
  "total_regions": 17,
  "url": "https://docs.fly.io/reference/regions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of available Fly.io region records. |
| `items[].code` | Three-letter lowercase IATA code representing the region. |
| `items[].gateway` | Boolean flag indicating if Fly.io Edge Gateway services are active in this region. |
| `items[].location` | Human-readable geographical location including city, region, or country name. |
| `items[].mpg` | Boolean flag indicating if Fly.io Managed Postgres is supported in this region. |
| `total_regions` | Total number of regions matching the filter criteria. |
| `url` | Documentation URL for Fly.io region reference material. |

### Notes

- The optional query parameter performs a case-insensitive substring match against region codes, cities, and countries.
- If no regions match the query string, items returns an empty list and total_regions returns 0.
- To verify active operational status for these regions, query [fly/get-status](get-status.md).
- Data comes from Fly.io and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fly/list-regions.json`](../../../catalog/models/fly/list-regions.json) · Store page: https://www.sandbase.ai/model/fly/list-regions
